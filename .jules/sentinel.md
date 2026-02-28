
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-05-22 - [Mitigating Prompt Injection via Input Sanitization]
**Vulnerability:** User-controllable strings (e.g., style titles, search queries, design instructions) were directly interpolated into LLM prompts without sanitization, creating a risk of prompt injection.
**Learning:** LLMs can be manipulated to ignore system instructions if user input contains specific delimiters like triple quotes or special characters that break the intended prompt structure.
**Prevention:** Always sanitize user-provided strings before embedding them in prompts. Implement a utility like `sanitizePromptInput` to truncate long inputs (mitigating DoS/token exhaustion) and escape characters (backslashes, quotes) that could be used to break out of instruction blocks. Centralize API key retrieval to ensure consistent and secure credential management across the application.
