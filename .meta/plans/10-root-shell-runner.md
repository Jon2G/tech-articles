# Article plan: RootShellRunner

## Source

- Repository: https://github.com/Jon2G/RootShellRunner
- Latest release: https://github.com/Jon2G/RootShellRunner/releases/tag/v0.1.0
- Why this one: released Magisk/KernelSU root module, tested by Jonathan Dec 11, 2026
- Angle: Running adb shell commands with root, on demand and on boot, without a PC

## Research before writing

- Read README, latest release, changelog, and relevant code.
- Verify version, installation, supported versions, and limitations.
- Do not invent users, downloads, or performance.

## Outline

1. The problem: useful shell tweaks need a PC and adb, and do not survive reboot
2. What I built
3. Key technical decisions: WebUI exec bridge, snippets persisted outside the module dir, service.sh boot runner with timeout and log, adb shell prefix stripping, destructive-command confirmation
4. Trade-offs and limitations: root required, shell commands only (no PC-side adb), WebUI bridge differences between Magisk and KernelSU
5. How to try it
6. What I learned and what is next

## Images Jonathan will supply

- cover, WebUI command input with output, saved snippets with run-on-boot toggle, boot log
- Leave named placeholders. Do not generate images.

## Outputs

- `articles/10-root-shell-runner.md` with DEV frontmatter and `published: false`
- `linkedin/10-root-shell-runner.md`
