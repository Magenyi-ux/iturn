
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-03-28 - [Prompt Injection Defense & Secure Key Retrieval]
**Vulnerability:** User-controlled strings (style titles, suggestions, instructions) were directly embedded into AI prompts without sanitization, risking prompt injection. API key initialization was inconsistent across components.
**Learning:** In Vite/TypeScript projects, `import.meta.env` requires `"vite/client"` in `tsconfig.json` types to avoid compilation errors.
**Prevention:** Always wrap user-controllable input with `sanitizePromptInput` and centralize secret retrieval to ensure consistent and secure initialization of external SDKs.
