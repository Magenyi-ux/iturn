
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-12 - [Hardening Prompt Injection Protection]
**Vulnerability:** Prompt injection via unsanitized user strings (titles, queries, suggestions) directly embedded in template literals within AI service functions and live system instructions.
**Learning:** Even with `SYSTEM:` and `USER INSTRUCTIONS:` markers, malicious users can use newlines and semicolons to attempt to break out of the intended instruction context. Escaping quotes and backslashes is necessary to keep input within its string boundary.
**Prevention:** Implement and consistently apply a `sanitizePromptInput` utility that truncates input, escapes characters, and replaces delimiters (semicolons, newlines) with spaces.
