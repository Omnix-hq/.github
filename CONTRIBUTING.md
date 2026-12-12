# Contributing to Omnix

Thank you for helping build a more connected engineering workflow. Contributions of all sizes are welcome: documentation, reproducible bug reports, accessibility improvements, tests, and focused code changes.

These are shared defaults for repositories owned by Omnix-hq. Follow the target repository's own instructions where they differ. Omnix CLI is hosted by Omnix-hq; Omnix App and Omux remain under their existing owner.

## Choose a project

| Project | Issues | Development guide |
| --- | --- | --- |
| Omnix App | [Issues](https://github.com/bibek200620/Omnix-App/issues) | [Contributing](https://github.com/bibek200620/Omnix-App/blob/main/CONTRIBUTING.md) |
| Omnix CLI | [Issues](https://github.com/Omnix-hq/Omnix-CLI/issues) | [Contributing](https://github.com/Omnix-hq/Omnix-CLI/blob/main/CONTRIBUTING.md) |
| Omux | [Issues](https://github.com/bibek200620/omux/issues) | [Contributing](https://github.com/bibek200620/omux/blob/main/CONTRIBUTING.md) |

For the hosted Omnix workspace, use [the official website](https://www.omni-x.co.in/) or the routes in [Support](SUPPORT.md). Do not assume that private repositories are open for contributions.

## Before starting

1. Read the target README, license, contribution guide and [Code of Conduct](CODE_OF_CONDUCT.md).
2. Search existing issues and pull requests. For substantial changes, discuss the problem, proposed approach and trade-offs before implementing.
3. Choose a focused task you can test. If volunteering on an issue, describe the area and platform you can verify.
4. Fork a public repository, clone your fork, and create a topic branch from the current default branch (or the branch designated by maintainers). For repositories where you already have access, follow their branching rules.

## Development and validation

Use the repository's documented toolchain and commands. The following are entry points, not a substitute for current project instructions.

| Product | Validation starting point |
| --- | --- |
| Omnix App | From the repository root, run `npm ci` and `npm test`; build and exercise the affected native platform. |
| Omnix CLI | Use Python 3.12+, uv and Rust; follow the engine lint/type/test and native terminal test commands in its contribution guide. |
| Omux | Follow the contribution guide for macOS builds and Swift tests; use its Windows guide and platform-specific checks for Windows changes. |

Add a focused regression test where practical. Use disposable workspaces, synthetic fixtures and authorized test accounts. Verify affected OS versions, devices, keyboard navigation and accessibility as appropriate. Update documentation for user-visible changes. Report tests you could not run rather than implying they passed.

For changes spanning Omux and Omnix App, consult both contribution guides and the documented pairing compatibility checks. Automated checks do not substitute for physical-device validation when required.

## Submit a pull request

- Keep the diff focused; separate unrelated formatting or refactors.
- Explain the problem, intended behavior, and important trade-offs; link the related issue.
- Include reproducible verification commands and results, tested platforms and known gaps.
- Provide redacted before/after screenshots for visual changes.
- Describe compatibility, configuration, data migrations, dependency changes and security/privacy effects.
- Request review when ready. Address feedback and follow repository-specific review and CI requirements; do not bypass failing checks.

Contributors remain responsible for AI-assisted changes: review generated code, verify licensing and behavior, and never submit unreviewed output or confidential material.

## Security and privacy

Do not commit secrets, tokens, API keys, signing material, pairing links, personal data, private workspace contents or unredacted terminal output. Do not test against systems you do not control or have authorization to test. Report suspected vulnerabilities using the [Security policy](SECURITY.md), never a public issue.

## Licensing and credits

Follow the license and third-party notices of the repository you contribute to. Do not introduce code or assets you lack permission to share. Preserve applicable attribution. The public Omnix App, Omnix CLI and Omux repositories use MIT licensing; that does not imply the hosted workspace or all bundled assets are open source.

Thank you for contributing. For help finding the right channel, see [Support](SUPPORT.md).
