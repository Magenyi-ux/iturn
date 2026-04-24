
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-04-24 - [Prompt Injection Mitigation Pattern]
**Vulnerability:** User-controllable inputs were embedded directly into LLM prompts using internal markers (e.g., SYSTEM:, USER INSTRUCTIONS:), allowing users to hijack instructions.
**Learning:** Blacklisting internal headers and truncating input is a necessary first layer of defense when using string-templated prompts.
**Prevention:** Implement sanitizePromptInput to redact internal markers and apply it to all user-controllable fields before prompt construction.
