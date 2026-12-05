# Evidence for references/taps.md

`D` = `doc/` and `S` = `src/` in https://github.com/muvon/octomind (branch `master`); rows cite the file, not a line: search the file for the quoted text. Rows were checked on 2026-11-08 (Octomind 0.70.0), except the rows on namespaces, variants, skills, delegation, `tap init`, the manifest cache and `[taps]`, which were checked on 2026-11-28 against the working tree of the release that follows 0.74.0.
Code beats docs. Throwaway test dir: `OCTOMIND_DATA_DIR=/tmp/ocm-taps-test/data`; local tap add/list/remove, `complete run`, `[taps]`+`[registry]` sibling file validated against the real binary. `tap init` and `octomind run` not run (network / model).

claim | source | verbatim quote

## Tap
Registration stored in taps.toml under data dir | D/integration/04-tap-system.md | "Tap registrations are stored in `taps.toml`; `[taps]` in"
Clone dir is taps/<user>/octomind-<repo> | D/integration/04-tap-system.md | "lives at `taps/<user>/octomind-<repo>/`"
Local taps are symlinks at that path | S/agent/taps.rs | "Local taps:  `~/.local/share/octomind/taps/user/octomind-repo/` (symlink → local path)"
Data dir is OCTOMIND_DATA_DIR when set | D/integration/04-tap-system.md | "`OCTOMIND_DATA_DIR` when set, otherwise `~/.local/share/octomind`"
Add GitHub tap and local tap commands | D/integration/04-tap-system.md | "octomind tap myorg/my-agents"
Local tap command form | D/integration/04-tap-system.md | "octomind tap myorg/my-agents ./octomind-my-agents"
Name must be user/repo | S/agent/tap_scaffold.rs | "Tap name must be in 'user/repo' format, got: {}"
GitHub URL maps repo to octomind-repo | S/agent/taps.rs | "format!(\"https://github.com/{}/octomind-{}\", parts[0], parts[1])"
Local path must exist | S/agent/taps.rs | "Local tap directory does not exist: {}"
Use ./ or absolute path | D/integration/04-tap-system.md | "Use `./` or an absolute path so the symlink target resolves correctly."
muvon/tap cannot be added | S/agent/taps.rs | "is the built-in default tap — it's always active and cannot be re-added"
muvon/tap cannot be removed | S/agent/taps.rs | "is the built-in default tap and cannot be removed"
muvon/tap is last fallback | D/integration/04-tap-system.md | "The default tap `muvon/tap` is always present as the **last-priority fallback**."
Search order user taps then default | D/integration/04-tap-system.md | "1. User-added taps (in order added)"
First tap wins | D/integration/04-tap-system.md | "the **first-listed tap wins**"
GitHub taps refresh every 15 min in background | S/agent/taps.rs | "const TAP_REFRESH_INTERVAL: Duration = Duration::from_secs(15 * 60);"
Refresh is background; only a lookup that found nothing waits for it | S/agent/taps.rs | "The pull is never awaited on the caller's path" ; "Only a lookup that found nothing waits for it, through"
That wait is at most 30 seconds | S/agent/taps.rs | "const REFRESH_WAIT_LIMIT: Duration = Duration::from_secs(30);"
Local taps are live | D/integration/04-tap-system.md | "Local taps are live symlinks,"
Listing user taps | S/commands/tap.rs | "Tap to add in `user/repo` format. Omit to list all active taps."
Tag list for completion comes from tap files, no network | S/agent/taps.rs | "Uses only locally cached tap data — no network calls."
Untap removes registration and local symlink only | D/integration/04-tap-system.md | "Removing a local tap deletes its registration and symlink, preserving the source directory."
GitHub clone stays | D/integration/04-tap-system.md | "Removing a GitHub tap leaves"
Untap does not clear manifest cache | D/integration/04-tap-system.md | "Neither operation clears the separate agent manifest cache."
Remote repo must be named octomind-<repo> | D/integration/04-tap-system.md | "Remote installation expects a repository named"
Example mapping myorg/my-agents to octomind-my-agents | D/integration/04-tap-system.md | "for `myorg/my-agents`, that is `myorg/octomind-my-agents`."
Publish: public repo with agents path, install by tap command | D/use-cases/16-build-and-share-an-agent.md | "create a repository named exactly `octomind-release-kit` under the account entered in step 1."
Publish: public repo and install command | D/use-cases/16-build-and-share-an-agent.md | "Use a public repository for this example."
Other folders in a tap | D/integration/04-tap-system.md | "`deps/`, `skills/`, `capabilities/`, `workflows/`, and `plugins/`"
Tap layout agents/namespace/default.toml and agents/namespace/variant.toml | D/integration/04-tap-system.md | "Each directory under `agents/` is a **namespace**."
Workflows in tap read from workflows/<name>.toml | S/agent/taps.rs | "Reads `<tap>/workflows/<name>.toml`, first tap wins"

## Agent manifest
Path <tap>/agents/<namespace>/<variant>.toml, `default` for the base agent | S/agent/taps.rs | "Ok(self.agents_dir()?.join(namespace).join(format!(\"{variant}.toml\")))"
Tag is `<namespace>` or `<namespace>:<variant>`, each lowercase letters, digits, hyphens | S/agent/registry.rs | "a tag is '<namespace>' or '<namespace>:<variant>', each lowercase letters, digits and hyphens, starting with a letter"
Title and Description header comments required | S/agent/registry.rs | "is missing required `# Title:` header comment."
Description required | S/agent/registry.rs | "is missing required `# Description:` header comment."
Header scan stops at first non-comment line | S/agent/registry.rs | "Stop at first non-comment, non-blank line — header block ends here."
Used by discovery only | D/integration/04-tap-system.md | "For discovery, `# Title:` and `# Description:`"
Role name overwritten with tag | S/agent/resolver.rs | "table.insert(\"name\".to_string(), toml::Value::String(role_name.to_string()));"
Only first role renamed | S/agent/resolver.rs | "if let Some(toml::Value::Table(table)) = roles.first_mut() {"
Need at least one roles entry | S/agent/resolver.rs | "must define at least one new [[roles]] entry"
capabilities is a top-level array | S/agent/registry.rs | "let cap_names: Vec<String> = match value.get(\"capabilities\") {"
Top level, before tables | D/integration/04-tap-system.md | "Put capability"
Bare name: agent's own tap first, then others | S/agent/registry.rs | "Unprefixed: agent's own tap first so a tap always wins for its own"
octomind/ prefix pins baseline tap | S/agent/registry.rs | "let root = if prefix == BASELINE_TAP_PREFIX {"
org/ prefix pins first tap with that owner | S/agent/registry.rs | ".find(|tap| tap.name.split('/').next() == Some(prefix))"
Capability merges deps, server_refs, allowed_tools, servers | S/agent/registry.rs | "/// - `[deps] require` → union"
Capability servers deduped by name | S/agent/registry.rs | "/// - `[[mcp.servers]]` blocks → append (deduplicated by name)"
Capability skipped when env key unset | S/agent/registry.rs | "Capability '{}' skipped — set {} to enable it"
Skip applies to unset or empty key | D/integration/04-tap-system.md | "A capability whose wiring references an unset or empty"
deps require maps org/tool to deps/org/tool.sh | S/agent/deps.rs | "let script_path = deps_root.join(format!(\"{entry}.sh\"));"
Dep scripts run with bash | S/agent/deps.rs | "Command::new(\"bash\")"
Exit non-zero aborts | S/agent/deps.rs | "if !output.status.success() {"
Runs on every resolution, idempotent | D/integration/04-tap-system.md | "**on every resolution** of an agent tag (not just the first run)"
Runs before MCP init | D/integration/04-tap-system.md | "Run **after** `{{INPUT}}`/`{{ENV}}` placeholder resolution and **before** MCP initialization."
Resolution order | S/agent/resolver.rs | "// Resolve capabilities before input/env/dep resolution"
INPUT asked once, saved to inputs.toml | S/agent/inputs.rs | "let value = if let Some(v) = stored.get(key) {"
inputs.toml under data dir | S/agent/inputs.rs | "get_octomind_data_dir()?.join(\"inputs.toml\")"
INPUT saved after prompt | S/agent/inputs.rs | "save_input(key, &v)?;"
ENV set (even empty) used directly | S/agent/inputs.rs | "let value = match std::env::var(key) {"
ENV unset prompts then appends to ./.env | S/agent/inputs.rs | "save_env_to_dotenv(key, &v)?;"
CONFLICT: ENV doc comment says non-empty; code accepts empty | S/agent/inputs.rs | "/// - If already set in the environment (and non-empty), use it directly."
Escape with doubled braces | D/integration/04-tap-system.md | "the braces (`{{{{INPUT:KEY}}}}`)."
CWD resolved when prompt is built | D/integration/04-tap-system.md | "CWD resolves later when rendering prompts."
Non-interactive runs fail on missing value | S/agent/inputs.rs | "Missing required value '{key}' and this run is non-interactive. {remedy}"
ACP and server processes are non-interactive | S/agent/inputs.rs | "`octomind server` (stdin is nothing) and `octomind acp` (stdin is the"
Manifest cache path; `:` of a variant tag written as `_` | D/integration/04-tap-system.md | "agents/<tag>.<source>.toml" ; "The `:` of a variant tag is written as `_`"
Cache under data dir | S/agent/registry.rs | ".join(\"agents\")"
Fresh cache used directly | S/agent/registry.rs | "if cache.exists() && !is_stale(&cache, registry.cache_ttl_hours) {"
Stale cache returned, refreshed in background | S/agent/registry.rs | "// If stale but exists, return cached and refresh in background"
cache_ttl_hours default 24 (config key) | S/config/registry.rs | "24"
Remove only cached file to force fresh read | D/integration/04-tap-system.md | "To force a synchronous read for one locally edited"
Removing tap does not invalidate cache | D/integration/04-tap-system.md | "Changing tap priority or removing a tap does not invalidate this tag-keyed cache."
Version parsed but ignored | S/agent/registry.rs | "let (name, _version) = parse_tag(tag)?;"
A tag with `:` that no tap has is an error | S/agent/resolver.rs | "if name.contains(':') {" ; "Agent '{name}' is not in any installed tap"
Run command after `tap init` | D/integration/04-tap-system.md | "octomind run my-agents"

## Namespaces, variants, skills and delegation
The directory is a namespace; `default.toml` is its base agent | D/integration/04-tap-system.md | "Each directory under `agents/` is a **namespace**. Its `default.toml` is the **base agent** of the namespace"
Code: every other `*.toml` is `<ns>:<variant>` | S/agent/taps.rs | "`agents/` is a namespace: its `default.toml` is the agent `<ns>` and every other" ; "`*.toml` is the agent `<ns>:<variant>`."
`<ns>:default` is `<ns>` | S/agent/registry.rs | "/// The canonical form of a tag: `<ns>:default` is the base agent `<ns>`."
A namespace may hold variants and no `default.toml` | S/agent/taps.rs | "A namespace may have variants and no" ; "`default.toml`."
A flat `agents/<name>.toml` is an error naming the path it must have | S/agent/taps.rs | "which is no longer read. Move it to {}"
Unknown variant lists the namespace's agents | S/agent/taps.rs | "There is no agent '{tag}': namespace '{namespace}' has the agents {}"
Skill or variant: a skill is the default, a variant the exception | D/integration/04-tap-system.md | "An agent covers a whole field of work and does the work itself." ; "34 base agents, about 330 skills, no variants." ; "A variant (`<namespace>:<variant>`) is the exception."
Community tap counts (checked 2026-11-28) | muvon/octomind-tap | 34 `agents/*/default.toml`, 0 variants; 48 `skills/*/` plus 283 `agents/*/skills/*/` = 331 skills
Owned skill at `agents/<ns>/skills/<skill>/`, shared skill at `skills/<skill>/` | S/agent/taps.rs | "`Some(ns)` for" ; "`agents/<ns>/skills/<skill>/`, `None` for the shared `skills/<skill>/`."
Owned skill takes its domain from its location; a shared skill keeps `domains:` | S/mcp/runtime/skill.rs | "its owner namespace by location (base agent and variants), so its own `domains:` line is" ; "not read; a shared skill keeps it."
Capability `domains` lists namespaces | S/agent/registry.rs | "let namespace = namespace_of(current);" ; "cap_domains.is_empty() || cap_domains.iter().any(|d| d == namespace)"
`tap` tool comes from the `orchestration` server | D/integration/04-tap-system.md | "Inside a running session, the model can hand a task to another agent using the `tap` tool from the `orchestration` builtin server."
`orchestration` capability wires that server | muvon/octomind-tap capabilities/orchestration/default.toml | "server_refs = [\"orchestration\"]" ; "allowed_tools = [\"orchestration:*\"]"
For direct CLI runs, a local role with the agent's name wins | S/agent/resolver.rs, `resolve_config_and_role` | `if config.roles.iter().any(|r| r.name == tag) {`
A base agent reaches the variants of its namespace; `# Uses:` adds `<ns>`, `<ns>:<variant>` or `*` | S/agent/resolver.rs | "/// A base agent (`<ns>`, `caller_is_tap_agent`) reaches the variants of its own namespace, as" ; "/// or `*` for every other agent, variants included."
A variant reaches nobody; its `# Uses:` is not read; it can start copies of itself | S/agent/resolver.rs ; S/mcp/orchestration/tap_route.rs | "nobody: its `# Uses:` header is not read." ; "if tag.contains(':') {" ; "if names_itself || reaches_nobody_else {"
Header prefix parsed by the CLI | S/agent/registry.rs | "const HEADER_USES: &str = \"# Uses:\";"
A bad header fails the load: empty entry, own name, missing agent | S/agent/resolver.rs | "`{tag}` declares `# Uses: {}`, which has an empty entry" ; "{declared}, which is its own name" ; "{declared}, but no such agent exists"
Docs state the same | D/integration/04-tap-system.md | "A base agent with the `orchestration` capability reaches the variants of its own namespace, with no header." ; "A variant has no `# Uses:` header (the runtime does not read one) and reaches only copies of itself."
No match: error text and judgement plugin | S/mcp/orchestration/tap_route.rs | "No agent was matched to this task."
Role filters of guardrails and plugins match the tag or its namespace | S/config/guardrails.rs | "entry == current || entry == namespace_of(current)"
MCP `auto_bind` stays exact | S/config/mcp.rs | ".map(|roles| roles.iter().any(|r| r == role_name))"

## Tap delegation contract

Source: approved 2026-11-28 implementation brief for the release following 0.74.0. These are contract requirements, not test results from the older installed binary.

Claim | Source wording
--- | ---
No legacy config table, server or generated tools | “Octomind is removing [[agents]], builtin agent server, runtime:agent and agent_* tools.”
Delegation and CLI lookup differ | “Only tap-defined roles can be delegated to; direct CLI local roles preserved.”
Create takes a variant slug, description and system prompt; model and exact tool list are optional | “tap(create, name=variant slug, description, system, optional model/tools array of exact names) returns session-private tag”
Run uses the returned tag | “tap(run, role=tag) runs”; S/mcp/orchestration/tap.rs, `get_tap_function`: “Prompt for run or send”
Persist saves to the personal tap without an approval prompt (like `mcp persist`), overwrites an earlier save; `unpersist` deletes it | Revised 2026-11-28 contract: “tap(persist, role=tag) saves to the personal tap with no approval prompt; saving again overwrites; tap(unpersist, role=tag) deletes a saved role in the caller's namespace.”

## tap init
Command and flags | S/commands/tap.rs | "/// Starter agent's name: lowercase letters, digits and hyphens. Defaults to the" ; "/// repo name. The agent is written to `agents/<name>/default.toml`."
Example command | D/integration/04-tap-system.md | "octomind tap init myorg/my-agents --agent my-agents"
--dir flag | S/commands/tap.rs | "/// Destination directory (defaults to ./octomind-<repo>)."
Default dir ./octomind-<repo> | S/agent/tap_scaffold.rs | "None => std::env::current_dir()?.join(&tokens[\"__TAP_REPOSITORY__\"]),"
The starter is a namespace name, so no `:` | S/agent/tap_scaffold.rs | "/// Check the starter agent's name from `--agent`: a namespace, so no `:`." ; "if !is_valid_agent_name(arg) {"
Docs state the same | D/integration/04-tap-system.md | "`--agent` names the starter agent and defaults to the repo name. The name is lowercase letters, digits and hyphens," ; "starting with a letter, so it has no `:`. The starter is written to `agents/<name>/default.toml`"
Output `next` row is `octomind run <starter tag>` | S/commands/tap.rs | "&format!(\"octomind run {}\", outcome.agent_tag).bright_cyan().to_string(),"
Destination must be missing or empty | S/agent/tap_scaffold.rs | "Destination is not empty: {} — refusing to overwrite"
Already-registered tap refused | S/agent/tap_scaffold.rs | "Tap '{}' is already registered — remove it first with `octomind untap {}`"
Scaffold comes from muvon/tap, cloned if absent | S/agent/tap_scaffold.rs | "taps::ensure_default_tap()?;"
Steps: render, validate, git init, register | S/agent/tap_scaffold.rs | "`octomind tap init` — bootstrap a new user tap from the default tap's scaffold."
Validate command runs with sh -c | S/agent/tap_scaffold.rs | ".args([\"-c\", validate])"
Validate failure removes created dir | S/agent/tap_scaffold.rs | "// Only remove what this run created; never touch a pre-existing directory."
git init | S/agent/tap_scaffold.rs | ".args([\"init\", \"--quiet\"])"
Registered as local tap | S/agent/tap_scaffold.rs | "taps::add_tap(&format!(\"{} {}\", tap_id, abs.display()))?;"
Output rows name, dir, agent, next | S/commands/tap.rs | "key_width([\"name\", \"dir\", \"agent\", \"next\"])"
Validator may need Python 3.11 and bash | D/use-cases/16-build-and-share-an-agent.md | "require Bash and Python with TOML support."
Python 3.11 or later | D/use-cases/16-build-and-share-an-agent.md | "Use Python 3.11 or later for that check."

## Model for one tap agent
[taps] maps tag or namespace to model | D/integration/04-tap-system.md | "A key is a tag or a namespace."
Applied to model name at resolve | S/agent/resolver.rs, `resolve_config_and_role` | "merged.model_profile.model = tap_model.clone();"
A symlink `<alias>.toml` to a manifest of the same directory is an alias; listings skip it; resolving one logs a notice | S/agent/taps.rs, `resolve_alias_tag`, `alias_target_variant` | "A tap renames an agent by leaving a symlink under the old name: `chief.toml -> default.toml`" ; "keeps `<ns>:chief` working as `<ns>`. Agent listings skip the link" ; "a link that leaves its namespace directory" ; "`{}` is an alias of `{}`; using `{}`"
A saved session role that is an alias resumes as its target | S/session/chat/session/core.rs | "A saved role renamed since (an alias its tap keeps as a symlink) resumes as the"
Exact tag first, then an alias, then the namespace | S/agent/resolver.rs, `resolve_config_and_role` | ".get(name)" ; ".or_else(|| aliases.iter().find_map(|alias| config.taps.get(alias)))" ; ".or_else(|| config.taps.get(namespace_of(name)))"
Namespace key applies to the base agent and every variant; exact tag wins | D/integration/04-tap-system.md | "`\"acme\"` applies to the base agent and to" ; "every variant that has no key of its own, and an exact tag wins over its namespace."
Replaces only the main model name | D/integration/04-tap-system.md | "This replaces only the main model name for `octomind run my-agents`; other parameters inherit `[model]` unless"
Precedence: runtime, role, mapping, [model] | D/integration/04-tap-system.md | "Explicit runtime fields win, then the manifest role profile, then the tap name mapping, then"
-m flag example | D/use-cases/16-build-and-share-an-agent.md | "Add `-m octohub:auto` to the run command"
Sibling toml validated | test | `OCTOMIND_DATA_DIR=/tmp/ocm-taps-test/data octomind config --validate` with `config/taps.toml` → "Configuration is valid."
