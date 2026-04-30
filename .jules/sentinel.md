
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-01-30 - [Prompt Injection Sanitization and Secure Client Initialization]
**Vulnerability:** User-controlled style titles and suggestions were embedded directly into AI system instructions without sanitization, allowing for prompt injection or leaking internal instructions (e.g., `TECHNICAL BLUEPRINT EXTRACTION`).
**Learning:** Initializing the `GoogleGenAI` client at the module level in a browser-based Vite app causes the entire application to crash if the API key is missing from environment variables, as the SDK throws an immediate error.
**Prevention:** Use a centralized `sanitizePromptInput` utility to truncate and redact internal markers from user input before inclusion in prompts. Implement a lazy-loading factory (`getAI`) for AI clients to ensure the application can still boot and show error states even if keys are missing.
