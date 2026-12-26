# Repository blueprint

Read when naming a repo, writing its description, choosing visuals, or writing or restructuring its README. Launch timing and channels are in [launch-playbook.md](launch-playbook.md).

The shape to aim for: an idea understood in one sentence, proof visible at once, a first try within a minute, and attention concentrated on one launch day. The README does not create the traffic. It decides whether launch visitors stay, try the project, and come back.

The numbers below are working targets, not pass marks. When a project has a good reason to differ, follow the project and state the reason.

## Name and description

- **Name:** one or two pronounceable words. Check that it is free on the relevant package registry. For a repo that already has users, propose a rename; do not perform one.
- **Description (GitHub About):** `[Verb] [result] [surprising detail]`, aiming for 70–100 characters. GitHub allows 350, but lists and link previews can cut long text, so the first words must carry the result.
- **Topics:** 8–12 that a likely user would search for. GitHub's maximum is 20.

Example for a fictional tool: "Turn any CSV into a typed API with one command, without writing a schema" (72 characters).

The description, README one-liner, and social preview should make the same promise.

## Visuals

| Asset | Target |
|---|---|
| Hero | One still image of the **result**, about 1280 px wide, placed above the quick start and readable at phone width. |
| GIF | Optional, at most one, 5–10 seconds, below the quick start. Use it when motion explains something the still cannot. |
| Social preview | 1280×640 px, under 1 MB, uploaded in repository settings. |

Show real output. When no real capture exists yet, supply a shot list and leave the image out of the README instead of linking a placeholder. Give every image alt text that describes the result shown.

## README

Aim for 800–1,500 words. Fit these parts to the project, in this order. Drop a part that has no true content, and keep existing sections that users rely on.

````markdown
<div align="center">

<img src="docs/logo.png" width="120" alt="NAME logo">

# NAME

**One sentence: the result the user gets.**

One sentence: how it works and who it is for.

[Quick start](#quick-start) · [Docs](DOCS_URL) · [Community](COMMUNITY_URL)

<!-- At most 4 badges, for example stars, version, license, downloads -->

<img src="docs/hero.png" width="100%" alt="The result shown in the image">

</div>

## Quick start

Requires PREREQUISITES.

```bash
npx NAME
```

You should now see: RESULT.

<!-- Optional: one 5–10 second GIF -->

## What you get

- **Benefit.** One concrete sentence. (About five of these.)

## Why NAME

The problem in two sentences. Then a comparison or a reproducible benchmark.

## How it works

Three steps or one diagram.

## Examples

Three real use cases, each with input and output.

## FAQ

Cost, privacy, supported platforms, limitations.

## Contributing

Link CONTRIBUTING.md and the good first issues.

## License

The license in the LICENSE file.
````

Before delivering the README:

1. Replace every uppercase placeholder, and remove links to a community, docs site, or logo that does not exist.
2. Run the quick start where that is safe and authorized, and copy the "You should now see" line from the actual output. Otherwise mark it as unverified in the audit.
3. Take the license from the LICENSE file. The template does not choose one.
4. Use lists for things readers scan, and prose for reasoning.

For a documentation-only repo, the quick start is a link to the most useful page and "You should now see" is what the reader can do after reading it.

## What the evidence supports

Use this section when someone asks why, or wants to quote a number. Every figure is observational: it describes repos that did well and does not show what caused it.

| Finding | Source and limits |
|---|---|
| Lists, links, and README updates remain associated with popularity after controlling for repository factors such as topics and license. | [Wang, Wang & Chen, 2023](https://petertsehsun.github.io/papers/jss_2023_readme.pdf), 5,000 repositories. |
| A GIF is common advice, not a requirement: 4 of 17 fast-growing or well-known READMEs had a recognizable GIF or video. Medians were about 1,500 words, about 270 words before the first code block, and 4 badges. | Maintainer's own sample of 17 successful repos, 2026. Animated WebP was not counted. |
| 70–100 characters is a readability target, not a pattern among winners. The 100 most-starred repos created in 2026 had a median description of about 120 characters, and 17 of the 100 fell within 70–100. Their median topic count was 10 or 11. | GitHub search API, 26 December 2026. |
| AI repos gained 121 stars on average in the 24 hours after a Hacker News post, 189 in 48 hours, and 289 in a week. Medians were much lower. | [Kraishan, 2025](https://arxiv.org/html/2511.04453v1), 138 AI/LLM repos. |
| About 92% of the star gain came within 48 hours. | [King, 2026](https://danfking.github.io/blog/2026/04/23/show-hn-by-the-numbers/), only from the top 500 Show HN posts by score. Kraishan's averages imply roughly 65% of the first week's gain. |
| The median Show HN post scored 2 points. | King, 188,085 posts. Plan for a quiet launch too. |
