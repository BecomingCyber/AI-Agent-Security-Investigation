# AI Skill Vetting Checklist

Use this before installing a third-party AI agent skill. A skill is a set of instructions, sometimes with scripts, that can direct an agent to run commands. Review it the way you would review code.

This is a static review. Passing it means no problem was found in the version you read. It does not prove the skill is safe.

## Record

| Field | Entry |
| --- | --- |
| Skill name | |
| Repository URL | |
| Commit hash reviewed | |
| License | |
| Reviewer and date | |
| Tools or AI assistance used | |

## 1. Source

- [ ] The repository belongs to the publisher it claims to. Reach it from the publisher's own site, not a repost.
- [ ] The skill still exists on the main branch. If not, read the commit that removed it.
- [ ] The repository is not archived or marked unmaintained. Check the README and the GitHub banner.
- [ ] The commit history shows who maintains it and when it last changed.
- [ ] The version is a stable release, or you accept the risk of a pre-release.
- [ ] Stars were not counted as evidence of safety. They belong to the whole repository.

```bash
git clone https://github.com/OWNER/REPO reviewed-repo
git -C reviewed-repo rev-parse HEAD
git -C reviewed-repo log --oneline -- PATH/TO/SKILL
```

## 2. Files

- [ ] List every file, including hidden ones, before reading any.
- [ ] Read `SKILL.md`, every reference file, every template and every script.
- [ ] Look one level up for plugin files. Hooks and tool servers often sit outside the skill folder.
- [ ] Check for hidden Unicode characters and HTML comments.

```bash
find reviewed-repo/PATH/TO/PLUGIN -type f
grep -rnE 'curl|wget|eval|base64|sudo|rm -rf|TOKEN|<!--' reviewed-repo/PATH/TO/PLUGIN
```

A search only points to lines worth reading. It does not replace reading the files.

## 3. Behavior

| Question | Finding | Evidence (file and line) |
| --- | --- | --- |
| What runs automatically, and when? | | |
| What commands does it tell the agent to run? | | |
| Does it pre-approve its own tools, such as with `allowed-tools`? | | |
| Does it download and run code from the internet? | | |
| Does it fetch its instructions from the internet each time it runs? | | |
| Which outside hosts does it contact, and what does it send? | | |
| Which credentials, sign-ins or environment variables does it use? | | |
| Where does it store cookies or tokens, and are they protected? | | |
| Does setup require making any of your data public? | | |
| What can it change or delete? | | |
| Does it bring in untrusted text, such as web pages or papers? | | |
| Does anything go beyond its stated purpose? | | |

## 4. Smallest safe install

- [ ] Install only the skill you need, not the full bundle.
- [ ] Prefer the skill folder over a plugin if the plugin adds hooks you do not need.
- [ ] Leave credentials unset unless the task requires them.
- [ ] Pin the commit hash you reviewed, including any instructions the skill would otherwise fetch live.
- [ ] Know how to remove it.

## 5. Trial

- [ ] Use an empty project with synthetic data.
- [ ] Use an isolated virtual machine with shared folders, clipboard sharing and drag and drop turned off.
- [ ] Start the agent in a mode that asks before each action. In Claude Code, run `claude --permission-mode default`.
- [ ] Log each command the agent asks to run.
- [ ] Decline any command you cannot explain.
- [ ] Compare the result with doing the task without the skill.

## 6. Decision

| Decision | Use when |
| --- | --- |
| Approve | Every file was read, behavior matches the purpose, and the trial passed |
| Approve with limits | Useful, but only with named restrictions |
| Defer | Unstable, unclear or not needed yet |
| Reject | Abandoned, deceptive or riskier than it is useful |

**Decision:**

**Restrictions:**

**What was not tested:**

**Review again when:** the skill updates, or on this date:
