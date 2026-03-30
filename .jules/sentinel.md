
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-03-24 - [Structured Prompt Injection Mitigation]
**Vulnerability:** User-controlled inputs (style titles, descriptions, search queries) were directly interpolated into AI prompts, creating a high risk for prompt injection attacks.
**Learning:** Even with SYSTEM/USER separation, specialized characters like backticks and quotes can be used to break out of instruction blocks. Manual sanitization is required for every user-facing string before it enters the LLM logic.
**Prevention:** Use the `sanitizePromptInput` utility for all user-controllable strings in prompts. Consolidate API key retrieval in `getApiKey` to ensure consistent authenticated calls using `{ apiKey: getApiKey() }` in the GoogleGenAI constructor.
