🇫🇷 [Français](https://github.com/Virlez) · 🇬🇧 **English**

# Welcome to my GitHub!

**Quality Engineering · Open-source and community software · Agentic development**

I'm a QA Automation Engineer with a passion for software quality and tools that make everyday life easier. Outside of work, I design and maintain software for the communities I'm part of, from tabletop and online roleplaying to digital accessibility and learning.

Most of these projects grew out of a practical need, whether identified by other users or experienced first-hand. I enjoy developing them alongside the people who use them, listening to feedback and building useful, reliable and accessible tools.

## My projects

### 🎲 [Rollz](https://github.com/Virlez/rollz)

**A tabletop RPG dice roller — web app, PWA and Discord bot.**

Advanced dice expressions, favourites, roll history and randomness from RANDOM.ORG, with a Web Crypto fallback when the service is unavailable. Rollz is licensed under GPL v3.

[Use Rollz](https://virlez.github.io/rollz/) · [User guide (English)](https://github.com/Virlez/rollz/blob/main/docs/WIKI_USER_GUIDE.md) · [Repository](https://github.com/Virlez/rollz)

<details>
<summary>A closer look at software quality</summary>

- JavaScript, TypeScript, Vitest and Playwright; unit, integration and end-to-end testing.
- Controlled randomness in tests, simulated network failures and verification of the fallback mechanism.
- Rebalanced test pyramid: 157 unit tests and 122 E2E scenarios per browser in the documented campaign, with no reduction in the measured mutation score.
- Stryker mutation score increased from 17.41% to 93.96% across 1,522 mutations in eight business logic files (including seven timeouts counted in the score). CI threshold of 90%; this score does not cover the entire application.
- Chromium checks on pull requests, followed by Chromium, Firefox and WebKit checks on `main`.

[Test strategy and results](https://github.com/Virlez/rollz/blob/main/docs/MUTATION_TESTING.md)

</details>

### 🛡️ [Compagnon D&D 5.5 FR](https://github.com/Virlez/compagnon-dd55-fr)

**A Chrome/Edge extension for French-speaking D&D 2024 players on Roll20.**

The extension grew out of difficulties my gaming group experienced with English-language character sheets and rules. It translates the interface and provides an integrated compendium and bestiary directly within the virtual tabletop.

[Install the extension](https://chromewebstore.google.com/detail/compagnon-dd-55-fr/hamfahkbjnljnmcofgefoimhaabmjalb) · [Repository](https://github.com/Virlez/compagnon-dd55-fr)

<details>
<summary>A closer look at software quality</summary>

- TypeScript, Vitest and Playwright, with validation of the actual extension package in Chromium.
- Mutation testing across four critical modules (backups, collections, onboarding and external URLs): the score increased from 51.38% to 97.66%, with 460 out of 471 mutants detected in the October 29, 2026 campaign.
- A 90% mutation score threshold in CI, dependency auditing, security regression tests and a release checklist.

[Mutation testing](https://github.com/Virlez/compagnon-dd55-fr/blob/main/docs/MUTATION-TESTING.md) · [Security review](https://github.com/Virlez/compagnon-dd55-fr/blob/main/docs/SECURITY-REVIEW-1.4.2.md)

</details>

### 📚 Réviz — ISTQB CT-AI

**A French-language study app for Android and the web.**

I built Réviz in a few days during my training course to prepare for the ISTQB CT-AI v2.0 certification. I subsequently adapted it for the web at the request of fellow trainees who did not have Android devices. It includes 270 questions covering all 43 examinable learning objectives, revision notes, mock exams and progress tracking. It is an independent study resource, not affiliated with ISTQB.

[Study on the web](https://virlez.github.io/Reviz-ISTQB-IA-web/) · [Download the Android APK](https://github.com/Virlez/Reviz-ISTQB-IA/releases) · [Android source](https://github.com/Virlez/Reviz-ISTQB-IA) · [Web source](https://github.com/Virlez/Reviz-ISTQB-IA-web)

<details>
<summary>A closer look at software quality</summary>

- Developed with Codex Cloud and skills, guided by a clear product vision, architecture and test strategy, with reviews during breaks in my training course.
- Testing was integrated from the start, then strengthened across multiple levels before migrating to Kotlin and Jetpack Compose: business logic, SQLite integration, preservation of sessions and history, and instrumented Android user journeys. No regressions were observed during the migration.
- The confidence gained from these tests enabled me to approach the subsequent web port with confidence and adapt existing scenarios to Playwright.
- All 12 targeted Android mutations and all 10 targeted web mutations were detected in the documented checks. These are not application-wide mutation scores.
- Responsive layout, text at 200%, keyboard navigation and axe checks in both themes; automated web deployment is conditional on successful checks. These checks do not constitute a full RGAA accessibility audit.

[Android test strategy](https://github.com/Virlez/Reviz-ISTQB-IA/blob/main/tests/README.md) · [Web verification](https://github.com/Virlez/Reviz-ISTQB-IA-web#vérification)

</details>

### 🔗 [Dot to Discord](https://github.com/Virlez/dot-to-discord)

**A self-hosted bridge between Discord and personal ChatGPT Dots.**

Dot to Discord is the public, reusable version of a system I designed for my Fallout Gate community project. I wanted to share this experiment in the spirit of open source, so others could learn from it, adapt it to their needs and explore how agentic assistants can support their own communities.

The bridge uses a private GitHub task queue to submit requests from Discord and retrieve approved responses. It supports multiple Discord servers and offers optional notifications, wake signals and two independent MCP servers. This is an unofficial community project.

[Setup guide](https://github.com/Virlez/dot-to-discord/blob/main/docs/quickstart.md) · [Repository](https://github.com/Virlez/dot-to-discord)

<details>
<summary>A closer look at software quality</summary>

- Python, SQLite, GitHub and Discord APIs, Docker Compose and MCP (stdio).
- Separate MCP servers for reading tasks and publishing to Discord, with restricted permissions and destinations.
- HMAC-signed webhooks, identity and permission checks, server/channel routing isolation, and requests treated as untrusted input.
- Persistent outbox and reconciliation with GitHub after interruptions; ambiguous writes are not automatically retried when doing so could create duplicates.
- Mocked API tests, concurrency, recovery and process-restart tests, as well as MCP access restriction checks.
- Automatic wake-up depends on the events supported by the Dot; the manual queue remains usable. Simulated tests do not replace live integration and hosting validation.

[Resilience and recovery](https://github.com/Virlez/dot-to-discord/blob/main/docs/wake.md) · [Task reader MCP](https://github.com/Virlez/dot-to-discord/blob/main/docs/mcp-tasks.md) · [Publishing MCP](https://github.com/Virlez/dot-to-discord/blob/main/docs/mcp-discord.md) · [Tests](https://github.com/Virlez/dot-to-discord/tree/main/tests)

</details>

### 🌌 [Nexus RP](https://github.com/Virlez/swtor-rp-companion)

**A roleplaying companion for Star Wars: The Old Republic — Windows alpha.**

An overlay with private notebooks, characters, event notes and on-demand OCR. The alpha runs locally, with no server or Discord account required. My aim is to stabilise the local experience with players before gradually introducing community features.

[Try the alpha](https://github.com/Virlez/swtor-rp-companion/releases) · [Getting started](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/ALPHA.md) · [Repository](https://github.com/Virlez/swtor-rp-companion)

<details>
<summary>A closer look at software quality</summary>

- Rust, egui, SQLite and Windows OCR, with separate local, demo and community profiles.
- Automated tests for business rules, persistence, the API and selected native Windows transitions. A test of actual OpenGL rendering was checked by temporarily removing the fix to confirm that the test could detect the regression.
- My own manual and exploratory testing in the game complements these checks. Alpha testers extend coverage to different resolutions, DPI settings, hardware configurations and customised SWTOR interfaces.
- I guide testers on which information to provide when reporting bugs to make reproduction easier. Their feedback also helps validate the usefulness of new features and prioritise subsequent iterations.
- 40 passing tests in the December 1, 2026 report; in-game validation remains essential.

[Architecture](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/ARCHITECTURE.md) · [Validation protocol](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/VALIDATION.md) · [Verification history](https://github.com/Virlez/swtor-rp-companion/blob/main/docs/BUILD-REPORT.md)

</details>

### 📖 [Liro](https://github.com/Virlez/liro)

**A reading-assistance browser extension that runs locally and requires no account.**

Liro addresses a need that is often overlooked by reading tools: making non-selectable text in an image or scanned page accessible. Local OCR, visual reading aids, text-to-speech and reading settings allow users to tailor the experience to their preferences. The project is undergoing validation with early testers.

[Install Liro from the Chrome Web Store](https://chromewebstore.google.com/detail/mjgilopphaeckncbichijinmhkpfjonc) · [Repository and documentation](https://github.com/Virlez/liro)

<details>
<summary>A closer look at software quality</summary>

- React, TypeScript, Tesseract and WebAssembly, with local processing and restricted browser permissions.
- Vitest tests for text segmentation, progress tracking, settings and content sanitisation; Playwright scenarios with local fixture pages.
- Checks for keyboard navigation, focus management, themes, 200% zoom and reduced motion.
- Screen reader testing, Firefox compatibility and a wider range of OCR inputs remain areas for further validation.

[Architecture and testing](https://github.com/Virlez/liro#architecture) · [Privacy](https://github.com/Virlez/liro/blob/main/PRIVACY.md)

</details>

### 🧩 [Rusty VTT](https://github.com/Virlez/rusty-vtt)

**A lightweight, independent French-language virtual tabletop prototype.**

An exploration of multiplayer tabletop roleplaying with a Rust server and no mandatory hosted service. It also provides an opportunity to explore privacy, persistence and synchronisation between players.

[Explore the prototype](https://github.com/Virlez/rusty-vtt)

<details>
<summary>A closer look at software quality</summary>

- Rust backend (Axum/Tokio) and a web frontend; development is largely assisted by AI agents, while I guide architecture and validation.
- Unit tests, nine generated properties using `proptest`, seven HTTP integration suites against the actual server and eleven Playwright scenarios across three browser engines (33 executions).
- Verification of permissions, private data, real write failures, concurrent operations and SSE reconnection after an interruption.
- Manually triggered mutation testing of critical logic using `cargo-mutants`, with no overall mutation score claimed.

[Test strategy, coverage and limitations](https://github.com/Virlez/rusty-vtt/blob/main/docs/TESTING.md)

</details>

## How I work

Quality Engineering is my profession. I design test strategies and test automation architectures, and support development teams. I bring the same practices to my own products, whether they are built with TypeScript, Rust, Kotlin or another technology.

- **Start with a real need.** Talk to users, deliver incrementally and adjust priorities based on actual usage.
- **Design for testability.** Define the architecture and expected behaviour, identify risks and choose the appropriate test levels.
- **Focus on effective tests.** Use mutation testing where it adds value, exercise boundary cases, resilience and negative scenarios rather than increasing test counts for their own sake.
- **Automate where it makes sense.** Combine CI/CD, automated, manual and exploratory testing according to the product and its constraints.
- **Evolve with confidence.** Preserve user data, document limitations and use feedback and regressions to improve future releases.

I use AI agents to accelerate parts of development. I remain responsible for the product vision, architectural choices, test strategy, reviews and release decisions. Automated tests and continuous integration provide essential guardrails for this approach, even without complex agent orchestration.

## Professional background

I work in QA Automation and Quality Engineering, with a particular focus on test architecture, regression testing, the quality of AI-enabled features and supporting developers.

**Tools and practices:** Playwright, TypeScript, C#/.NET, REST, SQL, Vitest, Stryker, GitHub Actions, Azure Pipelines, risk-based testing, mutation testing, property-based testing and Quality Assistance.

**ISTQB certifications:** Foundation Level, Test Automation Engineer (CT-TAE), AI Testing (CT-AI v2.0).

## Feedback and contributions

If you use any of these tools, I'd love to hear your feedback, whether it's a bug report, an unmet need or an improvement suggestion. The issue tracker of each repository is a good starting point. When reporting a bug, please include the version, your environment, reproduction steps and expected behaviour where possible, without sharing private data.

Source code and test strategies are publicly available. Several products are open source; please check the licence of each repository before reusing or redistributing its contents.
