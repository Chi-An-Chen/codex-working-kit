# Codex Working Kit

I use this kit to give Codex my everyday working agreements, set different reasoning levels for coding and planning, and help it spot requests that could mean two different things.

## Try the skill

Imagine a photo appears in both **Travel** and **Favorites**. You ask Codex to add a button that removes the photo from Travel. Should the photo disappear from Favorites too?

That question changes the code, the test, and what happens to the original photo. The [clarify-ambiguous-requirements skill](skills/clarify-ambiguous-requirements/SKILL.md) helps Codex spot decisions like this before it acts.

Paste this line into a Codex chat with Skill Installer available.

```text
$skill-installer Install https://github.com/Chi-An-Chen/codex-working-kit/tree/main/skills/clarify-ambiguous-requirements
```

Open a new chat and try this prompt.

```text
$clarify-ambiguous-requirements
Add a button to remove a photo from an album. I want the photo gone.
What should we clarify before writing code? Don't change any files yet.
```

A useful reply would ask, “If I remove a photo from Travel, should it stay in Favorites and in my library?” Once you answer, Codex can turn that choice into a test.

You can also let Codex choose the skill automatically. Mention it by name when you want to be sure it runs. For an offline install or an update, see the [setup guide](docs/setup.md#install-the-skill-from-a-local-copy).

## Use the parts you want

Each part works independently. Trying the skill leaves your existing model and instructions in place.

| File | What I use it for |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Give Codex room to make reversible decisions, investigate root causes, and verify its work. |
| [config.toml](config.toml) | Use GPT-6.3 Astra with `medium` reasoning for everyday work and `max` in Plan Mode. |
| [SKILL.md](skills/clarify-ambiguous-requirements/SKILL.md) | Separate the outcome I want from a fix I suggested, especially when I correct myself mid-sentence. |

[Set up Codex](docs/setup.md) to merge selected preferences without overwriting local settings. [See the examples](docs/workflow.md) for muting sale alerts while keeping delivery updates, fixing a search box, and recognizing when a request is clear enough to act on.

## License

[MIT License](LICENSE) © 2026 Chi-An-Chen
