# Knowledgebase

Discoveries, vendor quirks, tool internals, API taxonomies — facts about how
things work that don't fit the prescriptive shape of a coding standard.

Companion to [jewzaam/standards](https://github.com/jewzaam/standards).

## What lives here vs in standards

| | Knowledgebase | Standards |
|---|---|---|
| Shape | **Descriptive** — "this is how X works" | **Prescriptive** — "do it this way" |
| Examples | Vendor APIs, K8s gotchas, tool internals, error envelopes, taxonomies | Style, naming, project structure, required Makefile targets, testing patterns |
| Reader question | "What do I need to know about X?" | "How do I do Y in this project?" |
| Stays stable when | Underlying vendor / tool changes | Team conventions evolve |

Rule of thumb: if removing the document would make a vendor / API / tool harder
to use, it belongs here. If removing it would make project structure inconsistent,
it belongs in standards.

## Related repos

- **[jewzaam/standards](https://github.com/jewzaam/standards)** — prescriptive
  coding/build/test standards. Cross-linked from individual KB pages where the
  two overlap (e.g., `fabcheck.md` here is the tool internals; the opt-in steps
  and Make target live in standards).
- **[jewzaam/gws-cli-notes](https://github.com/jewzaam/gws-cli-notes)** —
  topically part of this knowledgebase (`gws` CLI usage facts, quirks, examples)
  but kept as its own repo because it is large, gws-specific, and shared with
  collaborators outside the standards/knowledgebase split.

## Usage

Reference in your project:

```markdown
This project's discoveries live in the [Knowledgebase](https://github.com/jewzaam/knowledgebase).
```

## [Astrophotography](astrophotography/)

| Doc | Description |
|---|---|
| [PixInsight headless automation](astrophotography/pixinsight-headless-automation.md) | Running PixInsight 1.9.6 scripts without the GUI: command-line flags, settings slots, PJSR gotchas, loading the Canon Banding Reduction engine, RC-Astro BlurX/NoiseX/StarX timings and parameters, PixelMath symbols, MMT layers, stars-layer behaviour, UI Automation and DPI traps |

## [Build and CI/CD](build/)

| Doc | Description |
|---|---|
| [fabcheck](build/fabcheck.md) | Fabcheck tool internals: language coverage, dist-name resolution modes, gaps |
| [GitLab Container Registry](build/gitlab-container-registry.md) | Resolving an image tag to a manifest digest via the GitLab Container Registry API; repository-id path requirement; multi-arch tag size/revision fields |
| [GHCR Publishing](build/ghcr-publish.md) | Why fine-grained PATs fail, classic PAT scoping, OCI label linkage mechanics, first-publish-private behavior |
| [PyInstaller Windows Installer](build/pyinstaller-windows-installer.md) | PyInstaller/Inno Setup behaviors: astropy hook vs pytest, `copy_metadata`, hiddenimports, GUI+console exes, Inno Setup missing from GitHub Windows runners, conflicting `git+` pins |
| [Local Workflow Testing](build/local-workflow-testing.md) | How act works, runner image internals, security risks, runner-image differences from GitHub-hosted |

## [Claude Code](claude-code/)

| Doc | Description |
|---|---|
| [Agent SDK Usage Data](claude-code/agent-sdk-usage-data.md) | Extracting cost, token, context, and rate-limit data from the Agent SDK |
| [Headless Session IDs](claude-code/headless-session-ids.md) | `claude -p --session-id` chooses the id, `--resume` continues it; busy-session behavior, resume from another cwd, kill then resume, `-c` picks newest session in cwd |
| [Headless Mid-Turn Messages and Interrupt](claude-code/headless-injection-and-interrupt.md) | stream-json message folding, interrupt control request, spawn latency and cost |
| [Headless Write Enforcement](claude-code/headless-write-enforcement.md) | `--settings` PreToolUse hooks in bypass mode, Bash hole, allowlist vs denylist |
| [Hook State Transitions](claude-code/hook-state-transitions.md) | Hook event types, state machines, and configuration |
| [Model Restrictions](claude-code/model-restrictions.md) | `availableModels` allowlist scope and prefix matching, managed-only `deniedModels`, `enforceAvailableModels` scope conflict, the Default picker row and why no key hides it, precedence chain, gateway discovery `claude`/`anthropic` substring filter, `modelOverrides` key rules |
| [OAuth Tokens](claude-code/oauth-tokens.md) | Anthropic OAuth token taxonomy, endpoint compatibility, error-envelope quirks, `~/.claude.json` auth-file requirement, K8s Secret tmpfs reset |
| [Plugins](claude-code/plugins.md) | Plugin caching behavior, env vars, marketplace mechanics |
| [Settings Rewrites](claude-code/settings-json-rewrites.md) | What survives a `settings.json` rewrite: top-level unknown keys yes, nested hook/rule keys no, command strings and their shell comments yes |
| [OTEL Native Telemetry](claude-code/otel-native-telemetry.md) | Native OTEL event types, labels, query_source taxonomy, session state derivation signals |
| [Skills](claude-code/skills.md) | Permission enforcement detail, shell injection mechanics, `disable-model-invocation` under headless `-p` |
| [Workflow Structured Output](claude-code/workflow-structured-output.md) | Workflow `args` global failure, `agent(schema:)` mechanism, Ajv validation, schema constraints |
| [Headless stream-json Sessions](claude-code/headless-stream-json-sessions.md) | Persistent `claude -p` session, context size from last API call, AskUserQuestion control requests, `--session-id`/`--resume` errors, `--strict-mcp-config`, usage-limit windows, exit 0 on failed work, background Bash waits |
| [WebSearch and Sub-Agent Tools](claude-code/websearch-and-subagent-tools.md) | WebSearch server-side execution vs WebFetch client-side egress, per-session search budget, non-verbatim results, sub-agent permission-prompt visibility, Bash output visibility |

## [Codex CLI](codex-code/)

| Doc | Description |
|---|---|
| [OTEL Native Telemetry](codex-code/otel-native-telemetry.md) | Codex hook/config file locations, project trust scoping, hook payload fields, `codex_turn_token_usage_sum` histogram token_type values, native OTEL export behavior, managed app-server environment sharing across clients |
| [Model Context Window](codex-code/model-context-window.md) | Catalog `context_window` vs `max_context_window` per model; `model_context_window` is the only key that moves it (i64, no feature flag, no `model_max_output_tokens`); no client-side clamp; `model_auto_compact_token_limit`/`_scope` derived from the effective window (`total` vs `body_after_prefix`); `model_catalog_json` override; no offline read-back of either effective value |
| [Skills and Plugins](codex-code/skills-and-plugins.md) | `.agents/skills` discovery scopes, initial-list truncation budget, Agent Skills frontmatter vs Claude Code's dialect, absent `!`-injection, `request_user_input` and its `default_mode_request_user_input` flag (plus fallbacks if removed) vs the unshipped `ask_user_question`, plugin-namespaced `$plugin:skill` invocation, `.codex-plugin/plugin.json` and marketplace sources, `codex exec` structured-output behavior |
| [Structured Outputs](codex-code/structured-outputs.md) | `--output-schema` JSON Schema subset accepted by the OpenAI Responses API; rejection is server-side and happens before the agent runs; supported/unsupported keywords, structural rules, size limits; adapting a schema without losing validation; contrast with Claude Code's inverse support matrix |

## [Common](common/)

| Doc | Description |
|---|---|
| [Atlassian API Authentication](common/atlassian-api-auth.md) | Token types, scoping, URL routing, auth methods, network policy granularity |
| [Commit Conventions](common/commit-conventions.md) | Commit type taxonomy evolution from AngularJS through Angular to Conventional Commits; why `chore` and `style` persist |
| [CRLF Line Endings Under WSL](common/crlf-wsl.md) | CRLF silently breaks bash scripts; detection via `file`, one-off `dos2unix`, durable `.gitattributes` prevention |
| [gdbus GVariant Escaping](common/gdbus-gvariant-escaping.md) | gdbus GVariant double-escaping of quotes in D-Bus extension output, JSON parsing fix |
| [flock inherited descriptor](common/flock-inherited-descriptor.md) | `flock FILE CMD` lets CMD inherit the lock; `-o` closes the descriptor so killing flock releases it |
| [Git Worktrees](common/git-worktrees.md) | One branch per worktree (exact error), isolation, dirty-worktree removal needs `--force` |
| [Git Remote Discovery](common/git-remote-discovery.md) | Why `origin`/`upstream` are conventions not contracts |
| [Mermaid Rendering](common/mermaid-rendering.md) | Node placement via connections, style color inheritance, subgraph nesting contrast, legend rendering, label quoting |
| [GitHub Projects v2 and gh](common/github-projects-v2-and-gh.md) | Polling cost, single-select option replacement, view API limits, `since` filters, rate limits, `gh` quoting on PowerShell 5.1, `--attach`, submitted reviews clearing review requests |
| [PowerShell 5.1 Traps](common/powershell-5-1-traps.md) | `ConvertFrom-Json` array unrolling, case-insensitive variables, ANSI source, `Set-Content` BOM |
| [GNU tar mtime Handling](common/tar-mtime.md) | Default format stores whole-second mtimes (extraction truncates nanoseconds), `--newer` tests mtime or ctime while `--newer-mtime` tests mtime only, filtering without traversal effect, consequences for mtime-based delta transfers |
| [Windows 11 and PowerShell 5.1](common/windows-11-and-powershell-5-1.md) | Windows 11 Home gaps, `conhost --headless`, whisper.cpp on Windows, PowerShell 5.1 traps |
| [VS Code / GNOME Window Calls](common/vscode-gnome-window-calls.md) | `wm_class` is `com.microsoft.VSCode` not `code`; shared pid across windows makes terminal-tab attribution unobservable; `List` response shape, null-title guard, title-to-workspace extraction; `gdbus` vs `psutil.children(recursive=True)` call cost |

## [Containers](containers/)

| Doc | Description |
|---|---|
| [OpenShell](containers/openshell.md) | Proxy architecture (HTTP/1.1 CONNECT, no gRPC), host.containers.internal resolution, TLS fingerprint impersonation surviving the CONNECT tunnel, Xvfb extracted via apt failing on xkbcomp path |
| [Codex Nested Sandbox Under OpenShell](containers/openshell-codex-nested-sandbox.md) | Nested Codex read-only Bubblewrap fails under OpenShell process policy; use `danger-full-access` inside the outer sandbox and report launch failures |
| [Podman Rootless Networking](containers/podman-rootless-networking.md) | Pasta TAP vs interface-copy mode, rootless-netns debugging, bridge data path, pasta version regressions |
| [Terminal Multiplexers in Sandboxes](containers/terminal-multiplexers-in-sandboxes.md) | screen/tmux/dtach inside Landlock-enforced sandboxes: `/dev/pts` PTY fix, terminal emulation vs Claude Code TUI, dtach raw passthrough as working solution |

## [Discord](discord/)

| Doc | Description |
|---|---|
| [Bot REST API](discord/bot-rest-api.md) | Send/reaction endpoints, headers, limits, permission bits, intents, polls, voice messages |
| [Threads](discord/threads.md) | Docs-sourced: auto-unarchive, permissions, archive durations, limits, deletion |
| [Thread titles](discord/thread-titles.md) | Card thread titles only change on board status; attention is a bell reaction, not a title emoji |

## [.NET](dotnet/)

| Doc | Description |
|---|---|
| [Windows UI Testing](dotnet/windows-ui-testing.md) | FlaUI.UIA3, xUnit v3 parallelization, WinForms AccessibleName |
| [NINA Plugin](dotnet/nina-plugin.md) | NINA 3.x C# plugin: build, MEF, mediators, options, HTTP, logging, publishing |

## [Astro](astro/)

| Doc | Description |
|---|---|
| [Gaia TAP Star Counts](astro/gaia-tap.md) | Querying Gaia DR3 star counts through the ESA TAP service: request shape, box search, which ADQL forms failed |
| [Plate Solving](astro/plate-solving.md) | ASTAP CLI and databases, astrometry.net under Cygwin, tetra3rs thresholds, scale hypotheses for processed jpgs |
| [Object Lookup Services](astro/object-lookup-services.md) | SIMBAD mirror and TAP quirks, CDS Sesame, closed AstroBin API |
| [NINA Target Scheduler](astro/nina-target-scheduler.md) | Target Scheduler plugin: which filter is taken first, exposure template fields, checking external database edits with the plugin's own API and planner |
| [NINA Sequence Files](astro/nina-sequence-files.md) | Generating and checking NINA 3.2 sequence JSON with NINA's own classes, instruction types, file pattern tokens, UI automation limits |
| [PixInsight XISF astrometric solution](astro/pixinsight-xisf-astrometric-solution.md) | WBPP/ImageSolver solution stored as XISF properties, header layout, Float32 pixel data, master-to-jpg rotation matching |

## [Kubernetes](kubernetes/)

| Doc | Description |
|---|---|
| [ApplicationSet Safety](kubernetes/applicationset-safety.md) | Argo CD cascade-delete behavior, Go template missing-key semantics |
| [Argo CD Sync Drift](kubernetes/argocd-sync-drift.md) | Four causes of perpetual OutOfSync: ignoreDifferences group stripping, kubeseal timestamp drift, Synced-vs-unchanged distinction, Grafana datasource UID preservation |
| [ConfigMap Reload](kubernetes/configmap-reload.md) | Why kubelet doesn't restart on CM/Secret content change; Reloader direct-mount gotcha |
| [GitOps Polling vs Webhooks](kubernetes/gitops-polling-vs-webhooks.md) | Argo CD default 3-min poll latency; webhook setup |
| [GUI Desktop Containers](kubernetes/gui-desktop-containers.md) | Rootless VNC/noVNC image compatibility under PSA restricted; reading an entrypoint's `id -u` branch to tell whether a root-`USER` image runs rootless; PixInsight installer-skip and package gaps |
| [Helm Values](kubernetes/helm-values.md) | Helm silent-ignore behavior, grafana subchart failure mode |
| [Image Tag Immutability](kubernetes/image-tag-immutability.md) | Tags are build identifiers; kubelet `IfNotPresent` cache behavior |
| [Job Sync Hooks](kubernetes/job-sync-hooks.md) | Jobs are immutable; Argo CD sync hooks for delete-and-recreate |
| [kubectl run Entrypoints](kubernetes/kubectl-run-entrypoints.md) | Match `kubectl run -- <args>` to image's ENTRYPOINT shape |
| [Longhorn Volume Behavior](kubernetes/longhorn-volume-behavior.md) | Thin provisioning vs scheduling reservation; failure symptoms when nominal budget exhausted; Helm hot-update limitation; space reclamation via Trim Filesystem vs in-pod fstrim; ad-hoc Backup admission webhook EOF on 1.11.x |
| [OpenShell Helm Chart](kubernetes/openshell-helm-chart.md) | chart named `helm-chart` so `nameOverride` decides resource names; `fullnameOverride` renames resources but NOT selector labels (StatefulSet rename hazard); `lookup`-based credential KEK regenerates under `helm template`/Argo; agent-sandbox preflight `fail`; silently-ignored `service.annotations`; manylinux_2_39-only wheels; no CLI/gateway version negotiation |
| [Tailscale Kubernetes Operator](kubernetes/tailscale-operator.md) | ClusterIP Service exposure, port=tailnet-port mapping, port 443 for portless URLs, L4 TCP passthrough (no TLS termination) |
| [PodSecurity Restricted Pod](kubernetes/podsecurity-restricted-pod.md) | Admission-rejection wall-of-text format and why it surfaces only at admission |
| [Resource Limits](kubernetes/resource-limits.md) | CFS bandwidth controller throttling mechanics; why CPU limits hurt |

## [Observability](observability/)

| Doc | Description |
|---|---|
| [Loki Recording Rules](observability/loki-recording-rules.md) | LogQL recording rule gotchas: timestamp comparison, count_over_time grouping, ruler remote_write config format |
| [Readiness Probes](observability/readiness-probes.md) | Why mission-capability vs dependency split matters (ServiceMonitor scrape gaps) |

## [OpenCode](opencode/)

| Doc | Description |
|---|---|
| [OpenCode permissions](opencode/permissions.md) | OpenCode V2 permission model: default allow base policy, catch-all ask, `external_directory` as an independent check, glob semantics with no regex or negation, limited `~`/`$HOME` expansion, relative vs absolute resources, why blanket `edit * allow` is not a safe boundary, Plan agent shell behavior |
| [OpenCode skills](opencode/skills.md) | Skill discovery including Claude-compatible directories, skills as model-loaded rather than slash commands, absent `!` command injection |
| [OpenCode plugins](opencode/plugins.md) | V2 plugin shape and loading paths, tool/permission/shell/session hooks, mutable `permission.evaluate`, external-guard bridge, absent lifecycle and exit-code protocol |
| [OpenCode vs Claude Code](opencode/vs-claude-code.md) | Harness differences: permission prompt transparency, annotating allow/deny, editing a saved rule, default posture, precedence, modes vs agents, hooks vs plugins, instruction files, isolation |

## [Python](python/)

| Doc | Description |
|---|---|
| [Cross-Platform](python/cross-platform.md) | Microsoft Store alias mechanism; SAC blocks pip .exe shims |
| [Tkinter](python/tkinter.md) | Menu keyboard shortcuts: underline parameter is visual only, XWayland focus issues, bind_all() requirement, toplevel `<Key>` handler starving bind_all, deriving shortcuts from underline, dock-type/overrideredirect windows not taking click focus; text tag bindings vs embedded widgets for row controls; synthesizing clicks on text tags |
| [Web Frameworks](python/web-frameworks.md) | FastAPI/uvicorn HTTPS with self-signed certs; browser acceptance, curl -k, dev vs production TLS |
| [ddgs Metasearch](python/ddgs-metasearch.md) | `ddgs` is a nine-backend metasearch layer; `ENGINES` registry; silent fallback on bad backend names; result diversity per call vs across calls; wikipedia/grokipedia as lookups; yahoo is Bing-powered; TLS fingerprint as anti-bot discriminator |

## Guiding Principles

1. **Faithful to source** — record what was observed, not what should have been
2. **Cite provenance** — link to the issue, PR, or repo that surfaced the fact
3. **Date verification** — facts decay; note when a claim was verified
4. **Cross-link** — if a fact has a prescriptive companion in standards, link both ways
