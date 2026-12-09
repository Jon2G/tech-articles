# Article rules

## Audience and voice

- Write in English for developers. First person, concrete, honest about limitations.
- Lead with the problem and result. No hype, no generic AI filler, no invented metrics.
- Verify every claim against the linked repository README, releases, and code before writing.
- Do not expose AI tooling, private paths, usernames, secrets, tokens, or personal data.
- Do not publish, commit, or push without Jonathan's explicit approval.

## DEV article format

Each file in `articles/` starts with DEV frontmatter:

```yaml
---
title: 
published: false
description: 
tags: android, opensource
cover_image: 
---
```

- Keep `published: false` until Jonathan approves publication.
- Use at most four DEV tags.
- Link the GitHub repository and latest release.
- Explain problem, approach, architecture, trade-offs, limitations, and how to try it.
- Include short code or architecture snippets only when they add understanding.
- End with what was learned and what is next.

## Images

- Jonathan supplies images. Do not generate, download, or invent images.
- Leave explicit placeholders exactly like:

```markdown
<!-- IMAGE: cover - Jonathan to supply -->
![TODO: cover image](../assets/<slug>-cover.png)
```

- Add one placeholder for the cover and one for each planned screenshot/diagram named in the plan.
- Keep alt text descriptive so Jonathan knows what image belongs there.

## LinkedIn copy

- Create matching copy in `linkedin/<slug>.md`.
- Short hook, three concrete points, DEV link placeholder, GitHub link, and 3-5 hashtags.
- Do not post to LinkedIn without Jonathan's explicit approval.

## Done when

- Article and LinkedIn copy exist.
- Claims checked against the source repo.
- Image placeholders are present and named.
- DEV frontmatter is complete with `published: false`.
- Jonathan has reviewed before anything is published.
