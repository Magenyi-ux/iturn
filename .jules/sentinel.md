
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-05 - [Comprehensive Prompt Sanitization and SDK Security]
**Vulnerability:** Widespread lack of input sanitization in AI service calls and broken `GoogleGenAI` initialization (missing required API key argument).
**Learning:** Even when using `SYSTEM:`/`USER:` prefixes, direct interpolation of user strings (titles, queries, suggestions) remains a high-risk vector for instruction conflation. The `@google/genai` SDK requires an explicit `apiKey` in its constructor in the current environment.
**Prevention:** Implement a dedicated `sanitizePromptInput` utility for all user-controlled strings. Use the multi-part `contents` array in `generateContent` to physically separate system instructions from user data.
