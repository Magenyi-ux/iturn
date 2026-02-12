
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-12 - [Securing AI Prompts and Secrets]
**Vulnerability:** Prompt injection via unsanitized user inputs interpolated into system instructions.
**Learning:** Escape sequences and length limits are essential for protecting prompt integrity. Explicitly passing environment-controlled keys to AI SDKs is more robust than relying on ambient authentication in web environments.
**Prevention:** Use `sanitizePromptInput` to escape quotes/backslashes and remove control characters. Use `import.meta.env` for explicit credential management.
