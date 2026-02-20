
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-03-04 - [Standardizing Prompt Injection Protection]
**Vulnerability:** Prompt injection risks across all Gemini-powered services due to unsanitized user input interpolation.
**Learning:** Naive sanitization that removes newlines or semicolons can corrupt LLM prompt structure. A better approach is to truncate input and escape quotes/backslashes to prevent string breakout while preserving architectural intent.
**Prevention:** Always use the `sanitizePromptInput` utility for any user-controlled string included in AI prompts. Combine this with structured prompt parts to clearly separate system instructions from user data.
