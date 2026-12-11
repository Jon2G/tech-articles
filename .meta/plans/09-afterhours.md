# Article plan: AfterHours

## Source

- Repository: https://github.com/Jon2G/AfterHours
- Latest release: https://github.com/Jon2G/AfterHours/releases/tag/v0.3.0
- Why this one: released Magisk/KernelSU root module
- Angle: Freezing work apps after hours, for example Teams after 18:00

## Research before writing

- Read README, latest release, changelog, and relevant code.
- Verify version, installation, supported versions, and limitations.
- Do not invent users, downloads, or performance.

## Outline

1. The problem: work apps stay reachable after the workday ends
2. What I built
3. Key technical decisions: schedule-based package suspend, per-app overrides, WebUI app picker, cached catalog
4. Trade-offs and limitations: notifications, alarms, widgets, work profiles, emergency override
5. How to try it
6. What I learned and what is next

## Images Jonathan will supply

- cover, WebUI app picker, schedule setup, frozen app state
- Leave named placeholders. Do not generate images.

## Outputs

- `articles/09-afterhours.md` with DEV frontmatter and `published: false`
- `linkedin/09-afterhours.md`
