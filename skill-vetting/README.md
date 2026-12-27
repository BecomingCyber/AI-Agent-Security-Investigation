# Case Study: Testing an AI Coding Skill Before Trusting It

## Summary

I tested `modern-python`, a skill that teaches Claude Code to set up Python projects. A skill is a set of instructions an AI tool follows. I ran it in an isolated virtual machine with a made-up login log.

The skill worked. It helped build a tool that counted failed logins correctly. I also found that the tool counted an invalid IP address, and that the full plugin changes how Python commands work without asking first. With guidance, I added a test for the IP problem, applied a fix and confirmed that it worked.

**My decision:** use the skill folder only, and leave out the plugin's automatic hook.

I found this skill through a LinkedIn post. I ran the test because I wanted to make sure I wasn't downloading malware or anything suspicious, and to keep my own device safe. I also wanted the hands-on practice.

## Who did what

This was a guided learning project.

| Who | Role |
| --- | --- |
| Me | Set up the virtual machine, ran the commands, answered the permission requests, reviewed the hook files with guidance, applied the IP address fix and ran the checks |
| Claude, as a guide | Did the first file review, planned the trial, explained the code and commands, suggested the checks, wrote the IP address test and fix, and drafted this case study |
| Claude Code, in the virtual machine | Wrote the Python tool and its first 12 tests |

## Setup

| Item | What I used |
| --- | --- |
| Virtual machine | New Ubuntu 26.04.1 machine in VMware Workstation Pro 26H2 |
| Tools | uv 0.14.0, Claude Code 2.1.352 |
| Skill source | https://github.com/trailofbits/skills, path `plugins/modern-python/skills/modern-python` |
| Commit | `c8b882174a4a67ef0ff56ea9eb1f02fd62e764e5` |
| Data | Five made-up log lines, using IP addresses reserved for documentation |

Steps I took to lower the risk:

1. Checked the Ubuntu download against its published checksum. It matched.
2. Compared the fingerprint of Claude Code's signing key with the expected value. It matched.
3. Turned off shared folders and copy and paste between Windows and the virtual machine. I turned copy and paste back on briefly to bring in a list of commands, before the skill was added.
4. Turned copy and paste off again and took a snapshot, a saved copy I could return to, before adding the skill. Copy and paste stayed off for the whole skill trial. I turned it on again later, only to apply the fix in Finding 1.
5. Copied only the skill folder, then searched the project for hook files. There were none.
6. Started Claude Code in manual mode, so it would ask before making changes.

![VMware settings with drag and drop and copy and paste both unchecked](images/01-guest-isolation-off.png)

*Sharing between Windows and the virtual machine turned off.*

![Claude Code warning that the folder adds skills or plugins and that files there can run code](images/02-folder-trust-warning.png)

*Claude Code's warning before I trusted the project folder.*

## The test

I asked Claude Code to build a small Python project that counts failed logins by IP address, with tests.

The right answer was known before the tool was built: two failed logins from each of two addresses.

These are the first results, before the fix:

| Check I ran myself | Result |
| --- | --- |
| Ran the tool on the log | 2 and 2, as expected |
| Ran the tests | 12 passed |
| Added a line with `ip=banana` to a copy of the log | Counted as one failed login |

## Findings

### 1. The tool counted an invalid IP address (fixed)

- **Evidence:** It counted `banana` as an address. All 12 tests passed because none of them checked for this.
- **Why it matters:** Bad or altered log data could have appeared in results as if it were a real address.
- **Severity:** Low here, because this is a practice tool with made-up data.
- **Fix:** The tool now checks each address with Python's `ipaddress` module and skips the line if the address isn't valid.
- **Still open:** The tool doesn't report how many lines it skipped. In a real investigation, that count would matter.

![The tool counts banana once while all 12 tests pass](images/03-before-banana-counted.png)

*Before: 12 tests pass, but `banana` is counted.*

**How I fixed and checked it**

Claude wrote the test and the fix. I tried adding the fix by hand first, but some lines ended up in the wrong place. I then replaced the whole file with Claude's corrected version and ran the checks.

| Step | Result |
| --- | --- |
| Added a test that expects a line with `ip=banana` to be skipped | 1 failed, 12 passed. The test caught the problem. |
| Applied the fix and ran the tests again | 13 passed |
| Ran the tool on the log with the bad line | `banana` was gone. The two real totals were still 2 and 2. |
| Cleaned up spacing with `ruff`, then ran every check again | All checks passed, 13 tests passed |

![The new test fails because banana is accepted](images/04-new-test-fails.png)

*The new test fails before the fix.*

![13 tests pass and banana no longer appears](images/05-after-banana-skipped.png)

*After: 13 tests pass and `banana` is skipped.*

![ruff, ty and all 13 tests pass](images/06-final-checks-pass.png)

*Final checks after the spacing cleanup.*

### 2. The full plugin changes Python commands automatically

When a Claude Code session starts, the plugin's hook (a script that runs automatically) swaps in its own versions of commands like `python` and `pip` instead of using the real ones. Most of the time, its version stops the command and points to `uv` instead. Some `python` commands still go through to the real program. I left it out mainly because it runs by itself without asking me.

- **Evidence:** I reviewed the six hook files with guidance, not counting the authors' test files. Then I ran the `python` stand-in with `--version` and got an error instead of the version number.
- **Is it malicious?** I found no sign of that. The six files don't go online, delete files or use `sudo`, and the README explains the hook.
- **Limit:** I ran the stand-in directly. I did not install the full plugin or test it in a live session.

![The python stand-in returns an error for a version check](images/07-python-stand-in-error.png)

*The stand-in blocks a simple version check.*

**How this compares to a known attack technique**

PATH is the list of folders a computer searches to find a command. The hook puts its own folder first, so its versions are found before the real ones.

Attackers can use the same method. MITRE ATT&CK lists it as [T1574.007, Path Interception by PATH Environment Variable](https://attack.mitre.org/techniques/T1574/007/). In that technique, a malicious program goes in a folder that is searched before the real one.

**This plugin is not an attack.** It uses a similar method openly, to steer people toward `uv`. The comparison shows why I would check any tool that changes PATH.

### 3. Manual mode does not ask about everything

- **Evidence:** Claude Code ran one command that listed files and checked program versions, and it read the log, without asking me. Neither changed anything.
- **What I take from it:** If a file is in the project folder, assume the AI can read it. Keep sensitive data out.

### 4. Some approval choices are too broad

- **Evidence:** Claude Code offered to stop asking about any command starting with `uv run`. That can start almost any program, not just tests.
- **What I did:** I chose a one-time "Yes" for each request instead.

### 5. The AI cleared some warnings by turning rules off

- **Evidence:** Claude Code added exceptions to the settings of `ruff`, a tool that checks code for problems.
- **Review:** The exceptions covered style and layout. The only security rule turned off was `S101`, and only in the tests, where `assert` is normal.
- **What I take from it:** "All checks passed" means more when you know which checks were turned off.

## Setup problems I worked through

| Problem | What happened |
| --- | --- |
| VMware installer failed with a Windows Installer error | A later attempt worked. I did not confirm the cause. |
| The virtual machine had no network | VMware's network services were stopped. I got them running and changed the virtual network adapter type to `e1000`. |
| A long install command split in two when pasted | I replaced the broken entry using shorter commands. |

The setup problems taught me a few things. With the installer error, I learned not to assume the download was bad before checking whether the service was running. With the network problem, I learned to check whether the issue was in Ubuntu or Windows. I also saw how a command that gets split into two lines causes an error.

## What this does not prove

- It was one trial, with one small task and five log lines.
- It covers one version of the skill. Later versions need a new review.
- I did not test the full plugin or the safety of uv, ruff, ty or pytest themselves.

## Next steps

1. Make the tool report how many lines it skipped, and add a test for that.
2. Run the same task without the skill to see what difference the skill makes.

## What I would do differently

Next time, I would check any files or downloads in a VM before putting them on my own computer. I would also test bad data earlier and keep an approval log.
