
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2025-05-15 - [Prompt Injection Mitigation and Build Stabilization]
**Vulnerability:** Prompt injection risk due to direct interpolation of user strings in AI prompts across `services/gemini.ts` and `LiveWorkshop.tsx`. Also discovered module-level initialization of AI SDK causing crashes when API keys are missing.
**Learning:** Initializing the `GoogleGenAI` SDK at the module level in a browser environment can throw fatal errors if the API key is empty, preventing the entire app from loading. Lazy initialization (singleton pattern) solves this while maintaining DRY principles.
**Prevention:** Use `sanitizePromptInput` to escape quotes and backslashes, and limit input length to 2000 characters. Always use a lazy singleton or function-scope initialization for third-party SDKs that perform runtime environment checks at instantiation.
