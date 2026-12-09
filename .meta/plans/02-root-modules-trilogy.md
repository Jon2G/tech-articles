# Article plan: AllowBatterySaverWhileCharging, NoBackgroundMobileData, SilentNotificationUnlock

## Source

- Repository: https://github.com/Jon2G/NoBackgroundMobileData
- Why this one: three released Magisk/KernelSU/LSPosed modules solving stock Android restrictions
- Angle: Unlocking Android settings Google/OEMs locked: battery saver while charging, background mobile data, notification importance

## Research before writing

- Read the repository README, latest release, changelog, and relevant code.
- Verify current version, installation steps, supported Android/.NET versions, and limitations.
- Do not claim users, downloads, or performance without a source.

## Outline

1. The problem I kept hitting
2. What I built and how it works
3. Architecture / key technical decisions: LSPosed hooks, NetworkPolicyManager, flashable zips, safety/limitations
4. Trade-offs, limitations, and safety notes
5. How to try it
6. What I learned and what is next

## Images Jonathan will supply

- cover, each module settings screen, architecture diagram
- Leave named placeholders in the article for every image above. Do not generate images.

## Outputs

- `articles/02-root-modules-trilogy.md` with DEV frontmatter and `published: false`
- `linkedin/02-root-modules-trilogy.md` with share copy and DEV link placeholder

## Done when

- Claims verified against the source repo
- Image placeholders present
- Jonathan reviews before DEV or LinkedIn publication
