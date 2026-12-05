# Evidence for references/mcp-servers.md

`D` = `doc/` and `S` = `src/` in https://github.com/muvon/octomind (branch `master`); line numbers as of 2026-11-08, Octomind 0.70.0. `T` = `config-templates/`. `V` = verified by running `octomind config --validate` / `--show` with a throwaway `OCTOMIND_DATA_DIR`. Rows about `auto_bind` and tags were checked on 2026-11-28 against the working tree of the release that follows 0.74.0; they cite sections and functions, not line numbers.

claim | source | verbatim quote

## Location and load order
Data dir default on macOS/Linux | D/usage/07-mcp-tools.md:610 | "On macOS/Linux the default is"
OCTOMIND_DATA_DIR relocates data tree | D/usage/07-mcp-tools.md:611 | "`OCTOMIND_DATA_DIR` relocates"
Config dir is data-dir/config | D/use-cases/06-dynamic-mcp-servers.md:196 | "If `OCTOMIND_DATA_DIR` is set, it is `$OCTOMIND_DATA_DIR/config`."
mcp-*.toml loads after others, overrides same name | D/usage/07-mcp-tools.md:151 | "Files named `mcp-*.toml` have special load order behavior — they are loaded **after** all other `*.toml` files,"
Load rank: config.toml 0, regular 1, mcp-* 2 | S/config/loading.rs:203-212 | "files.sort_by(|a, b| load_rank(a).cmp(&load_rank(b)).then_with(|| a.cmp(b)));"
mcp-* prefix test | S/config/loading.rs:184 | ".map(|n| n.starts_with(\"mcp-\") && n.ends_with(\".toml\"))"
Same-name entry replaced whole | D/usage/03-configuration.md:206 | "The last same-named array entry replaces the whole entry, so repeat all required server or role fields."
Registration alone does not enable | D/usage/03-configuration.md:188 | "Registration alone does not enable a server;"
Files read at startup, persisted loads next start | D/usage/07-mcp-tools.md:161 | "On next startup, this file is loaded after all other config files, so it:"

## Server fields
Server types builtin/http/stdio | S/config/mcp.rs:24-26,48-51 | "#[serde(tag = \"type\")]"
Common fields name, type, timeout_seconds, tools required | D/reference/03-config-reference.md:285-288 | "| `timeout_seconds` | u64 | yes |"
Empty tools = all, wildcards | D/reference/03-config-reference.md:288 | "Tool filter. Empty = all tools. Supports wildcards such as `\"github_*\"`."
Timeout range 1-3600 | D/reference/03-config-reference.md:310 | "Timeouts must be 1–3600 seconds."
auto_bind optional exact tags | D/reference/03-config-reference.md (section `[[mcp.servers]]`, field `auto_bind`) | "Exact role names to auto-include this server for."
`auto_bind` matches the tag exactly; a variant needs its own entry | S/config/mcp.rs, `auto_binds_to` | ".map(|roles| roles.iter().any(|r| r == role_name))"
Example binds `developer` | D/usage/03-configuration.md (section MCP Servers) | "auto_bind = [\"developer\"]" ; "`auto_bind` matches exact role names."
auto_bind stays exact-match only | D/reference/03-config-reference.md:894 | "Main-config MCP `auto_bind` remains exact-match only."
stdio fields command, args, env, cwd | S/config/mcp.rs:50-66 | "command: String,"
stdio args required, [] for none | D/reference/03-config-reference.md:305 | "Command arguments; use `[]` when none"
stdio missing args fails validation | V | "Failed to parse TOML configuration: missing field `args`"
cwd optional | D/reference/03-config-reference.md:307 | "Child working directory; omitted inherits Octomind's working directory"
http fields url, headers | D/reference/03-config-reference.md:295-296 | "Headers sent on every request. Values support `{{ENV:KEY}}` placeholders."
{{ENV:KEY}} in command/args/env/headers | S/mcp/client.rs:582-602 | "Collect `{{ENV:KEY}}` placeholders from a server's command, args, env, and"
ENV resolved from parent environment | S/config/mcp.rs:57-59 | "`{{ENV:KEY}}` placeholders resolved at spawn time from the parent"
Unset or empty var counted missing | S/mcp/client.rs:606 | ".filter(|key| std::env::var(key).map(|v| v.is_empty()).unwrap_or(true))"
Stdio not spawned when env missing | S/mcp/client.rs:674-683 | "reference unset env vars. Spawning with the literal placeholder"
Http cannot connect with unset env | D/usage/07-mcp-tools.md:60-61 | "a server whose placeholders reference unset or empty env vars cannot connect and is logged as a startup error."
Authorization header disables OAuth discovery | D/usage/07-mcp-tools.md:61-63 | "When an `Authorization` header is configured it is used as-is and OAuth discovery is disabled for that server"
Without header, OAuth discovery | D/usage/07-mcp-tools.md:62 | "without one, Octomind runs MCP Authorization Discovery (RFC 9728)"
Both example files validate and show in config | V | "notes  Command: notes-mcp"
http tools filter shows | V | "tools: search_*"

## Binding to roles
Role needs system and welcome | V | "Failed to parse TOML configuration: missing field `welcome`"
server_refs names servers from registry | S/config/mcp.rs:327-329 | "// Server references - list of server names from the global registry to use for this role"
Empty server_refs = MCP disabled for role | S/config/mcp.rs:328 | "// Empty list means MCP is disabled for this role"
Unknown server_ref skipped (debug log only) | S/config/mcp.rs:457 | "Server '{server_name}' referenced by role but not found in global registry"
Non-empty allowed_tools drops unmatched server | S/config/mcp.rs:376-380 | "Role filter excludes server '{server_name}': no allowed_tools pattern matches it"
Empty allowed_tools = no restriction (global) | D/reference/03-config-reference.md:263 | "Global tool filter; role merging replaces it with that role’s `allowed_tools`, including an empty list."
auto_bind servers matched by exact role | S/config/mcp.rs:464 | "if server_config.auto_binds_to(role) && !added_names.contains(server_config.name()) {"
auto_bind adds name:* to non-empty allowed_tools | S/config/merge.rs:94,114 | "let wildcard = format!(\"{}:*\", name);"
auto_bind adds server_refs entry | S/config/merge.rs:93 | "1. add auto-bind names to server_refs"
Role snippet validates | V | "Configuration is valid."
Starting a role by name | D/usage/03-configuration.md (section MCP Servers) | "octomind run developer"
Verify with /mcp list, full, health | D/usage/07-mcp-tools.md:597-605 | "/mcp list"
/mcp health reconnects/restarts | D/usage/07-mcp-tools.md:591-593 | "a dead stdio server is restarted"
config --validate flag exists | V | "--validate\n          Validate configuration without making changes"

## Runtime mcp tool
mcp tool in runtime server, role must allow | D/use-cases/06-dynamic-mcp-servers.md:8 | "Your role must include that server and allow `runtime:mcp` or `runtime:*`"
Actions list | S/mcp/runtime/dynamic.rs:630 | "\"enum\": [\"add\", \"remove\", \"enable\", \"disable\", \"list\", \"persist\", \"unpersist\"]"
add params | D/usage/07-mcp-tools.md:391-397 | "`server_type` | string | `\"stdio\"` or `\"http\"`"
add does not connect, enable does | D/usage/07-mcp-tools.md:380-381 | "Register a new server (does not connect yet)"
Dynamic tool takes no headers/env/cwd | D/use-cases/06-dynamic-mcp-servers.md:99 | "The dynamic tool does not accept `headers`, `env`, or `cwd`."
enable applies own filter only | S/mcp/runtime/dynamic.rs:130-135 | "let functions = if let Some(ref filter) = filter_tools {"
add tools not applied by enable alone; persist saves registered config | D/use-cases/06-dynamic-mcp-servers.md:152-155 | "A `tools` value supplied to `add` is stored in the server configuration but is not applied by dynamic `enable` on its own."
persist file path | S/mcp/runtime/dynamic.rs:507 | "Ok(config_dir.join(format!(\"mcp-{}.toml\", name)))"
persist auto_bind = current role if enabled, None if disabled | S/mcp/runtime/dynamic.rs:565-569 | "let auto_bind = if is_enabled {"
persist writes data dir even with OCTOMIND_CONFIG_PATH | D/use-cases/06-dynamic-mcp-servers.md:196-197 | "`persist` always writes there, even when `OCTOMIND_CONFIG_PATH` makes startup load a different directory."
Disabled server file does not auto-load | S/mcp/runtime/dynamic.rs:536 | "/// - disabled → `auto_bind = None` (file persists but won't auto-load)"
disable/remove leave saved config | D/use-cases/06-dynamic-mcp-servers.md:251 | "`disable` and `remove` do not change saved config."
unpersist deletes only file, leaves live server | D/use-cases/06-dynamic-mcp-servers.md:230 | "`unpersist` deletes only `mcp-octocode.toml`; it does not disconnect the live server"
list shows persisted marker | S/mcp/runtime/dynamic.rs:735 | "let persisted = if is_persisted(name) { \" 💾\" } else { \"\" };"
/mcp human command subcommands | D/use-cases/06-dynamic-mcp-servers.md:235-236 | "only `info` (the default), `list`, `full`, `health`, `dump`, and `validate`"

## Built-ins and capabilities
Builtin servers after removal: core, orchestration, runtime | T/default.toml (`[[mcp.servers]]`); [Tap delegation contract](taps.md#tap-delegation-contract) | The 2026-11-28 contract removes the builtin agent server.
Template declares them as builtin | T/default.toml:364-386 | "type = \"builtin\""
orchestration tools | D/reference/03-config-reference.md:275 | "`tap`, `schedule`, `monitor`"
Remaining runtime tools | S/mcp/runtime/mod.rs, `get_all_functions`; [Tap delegation contract](taps.md#tap-delegation-contract) | `get_mcp_tool_function`, `get_skill_function`, `get_capability_function` remain; the contract removes `runtime:agent`.
Filesystem is external | D/usage/07-mcp-tools.md:35-36 | "Filesystem tools come from external servers such as `octofs`; they are not implemented by Octomind."
[capabilities] maps capability to provider | D/reference/03-config-reference.md:173 | "Map of capability name to provider override."
Example codesearch = "octocode" | T/default.toml:134 | "Example: codesearch = \"octocode\" → uses capabilities/codesearch/octocode.toml"
Capability snippet validates | V | "Configuration is valid."
Capability bundles shipped by taps | D/usage/07-mcp-tools.md:489-490 | "Capabilities are TOML-defined groups of MCP servers and tool filters distributed via taps"
capability tool actions | D/usage/07-mcp-tools.md:496 | "`\"list\"`, `\"discover\"`, `\"enable\"`, `\"disable\"`"
OCTOMIND_CAPABILITIES exact names | D/usage/07-mcp-tools.md:536-538 | "Every comma-delimited value must be the exact installed capability directory/name;"
No fuzzy matching | D/usage/07-mcp-tools.md:537-538 | "this path does not perform semantic discovery, alias expansion, or fuzzy matching."
