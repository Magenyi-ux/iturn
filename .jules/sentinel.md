
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-02-13 - [Hardening AI Service & Build Stability]
**Vulnerability:** Prompt injection via unsanitized user strings in AI system instructions and unauthenticated SDK initialization.
**Learning:** Repetitive instantiation of GoogleGenAI SDK in service functions led to 'Expected 1 arguments' errors and made key management fragile. Using a shared instance simplifies maintenance and ensures consistent API key application across all AI-powered features.
**Prevention:** Export a central sanitizePromptInput utility to handle all user-controlled variables used in AI prompts. Centralize AI service initialization with environment-based configuration.
