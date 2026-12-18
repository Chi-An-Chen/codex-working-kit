# Codex Working Kit

I use Codex to build small prototypes, debug software, and plan experiments. This kit shares my [working agreements](AGENTS.md), [model preferences](config.toml), and one standalone skill, [`refine-user-intent`](skills/refine-user-intent/SKILL.md).

The skill turns a rough idea into a task you can test. It also works when you know exactly what change to ask for but are less sure it will solve the problem.

## Try the skill

Already using `clarify-ambiguous-requirements`? Follow the [migration steps](docs/setup.md#upgrade-from-clarify-ambiguous-requirements) to keep one installation.

Paste this line into a Codex chat with Skill Installer available.

```text
$skill-installer Install https://github.com/Chi-An-Chen/codex-working-kit/tree/main/skills/refine-user-intent
```

Then open a new chat and try this.

```text
$refine-user-intent
I want a tiny phone game where you dodge rain by sliding under awnings.
Make the street look incredible. Actually, I want to know if barely
making it under cover feels fun. One thumb, no art budget.
Rewrite this as a prompt for a coding agent. Don't build it yet.
```

**Example output**

> Build a one-screen prototype with placeholder shapes. Let me drag a character under an awning with one thumb just before the rain hits. Make the warning time adjustable and let me retry instantly. Check that reaching cover before the first drop counts as safe and arriving just after it counts as wet. Show me both timings so I can judge whether a narrow escape feels fair. Leave final artwork for later.

The rewritten prompt gives the developer something concrete to test and leaves the judgment about fun with the player. The skill stops at the prompt because that is what you asked for.

## When does Codex wait?

| Your request | Expected behavior |
| --- | --- |
| “Tell me what you think I mean.” | Restate the goal and the important assumption, then stop. |
| “Show me the approach and wait for my approval.” | Explain the proposed change and how to check it. Wait for your reply. |
| “Build it.” A product choice or research question is still open. | Recommend a direction and ask about the choice before committing to it. |
| “Build it.” A local test can settle the remaining uncertainty. | Run the test within scope, use the evidence, and verify the result. |

Codex can select the skill automatically. Mention `$refine-user-intent` explicitly when you want to use it. Routine edits can go straight to implementation.

## Use the parts independently

- [Setup and migration](docs/setup.md) covers local installation, updates, and rollback. The skill works with your existing model and instructions.
- [Worked examples](docs/workflow.md) show how to clarify a product choice, test a proposed fix, and challenge a research claim.
- [AGENTS.md](AGENTS.md) sets expectations for autonomy, evidence, and communication across projects.
- [config.toml](config.toml) contains my optional defaults, including `medium` reasoning for everyday work and `max` in Plan Mode.

## License

[MIT License](LICENSE) © 2026 Chi-An-Chen
