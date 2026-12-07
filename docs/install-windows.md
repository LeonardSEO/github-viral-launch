# Install on Windows with PowerShell

This walkthrough was verified on Windows 11 26H2 (build 26300.9974) with Node.js 24.14.0, npm 11.9.0, Vercel Skills CLI 1.10.1, and Codex as the selected agent. Install Node.js 22.20 or newer, npm, and Git for Windows first. Open PowerShell in the project where you want the skill to be available.

## Find and install the skill

List the skills in the repository before installing:

```powershell
npx --yes skills@1.10.1 add LeonardSEO/github-viral-launch --list
```

The list should include `github-viral-launch`. Install it for Codex in the current project:

```powershell
npx --yes skills@1.10.1 add LeonardSEO/github-viral-launch --skill github-viral-launch --agent codex --copy --yes
```

`--copy` copies the files into the project without requiring Windows symlink permissions. This command uses project scope and creates `.agents/skills/github-viral-launch/` and `skills-lock.json` in the current folder. Review any security findings the installer reports before invoking the skill.

## Verify discovery

```powershell
npx --yes skills@1.10.1 list --agent codex --json
```

Look for an entry with `name` set to `github-viral-launch`, `scope` set to `project`, and `Codex` in `agents`. Open that same project in Codex to use the skill.
