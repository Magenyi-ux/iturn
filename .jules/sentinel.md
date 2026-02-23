
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-03-12 - [Hardening AI Services against Prompt Injection]
**Vulnerability:** User-controlled strings (suggestions, instructions, titles) were interpolated directly into AI prompts without sanitization, risking instruction conflation or prompt injection.
**Learning:** Even with structured 'SYSTEM:' and 'USER INSTRUCTIONS:' prefixes, unescaped quotes in user input can break the intended prompt structure. Additionally, the project lacked  types and correct  initialization, leading to silent failures or build errors when using environment variables.
**Prevention:** Implement a universal  helper to truncate and escape user input. Always include  in  when using  for API keys.

## 2026-03-12 - [Hardening AI Services against Prompt Injection]
**Vulnerability:** User-controlled strings (suggestions, instructions, titles) were interpolated directly into AI prompts without sanitization, risking instruction conflation or prompt injection.
**Learning:** Even with structured 'SYSTEM:' and 'USER INSTRUCTIONS:' prefixes, unescaped quotes in user input can break the intended prompt structure. Additionally, the project lacked `vite/client` types and correct `GoogleGenAI` initialization, leading to silent failures or build errors when using environment variables.
**Prevention:** Implement a universal `sanitizePromptInput` helper to truncate and escape user input. Always include `vite/client` in `tsconfig.json` when using `import.meta.env` for API keys.
