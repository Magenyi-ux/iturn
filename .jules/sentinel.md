
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2025-05-14 - [Prompt Injection Mitigation and AI Auth Standardization]
**Vulnerability:** User-controllable inputs were directly embedded into AI system instructions without sanitization, allowing for potential prompt injection attacks using markers like "SYSTEM:".
**Learning:** In LLM-powered applications, the boundary between system instructions and user input must be strictly enforced. Internal markers used by the system to distinguish roles or secret data can be spoofed by users if not redacted.
**Prevention:** Implement a centralized sanitization utility (e.g., `sanitizePromptInput`) that truncates input and redacts known system markers before prompt construction. Standardize AI client initialization to use explicit environment variables for API keys to prevent initialization failures and ensure secure secret handling.
