
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-01 - [Enforcing Prompt Sanitization and Multi-Part Content Structure]
**Vulnerability:** Regressive removal of prompt sanitization leading to potential prompt injection via user-controlled style titles and instructions.
**Learning:** Even if `SYSTEM:` and `USER INSTRUCTIONS:` labels are used, string interpolation into a single prompt part remains vulnerable. Separating these into distinct `parts` within the Gemini `generateContent` call provides a stronger architectural boundary.
**Prevention:** Export a central `sanitizePromptInput` helper and use it to escape quotes, backslashes, and control characters. Always restructure prompts into multiple content parts to isolate system directives from sanitized user input.
