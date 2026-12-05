# Taps

Lets the user install, create, and publish agents (and skills, capabilities, workflows) that Octomind runs by tag.

A tap is a Git repository or local directory that follows a fixed layout. Each directory under `agents/` is a namespace. Its `default.toml` is the base agent, tag `<namespace>` (for example `developer`). Every other `<variant>.toml` is a variant, tag `<namespace>:<variant>` (for example `acme:reviewer`). `<namespace>:default` is the base agent. A specialty inside a field of work is a skill of the namespace; a variant is the exception, for a private tap, only when a skill cannot do the job.

## Tap (add, list, remove, publish)

Where it goes: nothing is edited by hand. `octomind tap` writes the registration to `<data-dir>/taps.toml`. GitHub taps are cloned to `<data-dir>/taps/<user>/octomind-<repo>/`. Local taps are symlinked at that same path. `<data-dir>` is `OCTOMIND_DATA_DIR` when set.

Minimal valid example:

```bash
octomind tap myorg/my-agents                      # GitHub clone
octomind tap myorg/my-agents ./octomind-my-agents # local directory (must exist)
```

Required fields and allowed values:
- The name must be exactly `user/repo`.
- For GitHub, `user/repo` is cloned from `github.com/user/octomind-repo`. The repository must be named `octomind-<repo>`.
- The local path must exist. Use `./` or an absolute path.
- `muvon/tap` is built in, always last in search order, and cannot be added or removed.

How it activates: immediately, no new session needed for the next `octomind run`. Search order for a tag is user taps in the order added, then `muvon/tap`. The first tap that has the file wins. GitHub taps refresh in the background at most every 15 minutes. A tag the clone does not have yet waits for the refresh that run started, up to 30 seconds, then is looked up once more. Local taps are live.

How to verify: `octomind tap` lists user taps. `octomind complete run` prints every tag found in the tap files.

Remove with `octomind untap myorg/my-agents`. This removes the registration and, for a local tap, the symlink only. A GitHub clone stays on disk. The manifest cache (below) is not cleared.

Publish: create a public GitHub repository named `octomind-<repo>` under your account, with `agents/<namespace>/default.toml` at the repository root. Others install it with `octomind tap <user>/<repo>`.

Pitfalls:
- Repository `myorg/my-agents` on GitHub will not install. It must be `myorg/octomind-my-agents`.
- Tap folders other than `agents/` do not replace the others: skills, capabilities, workflows, and plugins have their own folders (`skills/`, `capabilities/`, `workflows/`, `plugins/`).

## Agent manifest

Where it goes: `<tap>/agents/<namespace>/default.toml` for the base agent, `<tap>/agents/<namespace>/<variant>.toml` for a variant. Exactly two path levels. A symlink under `agents/<namespace>/` is not listed as an agent; one that points to a manifest of the same directory by its file name (`chief.toml -> default.toml`) is an alias, so the old tag `<namespace>:chief` starts the agent behind it (an info log line says so) and completion leaves it out.

Minimal valid example:

```toml
# Title: Demo Helper
# Description: Answer questions about one topic in short sentences.
capabilities = ["octomind/filesystem-read"]

[[roles]]
name = "demo"
system = "You answer questions. Working directory: {{CWD}}."
welcome = "Ready."
```

Required fields and allowed values:
- `# Title:` and `# Description:` comments before the first TOML table. Both are required when agents are listed or discovered.
- At least one `[[roles]]` entry. The first role's `name` is overwritten with the tag, so keep it equal to the tag.
- `capabilities = [...]` is optional and must sit at the top level, before any table header. Each entry is `name` (the agent's own tap first, then others in order), `octomind/name` (only the built-in tap), or `org/name` (the first connected tap owned by `org`). The capability's tools, servers, and `[deps]` are merged into the role.
- `[deps] require = ["org/tool"]` runs `<tap>/deps/org/tool.sh` with bash on every start, before tools load. Exit 0 means ok. The script must be safe to run repeatedly.
- `{{INPUT:KEY}}` asks the user once and saves the answer in `<data-dir>/inputs.toml`. `{{ENV:KEY}}` reads an environment variable. If unset, the user is asked and the value is appended to `./.env`. An empty but set variable is accepted. `{{CWD}}` is filled in when the prompt is built. Write `{{{{INPUT:KEY}}}}` for literal text.
- A capability whose wiring uses an unset or empty `{{ENV:KEY}}` is skipped and the agent starts without it.
- A variant is a complete manifest of its own; it inherits nothing from the base agent.

How it activates: `octomind run demo` fetches the manifest, expands capabilities, fills placeholders, runs deps, then merges it into config. A new session is needed after an edit, and the cache can hide the edit (see Pitfalls).

How to verify: `octomind complete run` must list the tag. This only checks the path, not the file content. Content errors show when the agent starts. A file `agents/<name>.toml` directly under `agents/` is an error that names the path it must have. An unknown variant is an error that lists the agents of its namespace.

Pitfalls:
- Manifest cache: fetched manifests are copied to `<data-dir>/agents/<tag>.<source>.toml`, with the `:` of a variant tag written as `_`. A cached copy is used while fresh (`[registry] cache_ttl_hours`). A stale copy is returned first and refreshed in the background. After editing a local tap, delete only that cache file before the next run.
- Removing a tap does not clear the cache, so an untapped tag may still run.
- `{{INPUT:KEY}}` in an unattended run (server, ACP, tap tool) fails if no value was stored. Run the agent once interactively first.
- `<tag>@version` parses but the version is ignored.

## Skill or variant

An agent covers a whole field of work and does the work itself. A specialty inside the field (a procedure, a format, a jurisdiction, a platform) is a skill of the namespace: this is how the community tap is built (34 base agents, about 330 skills, no variants). Choose in this order:
1. Extra instructions for a procedure, format, jurisdiction or platform: write a skill.
2. Extra tools on top of the base agent: write a skill that brings them with `capabilities:` in its frontmatter.
3. Its own system prompt and identity, its own set of capabilities (fewer or different tools), its own model, or its own safety rules: write a variant.

An owned skill lives at `<tap>/agents/<namespace>/skills/<skill>/SKILL.md` and applies to the base agent and every variant. A shared skill lives at `<tap>/skills/<skill>/SKILL.md` and is bound to namespaces by its `domains:` line. A skill is addressed by its bare name.

## Delegation (`# Uses:`)

Minimal valid example:

```toml
# Title: Marketing
# Description: Plan marketing work and hand parts of it to other agents.
# Uses: content, seo:audit
capabilities = ["octomind/orchestration"]

[[roles]]
name = "marketing"
system = "You plan marketing work."
welcome = "Ready."
```

Required fields and allowed values:
- The `orchestration` capability gives an agent the `tap` tool, which starts another agent or a copy of itself.
- A base agent with `orchestration` reaches the variants of its own namespace with no header.
- `# Uses: a, b` is read only on a base agent. It is a comma-separated list. An entry is `<namespace>`, `<namespace>:<variant>` or `*`, which stands for every other agent, variants included.
- A variant has no `# Uses:` header (it is not read); among installed agents it reaches only copies of itself. A copy cannot start copies.
- Loading the agent fails if an entry is empty, is the agent's own name, or names an agent that does not exist.

How to verify: `octomind run marketing` loads without a `# Uses:` error. A caller that is not a tap agent (a local role) reaches every installed agent.

Direct CLI runs prefer a same-named local role. Delegation does not: `tap` targets only tap-defined roles, never local config roles. Which agents may carry `# Uses:`, and which may use `*`, is checked by the tap's lint, not at runtime.

### Create a session-private variant

Use the orchestration `tap` tool, not the `octomind tap` CLI. Creating a role does not start it or install it.

1. Create the variant with a **variant slug** for `name` (not a full tag), a `description` for matching and a `system` prompt for the role. Optional: `model` and `tools`. If supplied, `tools` is an array of exact tool names, not wildcard grants.

   ```json
   {"action":"create","name":"summary","description":"Summarize supplied notes","system":"Summarize the supplied notes in three bullets.","tools":[]}
   ```

2. Use the **session-private tag returned by create**, not the slug, as `role`: `tap(action="run", role=tag, prompt="Summarize these notes: …")`.
3. To keep the role for later sessions, call `tap(action="persist", role=tag)`. It saves the role to the personal tap (a local folder Octomind owns, `<data dir>/personal-tap/`) with no approval prompt, like `mcp persist`. Saving again overwrites the earlier save, and it is refused when another tap provides that tag. Later sessions can match it with `run` or name it as `role`. Skip this step for a one-off role.
4. A saved role keeps the tool list it was created with. To change its prompt or tools, call `create` again with the same name, then `persist` again.
5. To delete a saved role, call `tap(action="unpersist", role=tag)`. Only roles in your own namespace can be deleted.

## New tap (`tap init`)

Where it goes: `./octomind-<repo>` in the current directory, or the path given with `--dir`. It must not exist or must be empty.

Minimal valid example:

```bash
octomind tap init myorg/my-agents --agent my-agents
```

Required fields and allowed values:
- `user/repo` as the tap name.
- `--agent NAME` is optional: lowercase letters, digits and hyphens, no `:`. It defaults to the repo name. The starter is written to `agents/<name>/default.toml`.
- `--dir DIR` is optional.

How it activates: the command renders the scaffold from the `muvon/tap` clone, runs the scaffold's validate command, runs `git init`, and registers the directory as a local tap. It clones `muvon/tap` on first use, so it needs network then. Then run `octomind run my-agents`.

How to verify: the output prints `name`, `dir`, `agent`, and `next`. `octomind tap` then lists the new tap as local.

Pitfalls:
- It fails if the tap name is already registered. Run `octomind untap` first.
- A scaffold validate failure removes the directory it created.
- The scaffold validator may need Python 3.11 or later with TOML support, and bash.

## Model for one tap agent

Where it goes: a sibling file such as `<data-dir>/config/taps-models.toml`, never `config.toml`. Don't confuse it with `<data-dir>/taps.toml`, which records registered taps.

```toml
[taps]
"demo" = "octohub:auto"
"acme:reviewer" = "openai:gpt-5.6-luna"
```

Required fields and allowed values: key is a tag or a namespace. `"acme:reviewer"` applies to that variant; `"acme"` applies to the base agent and every variant without a key of its own; an exact tag wins over its namespace. Value is `provider:model`. It replaces only the model name.

How it activates: on the next `octomind run demo`. The runtime `-m` flag and an explicit model in the manifest role win over this mapping.

How to verify: `octomind config --validate`.

Pitfalls: a tag typed with a different spelling (for example with `@version`) does not match the key.
