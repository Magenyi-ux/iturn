
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-04-12 - [Centralized AI Authentication and Input Sanitization]
**Vulnerability:** Potential for inconsistent API key handling and unprotected user input channels leading to prompt injection or DoS.
**Learning:** Transitioning to a shared singleton `ai` instance in `services/gemini.ts` ensures consistent authentication across the app and reduces instantiation overhead. Standardizing input truncation via `sanitizePromptInput` provides a basic but essential defense-in-depth layer against malicious payloads.
**Prevention:** Export a single AI instance for project-wide use and always pass user-controllable strings through a sanitization gate before embedding them in LLM prompts.
