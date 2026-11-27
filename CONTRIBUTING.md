# Contributing

Thanks for helping make Prompt Shield clearer and more useful.

## Good rule changes

- Add a specific, understandable pattern rather than a broad “dangerous text” detector.
- Include at least one expected match and one benign non-match in your change description.
- Explain likely false positives and give advice users can act on.
- Never include real credentials or personal information in examples.
- Keep analysis local and avoid adding third-party calls or storage.

## Before opening a pull request

1. Open `index.html` in a modern browser.
2. Try the built-in sample and a harmless prompt.
3. Check narrow mobile and desktop layouts.
4. Confirm excerpts are escaped and credential-like values remain masked.

Prompt Shield is a heuristic aid, not a security guarantee. Contributions should preserve that distinction.
