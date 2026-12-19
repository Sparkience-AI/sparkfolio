# Quality evidence and limits

## Automated release evidence

`npm run check` covers the decision matrix, amount validation, calculations, registry provenance, MCP contract, source/built HTML and browser regressions. Browser checks exercise keyboard interactions, four viewport widths, a 200% browser-zoom reflow approximation, forced-colors emulation, no-JavaScript reading, reduced motion and print. These checks are regression evidence, not WCAG certification.

The zoom check halves the CSS viewport at unchanged physical dimensions and increases device scale, representing the reflow dimensions of 200% zoom. It does not substitute for testing an actual browser zoom control. Forced-colors emulation checks selected controls and content; it is not a complete Windows High Contrast review.

Browser artifacts are requested for 30 days; release-candidate evidence is requested for 90 days. Hosting limits can shorten effective retention, and new settings do not restore expired artifacts. Keep evidence tied to its commit and workflow run. See [GitHub retention guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository).

## Manual accessibility review — complete

Reviewed on 19 December 2026 against the live GitHub Pages site. Repository head at the time of the review was `b6320e50b976b61f9b4aabe0a0c02dfe49753273`; the exact deployed commit was not independently confirmed. Reviewers: Codex (browser interactions and visual checks) and Nitin Sagar Boyeena (audible Narrator confirmation).

Environment: Windows 11 26H2, Chrome 159.0.8154.108, Windows Narrator (10.0.26100.10075). Native Chrome zoom was set to 200% by the reviewer and the page reflowed to approximately 380 CSS pixels.

| Check | Outcome |
| --- | --- |
| Keyboard | Passed the decision-engine walkthrough with Tab, Shift+Tab, arrow keys, Space and Enter. Escape dismissed a glossary tooltip while retaining focus; skip navigation and keyboard accordion expansion worked. |
| Screen reader | Passed the reviewed path. The human reviewer confirmed audible headings and landmarks, form labels, required-field error, review-ready and stale-result announcements, glossary and source notes. Automated audio capture was unavailable. |
| Native 200% zoom | Completed. The navigation menu scrolled to its final link using the keyboard; form submission, review cards, glossary and source accordions remained usable. The closed loss-capacity dropdown truncated long selected labels at this width. The full option text remains in the control. |
| OS contrast themes | Excluded from the manual review scope by the maintainer. Automated forced-colors coverage remains in the release checks. |

The maintainer accepted the observed dropdown truncation and closed this manual review without a remediation or regression-test requirement. These findings describe the tested path and environment; they do not establish WCAG conformance. Future manual reviews should record their actual scope, environment, observed problems and outcomes.

## Performance and independent review

`local/artifacts/performance.json` records controlled lab timings. It does not supply field INP or the 75th-percentile Core Web Vitals for real readers. Field targets remain LCP ≤2.5 seconds, INP ≤200 milliseconds and CLS ≤0.1 when meaningful field data becomes available. See [Core Web Vitals](https://web.dev/articles/vitals). No analytics installation is required or implied.

Request independent source/content review for material financial wording or rule changes, and an independent code review before release. Record scope and unresolved limits; no external expert endorsement is implied. This quality pass does not advance financial source-review dates or alter their scheduled review cycle.
