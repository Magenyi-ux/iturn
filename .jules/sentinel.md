
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-15 - [Prompt Injection Protection and SDK Initialization Fix]
**Vulnerability:** User-controlled strings (styles, suggestions, instructions) were directly interpolated into system instructions for Gemini, creating a risk of prompt injection. Additionally, `new GoogleGenAI()` lacked required API key arguments in recent SDK versions, breaking the build.
**Learning:** Stripping delimiters like semicolons/newlines and escaping quotes in user input is essential for multi-part prompts. Moving SDK initialization inside functions prevents global scope errors when environment variables are missing.
**Prevention:** Always wrap user-provided strings in a `sanitizePromptInput` utility before inclusion in prompts. Ensure `GoogleGenAI` is initialized with `import.meta.env.VITE_GEMINI_API_KEY || ""` and that `tsconfig.json` includes `vite/client` for proper typing of `import.meta.env`.
