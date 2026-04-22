
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-04-22 - [Standardizing API Authentication and Mitigating Prompt Injection]
**Vulnerability:** Inconsistent API key usage (some calls missing explicit keys) and lack of sanitization for user-controllable inputs embedded in LLM prompts.
**Learning:** The `@google/genai` SDK requires an API key in browser environments; using `import.meta.env.VITE_GEMINI_API_KEY` ensures compatibility with Vite while maintaining security. Centralized sanitization of user inputs is critical to prevent indirect prompt injection.
**Prevention:** Implement a `sanitizePromptInput` utility to truncate and redact internal system markers (e.g., `SYSTEM:`, `USER INSTRUCTIONS:`) before interpolating user strings into prompts. Always pass the API key to the `GoogleGenAI` constructor in the client.
