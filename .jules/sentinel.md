
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-01-30 - [Prompt Injection Protection and Stability Fixes]
**Vulnerability:** User-controlled inputs (style titles, suggestions, technical steps) were directly embedded in AI prompts without sanitization, risking instruction conflation or bypass.
**Learning:** Even with structured `SYSTEM:` and `USER INSTRUCTIONS:` sections, unsanitized user content can break out of string delimiters (e.g., double quotes) if not properly escaped.
**Prevention:** Always sanitize user-controllable strings using `sanitizePromptInput` (escaping backslashes and quotes, and truncating length) before embedding them in LLM prompts.
