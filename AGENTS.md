# Agent instructions

Guidance for coding agents (and people) making **future** changes to this repository.

> This file was added after the assessment was submitted. It was not used to build the submission.
> `AI_USAGE.md` and `docs/ai-log.md` describe how the original work was done, and their statement that no
> agent instruction files were used remains accurate for that build. Do not edit those two files to
> describe later work unless the owner asks.

Source of truth, in this order: the code and tests, then `README.md`, `backend/README.md` and
`DECISIONS.md`. If this file disagrees with the code, trust the code and report the mismatch.

## 1. Project overview

| Path | What it is |
|---|---|
| `android/` | Kotlin + Jetpack Compose app, one Gradle module (`:app`). Talks only to the backend, never to Fake Store (images included). |
| `backend/` | Java 21 + Spring Boot 4.1 (Maven wrapper). Serves products from the Fake Store API and emails enquiries over SMTP. |
| `docker-compose.yml` | Mailpit (`v1.33.1`), a local SMTP capture inbox, bound to `127.0.0.1`. |
| `.env.example` | Every backend/Mailpit environment variable with its safe default. |

**Android architecture (preserve it):** packages under `com.example.catalogue`:
- `presentation/`: one Compose screen + ViewModel per feature, `navigation/CatalogueNavHost.kt`
  (type-safe `@Serializable` routes), shared `common/` components and `theme/`.
- `domain/`: models, repository **interfaces**, use cases, `EnquiryValidator`. Pure Kotlin, with no
  Android, HTTP or JSON.
- `data/`: Retrofit `CatalogueApi`, DTOs, repository implementations, and `safeApiCall`, which maps
  exceptions and problem-details errors to `AppError`.
- `AppContainer.kt`: **manual constructor injection**. There is no Hilt or other DI framework.

**Backend architecture (preserve it):** `product/` (controllers, `CatalogueService`, the
`ProductSource`/`ProductImageSource` interfaces, and `FakeStoreProductSource`, the only class that
knows Fake Store), `enquiry/` (controller, `EnquiryService`, the `EnquiryEmailSender` interface with its
SMTP implementation) and `common/ApiExceptionHandler`. The API contract is documented in
`backend/README.md`.

**Change philosophy:** prefer small, readable changes that follow the existing patterns. Add a library,
a new layer, a DI framework, extra modules or a large refactor only when the task needs it, and explain why.

## 2. Android guidance

- Screens only render state and forward user actions. Business rules go in use cases or the validator,
  and HTTP/JSON stays in `data/`. ViewModels depend on use cases, not repositories.
- Screen state is a `StateFlow` in the ViewModel, collected with `collectAsStateWithLifecycle()`. Work
  runs in `viewModelScope`.
- Handle loading, content, empty and error (with Retry, where it exists) states. See `LoadState` and
  existing screens such as `HomeViewModel` and `SearchViewModel`.
- **Never swallow `CancellationException`** (`safeApiCall` rethrows it). Keep "a newer search cancels
  the older one" behaviour in search.
- Configuration changes: state lives in ViewModels, so it survives rotation. **Known gap:** typed text
  in the enquiry form and an edited search box are lost on process death (`SavedStateHandle` is not
  used; see `DECISIONS.md`). Don't claim otherwise. Fixing it is a separate, deliberate change.
- Accessibility: keep content descriptions on images and meaningful labels on controls. TalkBack has
  never been run on this app, so don't claim TalkBack support without testing it.
- Navigation: keep type-safe routes, route arguments passed as ViewModel constructor parameters, and
  `dropUnlessResumed` on Back.
- UI text currently lives in Kotlin code, not `strings.xml`. Follow the existing style unless the task is
  to move it.
- Unknown backend error codes must keep falling back to generic messages (`ErrorMessages.kt`). JSON
  parsing ignores unknown keys, so additive backend changes don't break the app.
- Add or update JVM unit tests in `android/app/src/test/` for changed behaviour. Use the fakes and
  `MockWebServer` patterns already there (`testing/TestSupport.kt`, `BackendDataLayerTest`).

## 3. Backend and API guidance

- Keep error responses in the problem-details shape with a stable `code` (`ApiExceptionHandler`). Never
  include stack traces, internal messages, upstream URLs or echoed request values in responses.
- Validate on the backend (`@Valid` on `EnquiryRequest`) even though the app also validates. If you
  change a rule, change `EnquiryRequest` and the Android `EnquiryValidator` together, and test both.
- Upstream (Fake Store) failures become 503 `PRODUCT_SOURCE_UNAVAILABLE` or `IMAGE_UNAVAILABLE`. Log
  details on the server only.
- **Image fetch restrictions in `FakeStoreProductSource` must be kept:** same scheme, host and port as
  `FAKE_STORE_BASE_URL`; no redirects (relies on the JDK `HttpClient` default); only
  png/jpeg/gif/webp (no SVG); at most `MAX_IMAGE_BYTES` (5 MB). The client supplies only a product ID,
  never a URL. Keep `FakeStoreImageFetchTest` passing and extend it if you touch this code.
- When behaviour or contracts change, update `backend/README.md` (and the Android DTOs and mapping) in
  the same change. Docs and implementation must agree.

## 4. Enquiry reliability

The Android app reports three outcomes, and the distinction must be kept (`EnquiryRepositoryImpl`, the
README's "Enquiry flow"):

| Outcome | Meaning |
|---|---|
| `Sent` | Backend returned 200: the SMTP server accepted the message. Only this shows "Thank you". |
| `Failed` (not sent) | Never connected, or one of the backend's **pre-send** codes: `MALFORMED_REQUEST`, `UNSUPPORTED_MEDIA_TYPE`, `PRODUCT_NOT_FOUND`, `PRODUCT_SOURCE_UNAVAILABLE` (plus field validation). |
| `Unconfirmed` | Everything else, including `EMAIL_SEND_FAILED`, timeouts, dropped connections, bare 4xx/5xx (could be a proxy) and unreadable 200s. |

- Only add a code to `PRE_SEND_CODES` if the backend provably returns it before calling the email
  sender. If backend ordering changes, revisit that set.
- "Never connected = not sent" depends on the enquiry client having
  `retryOnConnectionFailure(false)` (`AppContainer`). Don't remove it or route enquiries through the
  shared client.
- **Duplicate enquiries are possible.** Don't claim otherwise. Remaining paths: the customer tapping
  **Send again**; a proxy or load balancer retrying; OkHttp redirect following (still at its default for
  enquiries and **untested**); connect timeouts are reported as unconfirmed. An idempotency key is the
  documented next step (`DECISIONS.md`), but it is **not implemented**.
- **SMTP acceptance is not inbox delivery.** A 200 means the configured SMTP server accepted the
  message, not that it reached a mailbox.
- **Mailpit only captures mail locally** (UI at http://localhost:8025). It never delivers to a real
  external mailbox, and `sales@officeworks.test` is not a real address.
- On `Failed` and `Unconfirmed`, all typed fields stay in `EnquiryViewModel`, and sending again is the
  customer's choice. The app code has no resend logic, and OkHttp's connection-failure retries are
  turned off for enquiry requests. Duplicates can still come from OkHttp redirect following (at its
  default, untested) or from a proxy or load balancer retrying (see above). Keep fields preserved and
  retries off. (Process death still loses the fields, as above.)

## 5. Security and privacy checklist

- [ ] No credentials, API keys, tokens, real SMTP usernames/passwords, `.env` or `*.env.local` files,
      `local.properties`, keystores or customer data in source control. `.gitignore` covers `.env`,
      `*.env.local` and `local.properties`. It does **not** cover `.claude/settings.local.json`, so don't
      stage that file.
- [ ] No secrets or customer data (name, email, message) in logs, terminal output, reports, test names
      or assertion messages. The backend logs only the enquiry ID, product ID and exception type. Keep
      the test that asserts this.
- [ ] Backend configuration comes from environment variables (`application.yml` placeholders).
      `.env.example` keeps safe placeholder values only: empty `SMTP_USERNAME`/`SMTP_PASSWORD`.
- [ ] Keep debug and release network config separate: cleartext only for `10.0.2.2`/`localhost` in
      `src/debug/res/xml/network_security_config.xml`, `ACCESS_LOCAL_NETWORK` only in the debug manifest,
      and the release `DevNetworkAccess` a no-op. Release uses HTTPS (`API_BASE_URL` is currently a
      placeholder, `https://catalogue.example.invalid/`).
- [ ] When touching external requests or image handling, review input validation, URL trust, redirects,
      timeouts, content types and size limits.
- [ ] Before adding a dependency, consider its maintenance, licence, transitive dependencies and
      compatibility with the pinned toolchain (AGP 9.5.1, Kotlin 2.2.10; see comments in
      `android/gradle/libs.versions.toml`). State why it is needed.
- [ ] Never disable security checks, lint, tests or TLS or validation rules just to get a build or test to pass.
- [ ] If you scan for secrets, don't print suspected values. Report file and line, the kind of finding,
      and what the scan could not cover.

## 6. Testing and verification

Commands as documented in `README.md` and `backend/README.md` (Windows PowerShell):

```powershell
cd backend
.\mvnw.cmd test                   # backend unit + integration tests (no internet or Docker needed)
.\mvnw.cmd verify                 # tests + jar

cd ..\android
.\gradlew.bat testDebugUnitTest   # Android JVM unit tests (no emulator)
.\gradlew.bat lintDebug
.\gradlew.bat assembleDebug assembleRelease
```

macOS/Linux (and Git Bash) use the same tasks through `./mvnw` and `./gradlew`. The project docs don't
document these, and both scripts are committed **without** the executable bit (git mode `100644`), so
after a fresh clone run `sh ./mvnw test` / `sh ./gradlew testDebugUnitTest`, or `chmod +x` them locally.
`docs/ai-log.md` records `./mvnw` being run from Git Bash on Windows. Nothing here has been checked on
macOS or Linux.

- Run the checks that fit the change: backend tests for backend changes; Android unit tests plus lint
  for app changes; both if the contract changes.
- **Automated vs manual:** there are no instrumented or Compose UI tests. Emulator checks need the
  backend (`mvnw spring-boot:run`), Mailpit (`docker compose up -d mailpit`), internet access for Fake
  Store, and on API 37 the "Nearby devices" permission (see `README.md`). Label emulator and manual
  checks separately from automated ones.
- Never say a test, build, lint run, security scan or manual check passed unless you ran it in this
  session and saw the result. Report failures with their output, and say what was skipped and why (for
  example no emulator, no Docker, no network).

## 7. Working and reporting

- Read the relevant code, tests and docs before changing anything. Preserve unrelated user changes
  (check `git status` first).
- Don't commit, push, merge, deploy, or send emails or messages unless explicitly asked.
- When finished, summarise what changed and why, how it was verified (commands and results), what wasn't
  verified, and any remaining limitations or doc mismatches you noticed.

## 8. Live coding and future changes

- **Follow the interviewer's rules first.** If AI assistance is not allowed, or only allowed in some
  ways, those rules override this file.
- **Inspect before editing.** Read the code, tests and docs for the behaviour you are changing, and
  confirm how it works today before you change it.
- **Make the smallest change** that meets the stated requirement, using the existing layers and patterns
  (section 1). Don't add refactors, renames or "while I'm here" fixes.
- **Preserve unrelated behaviour,** the API contracts in `backend/README.md` and the existing tests.
- **Never remove, skip, `@Ignore`/`@Disabled` or loosen a test** just to get a change to pass. If a test
  fails, find out why first.
- **Intentional behaviour changes:** say what changes, who is affected (the app, the API contract, the
  enquiry outcomes in section 4) and why. Update the affected tests and docs deliberately, and note each
  updated test in the summary.
- **Edge cases and failure states:** consider blank or oversized input, unknown or missing error codes,
  backend or Fake Store unavailable, timeouts, duplicate taps, rotation, and the loading, empty and error
  UI states.
- **Verify the narrowest useful check first** (for example one test class), then the wider suite
  (section 6). Report the commands and their actual results.
- **If you can't verify something** (no emulator, Docker, network or time), say what wasn't checked and why.
- **Keep it explainable.** The code and the explanation should be simple enough for the developer to walk
  through and defend in an interview: what changed, why this approach, which trade-offs and how it was tested.
