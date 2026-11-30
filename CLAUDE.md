# Claude Code guidance

Added after the assessment was submitted, for future work only. It was not used to build the submission
(see `AI_USAGE.md`).

1. **Read [`AGENTS.md`](AGENTS.md) first.** It holds the shared rules for architecture, enquiry
   reliability, security and privacy, testing and reporting. Don't duplicate or contradict it here.
2. Then read the docs for the area you are changing:
   - Android app, enquiry flow, network config: [`README.md`](README.md)
   - Backend API contract, configuration, logging: [`backend/README.md`](backend/README.md)
   - Assumptions, known limitations, planned next steps: [`DECISIONS.md`](DECISIONS.md)
3. Treat `AI_USAGE.md` and `docs/ai-log.md` as historical records of the original build. Don't edit them
   unless asked.
4. Use the wrapper for your shell. In Windows PowerShell, use the documented `.\mvnw.cmd` /
   `.\gradlew.bat`. On macOS/Linux or in Git Bash, use the shell wrappers `./mvnw` / `./gradlew` as
   described in `AGENTS.md` section 6 (for example `sh ./mvnw`, because they aren't committed as executable).
5. Report only checks you actually ran. Don't commit or push unless asked.
