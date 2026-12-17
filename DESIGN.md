# lovab-noscript-lint design notes

These design notes explain why lovab-noscript-lint keeps its noscript lint report sorted, small and free of runtime dependencies.

Goal: noscript lint for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Relative links resolve against the base element when one is present, so this case is handled explicitly.
