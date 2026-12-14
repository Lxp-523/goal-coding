# Goal Coding

[简体中文](README.zh-CN.md) · [Examples](examples/) · [Evaluation scenarios](evals/scenarios.md) · [Changelog](CHANGELOG.md)

Describe the outcome you want. **Goal Coding** guides your coding agent to investigate the current behavior, make the smallest change that meets your requirements, and show what it verified.

> Make checkout twice as fast, but keep the address review step.

For that request, the agent should measure the whole flow, identify the slow step, and retest under the same conditions. An API that runs twice as fast does not prove that checkout takes half the time.

## Try it

1. Install the skill using one of the options below. Start a new conversation in the target project.
2. Select `goal-coding` and state your goal. Include any constraints that must hold.
3. For a read-only review, say so: “Find out why the last page is missing from exports. Explain the cause without editing files.”

The agent should ask about consequential business choices, not details it can find in the project. When you request implementation, it should continue through verification. Actions such as publishing, deleting data, and changing production still require authorization.

## Install

**From a release:** choose `goal-coding-v0.1.0.zip` under **Releases → Assets**, not the automatic source archive. Use the ZIP directly for upload clients. For folder-based clients, extract the whole `goal-coding` directory. The entry point must be `goal-coding/SKILL.md` without an extra folder level.

**From a repository:** if you use the [Skills CLI](https://skills.sh/docs/cli), replace `OWNER` with the GitHub account or organization that hosts this repository. Select your client when prompted.

```text
npx skills add OWNER/goal-coding --skill goal-coding
```

From a local checkout, use `npx skills add . --skill goal-coding`. Manual installation requires neither Node.js nor any other skill.

### Client setup

- **Codex:** put the folder in `~/.agents/skills/` or the project's `.agents/skills/`. Select it from the skills list, or use `$goal-coding` in the CLI or IDE extension.
- **Claude Code:** use `~/.claude/skills/` or `.claude/skills/`, then `/goal-coding`.
- **Claude web and desktop:** if custom skills are available, enable code execution and file creation, upload the ZIP in **Skills**, and enable it. This does not grant access to a local repository.
- **Cursor:** use `~/.cursor/skills/` or `.cursor/skills/`, then `/goal-coding` in an Agent conversation.
- **WorkBuddy:** upload the ZIP from the Skills page, confirm that the skill is enabled, and select it in a new local task.
- **DeepSeek Harness (DSH):** use `~/.dsh/skills/` or `.dsh/skills/`, then select the skill from the `/` menu. The default local provider can also share `.agents/skills/` with Codex.

Install one copy per client. In a remote session, check which host supplies skills. These instructions describe intended compatibility, not a claim that every client or version has been tested. The packaged instructions and examples are in Simplified Chinese. The skill asks the agent to reply in your language.

## Check the installation

Select the skill and send this prompt without providing the expected answers:

> Use goal-coding. Return the second level-two heading in the skill entry file and all level-two headings in its bundled references/verification.md. Quote the headings in their original language. Read only these two files. Do not run the project or modify anything. Report any missing file.

Expect `按当前环境执行`, followed by `根据风险选验证方法`, `证据适用范围`, and `交付检查`. When available, inspect the tool trace to confirm both files came from this installation. This checks resource access, not the ability to modify or test your application.

## What ships

[SKILL.md](SKILL.md) selects only the methods needed for the task. The package includes seven [reference guides](references/), four [templates](assets/), and worked examples for [features](examples/new-feature.md), [bugs](examples/bug-fix.md), [optimization](examples/optimization.md), and [resuming work](examples/complex-task.md).

- **Does it run a separate service?** No. Your client supplies the model, tools, permissions, and execution environment.
- **Can it resume in a new chat?** Provide a handoff or the existing plan. It cannot assume that a previous conversation is available.
- **How do I evaluate it?** Run the [scenarios](evals/scenarios.md) independently and score them with the [criteria](evals/criteria.md). Static checks cannot establish model behavior.

See [Contributing](CONTRIBUTING.md) for validation and release instructions. Distributed under the [MIT License](LICENSE). The workflow draws on Matt Pocock’s engineering skills and DietrichGebert’s Ponytail. See [third-party notices](THIRD_PARTY_NOTICES.md).
