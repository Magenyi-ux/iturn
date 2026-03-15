
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2025-05-15 - [Mitigating Prompt Injection via Input Sanitization]
**Vulnerability:** User-controlled strings were directly embedded into AI prompts, allowing for potential prompt injection.
**Learning:** Even with `SYSTEM:` and `USER INSTRUCTIONS:` prefixes, malicious user input (e.g., containing double quotes or backslashes) can break out of instruction blocks.
**Prevention:** Sanitize all user-controllable inputs by truncating length and escaping delimiters (double quotes, backslashes) before embedding them in prompts.
