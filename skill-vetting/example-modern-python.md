# Example Review: modern-python

**Decision: approve with limits.** Install the skill folder only, not the plugin.

## Record

| Field | Entry |
| --- | --- |
| Repository | https://github.com/trailofbits/skills |
| Path | `plugins/modern-python` (plugin version 1.6.2) |
| Commit reviewed | `c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5` |
| License | CC BY-SA 4.0 |
| Review date | December 27, 2026 |
| Method | Claude reviewed every file without running anything. A hands-on trial of the skill folder followed on the same day. |
| Human verification | Partly done, December 27, 2026. I reviewed the six hook files with guidance, not counting the `.bats` tests, and ran the `python` shim directly. I did not verify the other files line by line. |

## Files

| Files | What they do | Concern |
| --- | --- | --- |
| `skills/modern-python/SKILL.md` | Guides project setup with uv, ruff, ty and pytest | Migration steps delete old config files and virtual environments |
| `references/security-setup.md`, `references/uv-commands.md` | Tool setup and commands | Include installers that pipe a download into a shell |
| `references/prek.md` | Git hook setup | Includes `rm -rf ~/.cache/pre-commit` as an optional cleanup |
| Other `references/` files | Configuration, testing, scripts, Dependabot, migration | Migration checklist also removes legacy files |
| `templates/` | Pre-commit and Dependabot configuration | Hook versions are placeholders you must fill in |
| `agents/openai.yaml`, `assets/*.svg` | Display name and logo | None found |
| `hooks/hooks.json`, `hooks/setup-shims.sh` | At session start, put replacement commands first in the path | Runs automatically if installed as a plugin and uv is present |
| `hooks/shims/` | Intercept `python`, `pip`, `pipx` and `uv pip` | Block common commands, then print the uv equivalent |
| `hooks/*.bats`, `hooks/shims/*.bats` | Tests for the hook and shims | None found |
| `README.md`, `.claude-plugin/plugin.json` | Description and metadata | None found. The README discloses the hook. |

## Behavior

| Question | Finding |
| --- | --- |
| Runs automatically? | Yes as a plugin. No hook exists inside the skill folder. |
| Outside connections? | The hook and shims make none themselves. The recommended tools download packages. |
| Credentials? | None required. A publishing example uses a token variable. |
| Hidden instructions? | None found. No hidden Unicode characters were detected. |
| Beyond its purpose? | No. The code matches the README. |

## Restrictions

1. Copy only `skills/modern-python`.
2. Decline commands that pipe a download into a shell. Install uv separately from its official documentation.
3. Work on a Git branch before migrating an existing project.
4. Use synthetic data for the trial.

## Human verification

When a Claude Code session starts, this hook swaps in its own versions of commands like `python` and `pip` instead of using the real ones. Most of the time, its version stops the command and points to `uv` instead. Some `python` commands still go through to the real program. I left it out mainly because it runs by itself without asking me. I reviewed the hook files with guidance, then ran the `python` stand-in with `--version` and got an error instead of the version number.

## Trial result

I ran the skill folder once in an isolated Ubuntu virtual machine with made-up data. The project it helped build counted failed logins correctly, and its 12 tests passed. It also accepted an invalid IP address, which no test covered. I later added a test and applied a fix with guidance, and all 13 tests passed. The tool still doesn't report how many lines it skipped.

## Not tested

- The full plugin in a live session, including its automatic hook
- The skill on larger projects or migrations
- The safety of uv, ruff, ty, prek and other recommended tools
- Any version after the commit above
