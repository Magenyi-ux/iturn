
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-14 - [Prompt Injection Protection & Client Initialization]
**Vulnerability:** User-controlled strings were directly embedded into AI prompts without sanitization, and the GoogleGenAI client was initialized without an API key.
**Learning:** Even with structured prompts, raw user input can break the instruction-context boundary. Truncating and escaping are essential. Also, Vite/TypeScript require explicit types for import.meta.env.
**Prevention:** Use sanitizePromptInput for all user-controlled text in prompts. Ensure VITE_GEMINI_API_KEY is passed to the AI client.
