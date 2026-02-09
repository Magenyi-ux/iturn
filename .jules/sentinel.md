
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-05-15 - [Prompt Injection Mitigation & Secure AI Client Initialization]
**Vulnerability:** User inputs were directly interpolated into AI prompts without sanitization, creating a risk of prompt injection. The GoogleGenAI client was also initialized without an explicit API key, relying on ambient configuration.
**Learning:** Even with "SYSTEM:" and "USER INSTRUCTIONS:" separation, missing escaping of quotes and backslashes can allow users to break out of the intended instruction block. Centralizing the AI client instance (DRY) simplifies key management.
**Prevention:** Always use a robust  utility that escapes special characters and enforces length limits. Initialize AI clients with explicit environment variables (e.g., ) to ensure consistent behavior across environments.

## 2026-05-15 - [Prompt Injection Mitigation & Secure AI Client Initialization]
**Vulnerability:** User inputs were directly interpolated into AI prompts without sanitization, creating a risk of prompt injection. The GoogleGenAI client was also initialized without an explicit API key, relying on ambient configuration.
**Learning:** Even with "SYSTEM:" and "USER INSTRUCTIONS:" separation, missing escaping of quotes and backslashes can allow users to break out of the intended instruction block. Centralizing the AI client instance (DRY) simplifies key management.
**Prevention:** Always use a robust `sanitizePromptInput` utility that escapes special characters and enforces length limits. Initialize AI clients with explicit environment variables (e.g., `VITE_GEMINI_API_KEY`) to ensure consistent behavior across environments.
