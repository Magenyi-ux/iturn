
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-14 - [Prompt Injection Mitigation and SDK Configuration]
**Vulnerability:** User-controlled strings were interpolated directly into AI prompts without sanitization, and the Google Generative AI SDK was initialized without an explicit API key, relying on potentially missing environment defaults.
**Learning:** Even internal technical blocks like 'Design DNA' can be vulnerable to instruction conflation if the initial inputs are poisoned. Using a central sanitization utility and explicit SDK configuration ensures a consistent security posture.
**Prevention:** Always sanitize any user-provided string before including it in a prompt, and use a module-level singleton for AI SDK instances to ensure they are properly configured with credentials.
