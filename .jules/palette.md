## 2025-05-15 - [Icon-Only Button Accessibility & AI Feedback]
**Learning:** Icon-only buttons in this Imperial design system frequently lack ARIA labels, making them inaccessible to screen readers. Additionally, real-time AI interactions feel disconnected without immediate visual feedback.
**Action:** Always pair `aria-label` with icon-only buttons and use `aria-hidden="true"` for the decorative icons within. Implement a "typing" or "contemplating" pulse state for AI responses to maintain the luxury feel and provide interaction feedback.
