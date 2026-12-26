# Worked example — fictional documentation-only repository

An illustrative audit of an imaginary project, not output from a live scan. **Night Shift Handbook** is a set of Markdown checklists for volunteers who run a homeless shelter overnight. There is no software. Coordinators read the pages on GitHub and print a PDF edition for the front desk.

The auditor had a local clone and could open the public repository page while signed out. Repository settings and the full Git history were not available.

| # | Check | Status | Seen in | Evidence / smallest next step |
|---|---|---|---|---|
| 1 | Visual proof | FAIL | Local | The README opens with a logo only. Add a readable image of one finished checklist. |
| 2 | One-line description | FAIL | Local, live | The README names the volunteers and the result, but the GitHub description is empty. Reuse the README sentence. |
| 3 | One-command install | NOT APPLICABLE | Local | There is nothing to install or run. The equivalent first step, opening a checklist, is judged in row 4. |
| 4 | Immediate trial | PASS | Live | The first README link opens the evening checklist without signing in. |
| 5 | License | PASS | Local | LICENSE is CC BY 4.0, and the README says it covers all pages. |
| 6 | Topics | FAIL | Live | The public page shows no topics. Propose terms coordinators would search for. |
| 7 | Social preview | UNKNOWN | Local | An image file exists. Whether it is configured has not been checked. |
| 8 | CI | UNKNOWN | Local | A link-check workflow exists. The latest run was not inspected. |
| 9 | Secrets/history scan | UNKNOWN | Not available | The clone is shallow. Scan a full clone, including for volunteers' personal details. |
| 10 | Good first issues | FAIL | Live | No open issue has the label. Write up real gaps, such as the missing fire-drill page. |
| 11 | Contributing guide | PASS | Local | CONTRIBUTING.md explains how to edit a page, check links, and open a pull request. |
| 12 | Issue templates | FAIL | Local | None. Add one form for outdated instructions that asks for the page and the correction. |
| 13 | Discussions | FAIL | Live | There is no Discussions tab, and the README names no other place for questions. Pick one route and link it. |
| 14 | Tagged release and notes | FAIL | Live | Shelters print the PDF, but it has no version. Tag each printed edition and list what changed. |
| 15 | Show HN preparation | NOT APPLICABLE | HN rules | [Show HN](https://news.ycombinator.com/showhn.html) excludes reading material. Shelter networks fit better as the primary channel. |
| 16 | Response within a day | UNKNOWN | Not available | Nobody has said who answers questions. Ask the maintainer. |

First improvements: fill in the description and topics, show a real checklist at the top, and version the PDF.

## Choosing NOT APPLICABLE

"It is only documentation" does not settle a row. Ask whether the reader still needs what the check protects:

- **NOT APPLICABLE** when the need does not exist. Rows 3 and 15 each name the reason.
- **UNKNOWN** when the need exists but the evidence is out of reach. A settings page you cannot open is row 7, not N/A.
- **FAIL** when the need exists and nothing meets it. Releases often do not apply to pages that are only read online, but this project hands out printed copies, so row 14 counts.

A file in the clone shows that something was prepared. Only the live page shows that visitors get it.
