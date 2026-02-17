
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-13 - [Prompt Injection Mitigation & SDK Hardening]
**Vulnerability:** User-controlled strings (style titles, suggestions, instructions) were directly interpolated into AI prompts in `services/gemini.ts` and `LiveWorkshop.tsx`, creating a significant prompt injection risk.
**Learning:** The `GoogleGenAI` SDK requires an options object `{ apiKey: string }` in the browser; passing a raw string or no arguments causes runtime errors. Using a non-empty placeholder like `"placeholder"` prevents fatal constructor errors while allowing the app to degrade gracefully.
**Prevention:** Implement a central `sanitizePromptInput` utility to truncate and escape user-provided strings. Consolidate AI initialization into a singleton to ensure consistent sanitization and credential management across the suite.
