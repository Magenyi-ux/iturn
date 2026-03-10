
## 2026-01-29 - [Securing AI Service and Fixing Mounting Bug]
**Vulnerability:** Hardcoded API key injection via `vite.config.ts` and unseparated prompt instructions in `services/gemini.ts`.
**Learning:** The application was using an `importmap` in `index.html` which conflicted with Vite's bundling, causing a blank screen. Also, model identifiers were outdated/hallucinated (e.g., `gemini-3`).
**Prevention:** Always use `SYSTEM:` and `USER INSTRUCTIONS:` prefixes for prompt injection protection. Rely on ambient authentication (`new GoogleGenAI()`) instead of injecting keys into the client build. Ensure `index.html` correctly loads the entry point via a module script tag.

## 2026-03-10 - [Prompt Injection Mitigation and Secure AI Instantiation]
**Vulnerability:** User-controlled strings (titles, queries, suggestions) were directly interpolated into AI prompts without sanitization, and the GoogleGenAI SDK was instantiated without explicit key handling, leading to potential instruction injection and build-time errors.
**Learning:** In multimodal and real-time AI features (like LiveWorkshop), prompt injection can occur not just in simple text queries but also in metadata like step descriptions. Centralizing key retrieval and input sanitization ensures consistent security across the service layer and UI components.
**Prevention:** Always wrap user-controllable inputs in a sanitization helper that truncates and escapes special characters before prompt embedding. Explicitly pass API keys to AI clients to avoid reliance on environment-specific SDK defaults.
