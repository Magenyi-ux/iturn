
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-12 - [Centralized AI Security and Prompt Injection Protection]
**Vulnerability:** Scattered and unparameterized `GoogleGenAI` instantiations, combined with unsanitized user inputs in LLM prompts.
**Learning:** Even with structured `SYSTEM:`/`USER:` blocks, escaping control characters (quotes/backslashes) and enforcing length limits in user inputs is critical to prevent breaking out of instruction boundaries. Centralizing API key retrieval via a `getApiKey` helper simplifies credential management and prevents TypeScript errors.
**Prevention:** Implement a standard `sanitizePromptInput` helper and use it for all user-controllable strings embedded in prompts. Ensure all AI service calls pass an explicitly retrieved API key to the constructor.
