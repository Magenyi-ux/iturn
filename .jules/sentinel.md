
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-01-29 - [Implementing Prompt Injection Mitigation and SDK Initialization Fix]
**Vulnerability:** Prompt injection via direct interpolation of user input into AI prompts, and uninitialized GoogleGenAI SDK.
**Learning:** Even with structured prompts (SYSTEM/USER), raw user input can still perform injection if not sanitized. Also, the SDK requires an API key in most environments, and missing imports for Lucide icons can break the build if they are only used in empty states.
**Prevention:** Always use a `sanitizePromptInput` helper for any user-controlled text that enters an AI prompt. Ensure `GoogleGenAI` is initialized with an API key (even if empty string) to satisfy constructor requirements.
