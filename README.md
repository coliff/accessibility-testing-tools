# Accessibility Testing Notes, links and Resources

## VS Code Extensions

- [axe Accessibility Linter](https://marketplace.visualstudio.com/items?itemName=deque-systems.vscode-axe-linter) - Integrates the axe accessibility testing tool into VS Code, providing real-time feedback on accessibility issues.
- [HTMLHint](https://marketplace.visualstudio.com/items?itemName=mkaufman.HTMLHint) - A static code analysis tool for HTML that can help catch accessibility issues.

Tip: Have these recommended extensions defined in `.vscode/extensions.json` and committed to the repository for easy installation across your development environment and team.

## Browser Extensions

- [axe DevTools](https://www.deque.com/axe/devtools/) - A browser extension that helps developers find and fix accessibility issues in web applications.
- [Lighthouse](https://chromewebstore.google.com/detail/lighthouse/blipmdconlkpinefehnmjammfjpmpbjk) - A browser extension and built-in Chrome tool that audits web pages for accessibility, performance, SEO, and best practices.
- [WAVE Evaluation Tool](https://wave.webaim.org/extension/) - Provides visual feedback about the accessibility of web content directly in the browser.
- [Accessibility Insights for Web](https://accessibilityinsights.io/downloads/) - Microsoft's browser extension that helps developers find and fix accessibility issues in web applications.

## GitHub Actions

- [Pa11y CI](https://github.com/pa11y/pa11y-ci) - A GitHub Action that runs Pa11y accessibility tests on all HTML files in the repository.
- [Super Linter](https://github.com/super-linter/super-linter) - An open-source GitHub Action that helps enforce code quality and accessibility standards by running multiple linters, including HTML and CSS linters. (not specifically for accessibility, but recommended as part of an overall quality workflow)

Tip: Example workflows for GitHub Actions using Pa11y CI and Super Linter are available in the `.github/workflows` directory of this repository.

## iOS / iPadOS DevTools+

- [Web DevTools+](https://web-dev-tools-app.christianoliff.com/) - I made a Safari Web DevTools App for iOS and iPadOS and it includes many accessibility testing features. It's free, check it out!

## ARIA Authoring Practices Guide (APG)

- [How to build accessibility semantics into web patterns and widgets](https://www.w3.org/WAI/ARIA/apg/patterns/)

## Add an ACCESSIBILITY.md to GitHub

- [GitHub Docs](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/adding-an-accessibility-page-to-your-repository)

## Screen Readers

- [VoiceOver](https://www.apple.com/accessibility/voiceover/) - A screen reader built into macOS and iOS that provides spoken descriptions of what is on the screen.
- [NVDA](https://www.nvaccess.org/) - A free and open-source screen reader for Windows.
- [JAWS](https://www.freedomscientific.com/Products/Blindness/JAWS) - A popular screen reader for Windows, often used by visually impaired users.
- [TalkBack](https://support.google.com/accessibility/android/answer/6283677?hl=en) - A screen reader for Android devices.
- [Orca](https://help.gnome.org/orca/) - A free and open-source screen reader for Linux.
