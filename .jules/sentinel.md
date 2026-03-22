
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-11 - [Prompt Injection Mitigation & Secure API Key Retrieval]
**Vulnerability:** User-controllable inputs (style titles, suggestions, queries) were directly interpolated into LLM prompts, risking prompt injection. API keys were implicitly handled, lacking a robust retrieval mechanism for different environments.
**Learning:** Multimodal prompts in `LiveWorkshop` and `gemini.ts` are particularly sensitive to special characters like backticks and dollar signs which can break out of instruction blocks. Centralizing key retrieval via a helper allows seamless switching between environment variables and platform bridges (like `window.aistudio`).
**Prevention:** Always sanitize user-provided strings with a dedicated utility (escaping `\`, `"`, `'`, ```, `$`) before prompt interpolation. Use a centralized `getApiKey` utility to manage secrets securely.
