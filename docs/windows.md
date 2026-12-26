# Install on Windows

You need Git for Windows and Node.js 22.20 or newer, which the [Skills CLI](https://github.com/vercel-labs/skills) requires. Run these commands in PowerShell, from the project where you want to use the skill.

## 1. Install

Preview what the repository offers, without installing anything:

```powershell
npx --yes skills add LeonardSEO/github-viral-launch --list
```

Then install the skill, here for Codex:

```powershell
npx --yes skills add LeonardSEO/github-viral-launch --skill github-viral-launch --agent codex --yes
```

The installer shows third-party security assessments. Read them, and [the skill itself](../skills/github-viral-launch/SKILL.md), before you use it. For another agent, change the `--agent` value.

You should now see `Installed 1 skill`, and these files in your project:

```text
.agents\skills\github-viral-launch\
skills-lock.json
```

## 2. Check that it is found

```powershell
npx --yes skills list --json
```

Look for `"name": "github-viral-launch"` with `"status": "tracked"`. In our test the `agents` list was empty on a computer without Codex, while the skill was installed and tracked. Open the same project in Codex and use `$github-viral-launch`.

## If PowerShell blocks npx

If you see `npx.ps1 cannot be loaded because running scripts is disabled on this system`, PowerShell is blocking npm's script wrapper. Use `npx.cmd` instead of `npx` in the same commands. You do not need to change the execution policy.

## What was tested

| | |
|---|---|
| Date | 26 December 2026 |
| Windows | Windows Server 2025, build 26100, on a GitHub Actions runner |
| Shell | Windows PowerShell 5.1 |
| Node.js / npm | 22.24.0 / 10.9.9 |
| Skills CLI | 1.12.2 |
| Agent target | Codex, project scope |

Installation and discovery were tested; opening the skill inside Codex on Windows was not. [The Windows job](../.github/workflows/validate.yml) installs the skill from the checked-out revision on every push and pull request. It does not repeat the download from GitHub.
