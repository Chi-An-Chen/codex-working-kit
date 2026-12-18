# Set up Codex

[Home](../README.md) · [Examples](workflow.md)

Choose the Codex environment you want to change. `CODEX_HOME` points to its configuration directory and defaults to `~/.codex`. Back up any files you plan to edit. If a file is a symbolic link, check its destination first.

## Upgrade from clarify-ambiguous-requirements

`refine-user-intent` replaces `clarify-ambiguous-requirements`. It also covers clear requests with an untested solution, prototype design, and research questions. The old installation URL and manual invocation name have changed.

1. Check where you installed the previous skill. Look under `$CODEX_HOME/skills` (usually `~/.codex/skills`), `~/.agents/skills`, or a project's `.agents/skills`.
2. Move the old `clarify-ambiguous-requirements` folder to a backup location outside all skill directories. Renaming it inside `skills` can leave it discoverable.
3. Install the new folder with [Skill Installer](../README.md#try-the-skill) or the local instructions below. Keep any local customizations for comparison. Update saved prompts to use `$refine-user-intent`.
4. In a new session, verify the new name appears once and the old name is gone. To revert, move the new folder out and restore your backup.

## Install the skill from a local copy

If you used [Skill Installer](../README.md#try-the-skill), skip to verification below. Otherwise, copy the entire [skill folder](../skills/refine-user-intent) into the `skills` directory under your Codex home. Keep the folder name so the final path ends in `skills/refine-user-intent/SKILL.md`.

On macOS or Linux, run the following from the root of the downloaded or cloned repository. The second `mkdir` stops the copy if the destination already exists.

```bash
name=refine-user-intent
dest="${CODEX_HOME:-$HOME/.codex}/skills"
test -f "skills/$name/SKILL.md" &&
  mkdir -p "$dest" &&
  mkdir "$dest/$name" &&
  cp "skills/$name/SKILL.md" "$dest/$name/"
```

**Verify the installation.** Open a new chat and look for `refine-user-intent` in the Codex CLI `/skills` list. Try the [game prompt](../README.md#try-the-skill). If the skill is missing, check the selected environment and restart Codex.

**Update an existing copy.** Compare the two versions of `SKILL.md` first. Move the old folder outside `skills` as a backup, then reinstall. Reapply any local edits you want to keep.

## Choose where the working agreements apply

Use [AGENTS.md](../AGENTS.md) in your Codex home for personal defaults across projects, or in a repository root for one project. Merge relevant sections with any existing instructions. Keep team conventions, build commands, and acceptance criteria.

A nonempty `AGENTS.override.md` takes precedence at the same level. Instructions closer to the working directory can also change the behavior. See [how Codex discovers instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

The agreement about Ponytail applies only when you explicitly request that plugin. The kit works without it.

## Merge model preferences

The [configuration file](../config.toml) contains a selection of preferences. If you only want the reasoning levels, use these two top-level keys.

```toml
model_reasoning_effort = "medium"
plan_mode_reasoning_effort = "max"
```

Update existing keys in place. Add new top-level keys before the first table header. If your file already has a `[features]` table, merge the `memories` key into it. Leave your project trust settings, sandbox, credentials, notifications, plugins, and MCP connections in place.

| Preference | My setting | What to check |
| --- | --- | --- |
| `model` | `gpt-6.3-astra` | Keep a model available to your account. |
| `model_context_window` | `500000` | Confirm that your model supports this size. |
| `web_search` | `live` | Choose the search behavior appropriate for your environment. |
| `model_verbosity`, `personality` | `medium`, `pragmatic` | These control the answer's detail and style. |
| `service_tier`, `model_reasoning_summary` | `default`, `auto` | These are independent of reasoning effort. |
| `features.memories` | `true` | Keep your existing value if your data policy requires it. |

To review the differences before editing, open this repository in Codex and try the following prompt.

```text
Compare this project's AGENTS.md and config.toml with my global Codex settings.
Summarize only the working agreements and the preferences shown in this kit.
Flag unsupported settings. Omit private paths, credentials, and unrelated values.
Recommend a merge without writing any files.
```

## Validate and roll back

On a Codex CLI version that supports this command, run it outside the project directory to check the startup configuration. This example uses a macOS or Linux shell.

```bash
codex app-server --strict-config --print-startup-config >/dev/null
```

An exit status of zero means the startup check passed. Open a new chat to confirm the active model and reasoning level. If a setting is unsupported, consult the [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).

To roll back, restore your backup or undo just the keys and sections you added. To disable the skill, move its folder out of the skills directory and restart Codex. Check for other copies if it still appears. See the [official skills guide](https://learn.chatgpt.com/docs/build-skills).
