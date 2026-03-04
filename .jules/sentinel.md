
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-11 - [Mitigating Prompt Injection via Input Sanitization]
**Vulnerability:** User-controlled inputs (style titles, suggestions, search queries) were embedded directly into LLM prompts without sanitization, creating a risk of prompt injection where a malicious user could hijack the model's instructions.
**Learning:** Even with structured prompts (SYSTEM/USER separation), breakout characters like double quotes can be used to terminate the intended string and inject new instructions if the input is wrapped in quotes.
**Prevention:** Implement a `sanitizePromptInput` utility that truncates input to prevent DoS and escapes backslashes and double quotes to maintain prompt structure. Apply this to all user-controlled strings before they enter the prompt pipeline.
