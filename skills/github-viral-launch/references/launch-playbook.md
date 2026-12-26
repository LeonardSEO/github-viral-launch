# From repository to a shareable launch

Read for launch preparation and diagnosis. Scale the effort to the repository and maintainer's available time.

## Give developers a reason to share

Find the moment someone would send to a colleague: a tedious task visibly finished, a surprising capability, a clear explanation, or a useful result with less setup. State audience, pain, demonstrated result, and honest distinction in one sentence. Choose one angle supported by actual code/examples.

Show the result in a real hero image, and add one short recording only when motion explains more. If capture is unavailable, deliver a shot list and suitable command; say media still needs recording. Do not pass mockups off as working software.

Follow [repo-blueprint.md](repo-blueprint.md) for the name, description, visuals, and README structure.

Make the route from demo to useful trial obvious. Offer a reusable example, shareable output, or focused comparison when supported by the project. Explain why a developer would share it. Product changes beyond launch preparation need their own scope. Avoid forced referrals and surprise telemetry.

## Prepare the launch package

Reuse existing material and fill real gaps:

- README opening and verified first useful example.
- Real demo or explicitly labeled recording plan; social preview asset or brief.
- Relevant description/topics and release-note draft.
- Justified contributor issue drafts and response coverage.
- Show HN author facts brief when eligible, without generated submission copy.
- Distinct channel-specific draft copy only where current rules allow it.

Ground claims in code, reproduction steps, or observable examples. State maturity, limitations, prerequisites, and commercial boundaries. Do not invent user counts, endorsements, integrations, or performance improvements. Explain why the maintainer built it and what they learned.

## Choose channels and sequence attention

Concentrate attention on one launch day. Pick one primary discovery channel based on audience fit, demonstration fit, community requirements, and reply capacity. Show HN is a candidate, not an automatic destination. On the same day add at most two secondary channels, typically X and one fitting subreddit, each with the demo and repo link. Verify current rules and self-promotion constraints. Do not invent activity, account history, or moderator approval.

For each channel specify reader, reason the repo belongs, useful angle, allowed asset, destination URL, owner, posting window/timezone, and reply coverage. Space the posts within the day so the maintainer can answer on each channel.

For Hacker News, start from Tuesday–Thursday at 15:00 Amsterdam time (14:00 UTC in winter, 13:00 in summer) and move it when the maintainer cannot reply for the following hours. The evidence conflicts: [138 AI repos](https://arxiv.org/html/2511.04453v1) did best when posted between 12:00 and 17:00 UTC, while [188,085 Show HN posts](https://danfking.github.io/blog/2026/04/23/show-hn-by-the-numbers/) most often reached 50 points at Monday 00:00 UTC (10.8%). Present the time as a hypothesis, never as a guaranteed best hour.

Do not mass-mention maintainers, cross-post identical promotional text, solicit HN votes/comments/submissions, or delete/repost to reset attention. Draft approval alone does not authorize publication; require authorization covering actual account, channel, content, and timing. After an ambiguous write result inspect the destination before retrying to prevent duplicates.

If HN is unsuitable, retain item 15 with N/A and explain the alternative. When rules/access cannot be checked, label the action unverified and finish other preparation.

## Run a launch the maintainer can sustain

- **Before publicity:** resolve actual blockers, ask about five people to run the quick start on a clean machine and fix where they get stuck, verify the trial path, prepare assets/notes, check channel eligibility, and capture available baselines.
- **Launch window:** execute only authorized publication, keep trial links prominent, and reserve substantive reply time. Do not invent the maintainer's commitment.
- **First 48 hours:** answer every substantive comment and issue; most of the attention from a successful post falls in this window. Triage, fix reproducible first-run problems, credit contributors, and update docs from actual questions. Keep sensitive reports private via the project's contact route.
- **Following weeks:** aim for a visible release each week while there are real fixes or features to ship. Skip a week rather than publish an empty release.
- **Day 7 and day 30:** examine trial/continued use and adjust the next experiment. Share another update only when there is new substance.

For item 16 name an owner, timezone, two daily triage windows, backup/unavailable-period handling, and a 24-hour first-response target. If capacity cannot cover this, show the gap and offer a smaller launch or honest expectation. Do not create monitoring jobs or reminders without a user request.

## Measure and diagnose

Capture baselines with dates, revision, and source: stars, visitors/referrers, trial activity, downloads, outside contributions. Do not add analytics infrastructure merely to fill a table. Traffic may require elevated access and have short retention; say what is missing. Downloads/clones include possible bots and CI, not necessarily unique users.

Use day 1 for reach/sharing, day 7 for trial, and day 30 for return use/contribution. These are review windows, not virality standards. For a star-growth goal report net stars alongside at least one available trial/contribution signal. Base targets on real baselines and capacity; use explicitly provisional absolute targets when the baseline is zero. Do not assert a viral coefficient without referral/adoption data.

| Evidence | Smallest next experiment |
|---|---|
| Little qualified reach | Better channel fit or a clearer demonstrated result. |
| Visits without attempts | Improve clarity, prerequisites, demo, or first-run friction. |
| Failed attempts | Fix the observed install, permissions, dependency, or example failure first. |
| Stars without trial signals | Check promise versus first experience and acknowledge measurement gaps. |
| Trial without return | Investigate continuing value/reliability before more promotion. |
| Useful issues but few PRs | Improve issue scope, setup, and review responsiveness. |

Treat diagnoses as hypotheses. Missing telemetry does not prove missing use.
