# Skills Forge licensing package

This folder contains the working legal package for the public Skills Forge repository.

## License model

The Qbitz Auto Skills License 1.0 (`QASL-1.0`) is proprietary and source-available.

It permits Skills to be used, modified, and shared free of charge with Auto. It prohibits using the Skills Forge repository or its Skills as the skill source, registry, catalog, training set, or execution layer of another agent or assistant.

Because the license restricts Skills to Auto, it does not meet the Open Source Definition. Public materials should say `source-available`, `community-contributed`, or `free for use with Auto`; they should not say `open source`.

## Files for the future public repository

- Copy `QBITZ_AUTO_SKILLS_LICENSE_1.0.md` to the public repository root as `LICENSE.md`.
- Keep `QBITZ_SKILLS_FORGE_CONTRIBUTOR_TERMS.md` in the root or `docs/legal/`.
- Add the Contributor Terms acceptance checkbox to Auto's publish flow and `.github/PULL_REQUEST_TEMPLATE.md`.
- Add `license: QASL-1.0` to every published Skill.
- Add author, source, version, review status, and required-permissions fields to every published Skill.
- Strip user-specific values before sharing or publication.

## Recommended Skill metadata

```yaml
license: QASL-1.0
copyright: "Copyright © 2026 [Author or Organization]"
author: "[Public contributor name]"
source: "[Canonical Skills Forge URL]"
version: "1.0.0"
review_status: "community-published"
```

## README badge

```markdown
[![Qbitz Auto Skills License](./assets/qbitz-auto-skills-license-badge.svg)](./LICENSE.md)
```

GitHub's Licensee system recognizes a limited set of known licenses. A custom proprietary license will not receive the same automatic GitHub license label as MIT, Apache, or GPL, so the repository should display the custom badge prominently and link it directly to `LICENSE.md`.

## Publication requirement

This package is a commercially focused draft. Before the public repository launches, Delaware counsel should review:

- the Auto-only restriction;
- contributor relicensing and enforcement rights;
- patent language;
- governing law and venue;
- limitation of liability;
- interaction with Auto's Terms of Service and Privacy Policy; and
- enforceability of acceptance through Auto and GitHub contribution flows.
