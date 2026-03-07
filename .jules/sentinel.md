
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-11 - [Prompt Injection Mitigation and Type-Safe Key Handling]
**Vulnerability:** User-controlled strings (style titles, suggestions, queries) were directly embedded into AI prompts without sanitization, risking instruction hijacking.
**Learning:** Instantiating `GoogleGenAI` without arguments causes TypeScript errors (TS2554) even if environment variables are intended for use. A centralized `getApiKey` helper ensures consistency and satisfies type checks.
**Prevention:** Use `sanitizePromptInput` to truncate and escape user input before prompt embedding. Update `tsconfig.json` with `vite/client` types to natively support `import.meta.env` without casting.
