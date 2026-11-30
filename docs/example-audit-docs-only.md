# Worked example — fictional documentation-only repository

This example uses a fictional repository of reference sheets for volunteer event organizers. The sheets are the entire product and are readable directly on GitHub. The project has no executable software, hosted app, package, or versioned editions. The auditor received a local snapshot with a README, an MIT license, and a contribution guide, along with the maintainer's description of the project. Live GitHub settings and run history were inaccessible.

| # | Check | Status | Evidence / smallest next step |
|---|---|---|---|
| 1 | Demo GIF | FAIL | The README points to a missing demo file. Replace it with a preview of one reference sheet if that helps readers choose a guide. |
| 2 | One-line description | PASS | The README says who the reference sheets are for and what they help readers do. |
| 3 | One-command install | NOT APPLICABLE | The sheets are delivered as readable Markdown. There is no executable or package to install. |
| 4 | Live demo or immediate trial | UNKNOWN | The README links to a sheet present in the snapshot. Open the public link to check that a visitor can read the sheet without signing in. |
| 5 | License | PASS | The MIT license file covers the reference sheets, and the README links to it. |
| 6 | Repository topics | UNKNOWN | Inspect the live repository settings for relevant topics. |
| 7 | Social preview | UNKNOWN | The snapshot includes a preview image. Check whether GitHub is configured to use it. |
| 8 | Passing CI | UNKNOWN | A Markdown link-check workflow is present in the snapshot. Check the latest live run. |
| 9 | Secrets/history scan | UNKNOWN | The snapshot does not contain the full Git history. Run the project's history scan in a full clone. |
| 10 | Good first issues | UNKNOWN | Check whether any open, actionable issues are labeled for newcomers. |
| 11 | Contributing guide | PASS | The guide explains how to propose updates, check Markdown links, and submit a PR. |
| 12 | Issue templates | FAIL | The snapshot has no template for reporting stale instructions. Add one that asks for a page and section. |
| 13 | Discussions | UNKNOWN | Verify the live Discussions setting and check where readers are directed to ask questions. |
| 14 | Tagged release and notes | NOT APPLICABLE | The sheets are continuously updated in place. The maintainer distributes no snapshots or numbered editions for readers to select. |
| 15 | Show HN preparation | NOT APPLICABLE | The maintainer plans a reference update for existing organizers. This update has no standalone launch or Show HN submission planned. |
| 16 | Response within a day | UNKNOWN | No response owner or coverage plan was supplied. Ask who will handle feedback when the update is shared. |

Start by checking the public reading path and the link-check workflow. Fix the broken preview reference and add a way to report stale information.
