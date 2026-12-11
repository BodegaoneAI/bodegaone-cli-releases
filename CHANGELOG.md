# Changelog

All notable changes to Bodega One Code are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project aims to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Versioned sections are cut at release (the release pipeline is tag-triggered on `v*`);
until the first tag, everything lives under **Unreleased**.

## [0.2.30] - 2026-12-11
Bundles engine `v1.0.0-beta.55`.
Work on another computer: use this computer's model for a task there.
- **Added:** `bodega --host <computer> run --relay <provider>:<model> ...` uses a model THIS computer provides (a cloud model you have a key for here, or one running here through an OpenAI-compatible address). Its requests come back over the same connection and the key stays here; a cloud model is refused under air-gap on either computer; if the connection drops between requests the task waits up to 30 minutes for this computer.
Work on another computer: host fixes (2026-12-10).
- **Added:** `bodega host settings get <key>` and `bodega host settings set <key> <true|false>`, run on the computer being worked on, with its host running. The keys are `general.air_gap`, `peers.enabled` (sessions may message each other) and `peers.share_session_list`. These are the settings a window attached from another computer is not allowed to change, so this is the way to change them at the computer itself.
- **Fixed:** `bodega host status` says the state is unknown (exit 3; `--json` carries `running: null` and `statusUnknown: true`) when the host does not answer in time, instead of printing "stopped", so a busy host is never read as idle.
- **Fixed:** `bodega host <verb> --help` prints that verb's usage. A host removes the `engine.json` it owns when it exits and on uninstall.
- **Fixed:** `bodega host uninstall` removes the host's state folder and lists only what is really gone. `host.log` keeps a notice when the engine's output passes the line cap and keeps recording lines that look like errors; before, every line after the 300th was dropped.
Leaving a relayed session (the engine refuses a turn on a "Through this PC" session, 2026-12-10).
- **Added:** the engine answers a turn on a session whose last run went through another computer's relay with 409 `session_relayed`. `bodega run --session <id>` with `--model`, `--provider` or `--tier` now sends `leaveRelay: true`, and so does the REPL's next turn after a model change (`/model`, F2, `/tier`, dual-model); it is never sent otherwise, and never with `--host --relay`. On a 409 `session_relayed`, `bodega run` prints "this session's model is provided through another computer; pick a model with /model or --model to run it here, or send from that computer" and exits 2; the REPL keeps the session open and opens the model picker. No error-code page exists in the docs, so none changed.
Verification words (the app's Agent panel redesign, D8, 2026-12-05).
- **Changed:** `bodega sessions` and `bodega inbox` show the verdict in the app's words (`QEL Passed`, `QEL Repaired`, `QEL Not checked`, `QEL Failed`) instead of the raw `pass` / `ungraded` / `fail`; `--json` still carries the engine's `verdict` as sent. `bodega recap` reads "Not checked" for a turn that edited nothing (was "Not verified - nothing was edited").

Approvals: Auto-accept edits and Allow for this session (parity with the app, 2026-12-05).
- **Added:** `bodega --mode auto_edits`, `/mode auto_edits` and Shift+Tab (after act): Auto-accept edits. It works like ask, except that file reads, searches, edits and writes in the project run without asking (their line reads "Auto-accepted"). Shell commands always still ask, and so does everything ask asks for besides files. Interactive only: `bodega run --mode auto_edits` exits 2. It needs an engine that advertises the `auto_edits` capability on `GET /api/protocol`; on any other engine it is refused with "needs a newer engine", because an engine that does not know the value uses its own saved mode instead.
- **Changed:** `[A]` on an approval card is now the engine's **Allow for this session**: it is offered only when the engine offers it on the card and only for reading, searching, editing or writing a file, and the engine remembers it (later calls read "Allowed for this session"; an engine restart asks again). It is never offered for shell commands, web, MCP, git, preview, desktop or simulator tools, or deleting or renaming a file. Before, `[A]` was a CLI-side list that also covered web and MCP tools. If the engine refuses the scope, the call is approved once and the CLI says so. Stopping an allowance from the CLI is not supported yet.
- **Fixed:** after Shift+Tab, approvals follow the mode shown in the status bar. Before, the REPL decided cards by the mode it started in, so switching from act to ask still approved writes without asking.

Sessions: lines changed.
- **Added:** `bodega inbox` and `bodega sessions` show `+x -y` (lines added and removed) on a session the engine could measure (`diffStat`, protocol 2); a session it could not measure shows nothing, never `+0 -0`. `--json` passes the field through as the engine sent it.

Work on another computer: device identity.
- **Changed:** `bodega host` sends the enrolled computer's device id (from its key) to the engine with each connection, so the engine tells two computers apart by key, not by the name they chose. `bodega host status` lists each enrolled computer by name and short key id (`--json`: `enrolled`).
- **Fixed:** enrolling a computer under a name another key already holds is refused, and so is an id another stored key already has; the id is recomputed from the stored key when a connection is verified.

Simulators on another computer (work on another computer over SSH, Phase 4, 2026-11-30).
- **Added:** `bodega --host <computer> sim list|boot|screenshot|fold|kill`: the Android emulators and iOS simulators of a computer you added with `bodega target add`. The app does not have to be running on this computer. `screenshot` writes the PNG here. The first screenshot from a computer shows one sentence ("Simulator screens from <computer> will be shown on this PC. They can include accounts and notifications.") and waits for you to type `yes`; `--accept-remote-view` on your own command line answers it for a script. With no terminal and no flag it refuses (exit 2, `remote_view_not_consented`). `grant` and `add-device` are done at that computer.
- **Added:** `packaging/assemble-bundle.sh --ios-companion <dir>` puts a staged iOS Simulator bridge in a darwin bundle; the engine of that bundle uses it and checks it before every start. The release workflow now stages (from the app repo pin), signs and verifies it for the darwin/arm64 bundle (`packaging/ios-companion.sh`); not yet exercised by a real tag.
- **Fixed:** two `bodega host start` at once no longer run two hosts on one database (an exclusive start lock; the second reports the running host), and stopping a host removes only its own record.
- **Fixed:** `bodega --host` tells you a computer restarted once per restart, not on every command after it.

Work on another computer over SSH, Phase 1 (2026-11-30).
- **Added:** `bodega target add|list|status|doctor|upgrade|uninstall|remove <alias>` and `bodega --host <alias> run --cwd <folder there> "<task>"` (also `sessions`, `inbox`, `attach` and the other engine-only commands): Bodega runs on a Mac or Linux computer you can already `ssh` to, with that computer's files, commands and model. It asks before it accepts the computer's key and before it copies anything. If the connection drops the task keeps going and `run` continues the reply where it stopped. Off by default (`bodega config set ssh_targets.enabled=true`); refused under air-gap mode. Needs an engine that has the `/api/ssh-targets` routes.
- **Added:** `bodega host ...`, the supervisor on the computer being worked on. `target add` runs it for you.
- **Not yet:** the interactive session with `--host`, and downloading the bundle for you (give `--bundle <file>`). Using this computer's model for a task there shipped later as `--relay` (below).

Sessions organize and simulator add-device (parity with the app, 2026-11-29).
- **Added:** `bodega sessions pin|unpin <id>`, `bodega sessions move <id> <project>` (`--clear` removes the label), `bodega sessions projects`, and `bodega sessions --group`, which lists like the app sidebar: Needs you and Working first, then Pinned, then a group per project (your label, else the folder name), then No project. Pin is the app's pin list; a label is the app's project label.
- **Added:** `bodega sim add-device --profile --image --name [--ram] [--accept-license]`: create an emulator. A download shows its size and the licence and needs a typed `yes` or your own `--accept-license`; with no terminal and no flag it refuses (exit 2, `license_not_accepted`). Under air-gap the app refuses the download and its sentence is printed as sent.
- **Changed:** `bodega sim list` shows `gpu=host|software` and a clipped frame when the app reports them.

Engine hardening.
- **Changed:** the engine and the ACP child start with `--disable-sigusr1`, so an agent shell (the engine's child) can no longer open the engine's inspector with SIGUSR1 or `process._debugProcess` and read secrets from memory. It is hardening, not a boundary against OS debug APIs. The flag needs **Node 22.14 or newer, or 23.7 or newer**; the minimum Node is raised from 20.17 to 22.14 (breaking for $BODEGA_NODE / PATH Node users below 22.14) and 23.0-23.6 are refused, with a message instead of a handshake timeout. The bundled Node (22.23.3) is unaffected; this matters only if you set `$BODEGA_NODE` or rely on a Node from PATH.
- **Changed:** `NODE_OPTIONS` from your shell is no longer passed to the engine (it could inject `--inspect` or `--require`). To raise the engine heap, set `BODEGA_NODE_MAX_OLD_SPACE=<MiB>`; it becomes `--max-old-space-size`. Any other `NODE_OPTIONS` use has no replacement.

Threads Phase T (the CLI half; the engine side needs the Threads engine on).
- **Added:** `bodega threads list` shows an `accept:` column (state and exit code, stale, will ask again) and `--json` passes the row's `acceptance` through; `bodega thread start --accept` waits (up to 150 s) for the result the engine records after the live stream ends before printing it and choosing exit 10.
- **Added:** `bodega sim list|boot|screenshot|fold|kill|grant`: the Android emulator in the app's Simulator pane, from a terminal. Thin calls to `/api/simulator/*`; needs the Bodega One app running (exit 2 `engine_not_running` otherwise) and Settings > Simulator on; pass `--project` on boot, screenshot and fold (without it the backend assumes the vault is on, and a device that was not booted isolated is refused with `not_isolated`, exit 2). A backend refusal is printed with its own code (`device_not_granted`, `not_isolated`, `air_gap_isolation_unverified`, `fold_unsupported`), exit 2; no Android SDK is exit 3. `screenshot` writes a PNG to the file you name (`-` for stdout, only when asked). The emulator's gRPC port and token are never printed.
- **Added:** `bodega preview <url> --device <id> [--orientation portrait|landscape | --landscape] [--posture <id>] [--fold-angle <0-180>] [--content-mode browser|edge-to-edge] --screenshot <file> [--json]` and `bodega preview --list-devices [--json]`: a PNG of a localhost page at the device's viewport, pixel ratio and user agent, with the app's fold rules (the same refusal codes and angle mapping, exit 2 with the code printed). Localhost URLs only. Uses a Chromium-family browser already installed, headless, over DevTools; none found exits 3 and nothing is downloaded. The device table is generated from the app (`scripts/gen-device-presets.mjs`) with a drift test.
- **Added:** `bodega thread show <id> [--json]` prints the thread state, Report outcome and the result of its acceptance command (state, exit code, timed out, the commit it ran against, why it did not run, a scrubbed output tail). A failed or timed-out acceptance command exits **10** (new, `bodega thread show` and a followed `bodega thread start --accept`); not run, refused, waiting for approval, declined and stale (a run of an older tree reads "not run") stay 0 with the status printed. A `shell` approval, such as an acceptance command nobody saw on a spawn card, now prints the whole command and its risk in `bodega attach` and in the `--wait-for-approval` notice, and is never approved by the CLI. `--accept` help now says Bodega runs it. Works with engine protocol 1 to 2 (the app accepts [1,2]; this CLI sends 2).
- **Added:** `/threads` in the REPL: a panel of the session's threads in the app's words (Working, Queued, Waiting for you, Idle, Failed, Stopped, Interrupted, Made no changes, Reached its budget, Could not finish, Held for review, Finished); `s` stops the selected thread, `o` opens its detail, `A` stops all after a y/n (POST /api/sessions/:id/threads/stop-all), `r` re-reads. It reads when it opens and after an action, never on a timer.
- **Changed:** `bodega thread start` sends no name unless `--name` is given: the engine derives one from the task. `--agent` and `--model` still go to the engine, which accepts only the built-in that matches the isolation (delegate, or researcher with `--read-only`) and the session's own model; anything else prints the engine's sentence, `(unsupported_field)` and what to use instead, and nothing runs.
- **Changed:** the release route gate now lists the thread, stop-all, Inbox, diff, apply and parallel-run routes the new commands call (`packaging/required-backend-routes.txt`); `/api/subagents/stream` stays, the `--subagents` strip and headless frames still read it.
- **Added:** `bodega inbox [--json] [--watch]`, `bodega thread start|send|stop|pause|resume`, `bodega threads list [<session>]`, `bodega diff <id> [--stat]`, `bodega apply <id> [--squash] [--yes]`, `bodega discard <id>` and `bodega compare "<prompt>" --models a,b,c`.
- **Changed:** `bodega apply <id>` reads `threads.api_apply_enabled` first; with it off (the default, changeable only in the app) it says applying from outside the app is turned off, exits 1 and sends no request. There is no override.
- **Changed:** `bodega config set` on a removed setting (`ui.layout_engine`, `llm.sidechat_model`, `sidechat.*`, `agent.subagent_auto_apply`) prints "ignored: this setting was removed" and exits 0; a `threads.*` write the engine refuses says it can only be changed in the app. The generated key table now has `threads.auto_apply.enabled`, `remote.inbox_push`, `remote.inbox_detail`, `ui.thread_strip`, `composer.ctrl_enter_ack` and `notices.what_moved_shown`.
- **Changed:** `bodega fleet` prints a one-time note that it runs in this repository only and that `bodega compare` runs the same prompt in the app.
- **Changed:** the first message after updating is slower once (the tool array changed, so the engine's prompt cache starts again).

Threads Phase 2 (local lanes and Boost for threads; the engine side needs the Threads engine on).
- **Added:** `bodega threads boost <id>` runs a thread that is waiting for a local slot on Cloud Boost: asks the engine for this thread's air-gap state and cap first, prints `Boosting #N on <model>: up to $X` before the request and `Boosted: up to $X` after, shows the engine's 409 code verbatim, and refuses without asking while air-gap mode (a vaulted project included) blocks Boost.
- **Changed:** `bodega scheduler` prints lanes (llama.cpp busy of lanes), the context pool, Boost, per-lease tok/s and wait, and the runs that are away from a lane, with the engine on, and the `kv_pool_full` / `model_change` waits; engine-off output is unchanged.
- **Added:** a headless `bodega run --session <id>` that waits more than 5 s for a model slot prints one `Queued (position N):` line (reason and wait) on stderr the first time it is queued 5 s or more into the run.

Threads Phase 1 (the engine side is off by default; these are the CLI half).
- **Added:** `bodega run --wait-for-approval`: a call that needs a person waits for one (decide it in the app, the TUI or Remote) instead of being refused. Needs `--session` (the approval is a row in that session), refuses an engine that predates it, prints "Waiting for approval in Bodega One (...)"; Ctrl-C detaches and the run and its approval keep waiting in Bodega One. A hold or an always-approve card is never approved by the CLI in any mode, Act included. A deny-listed tool is still rejected, an Act-mode write is still approved, and nothing is applied that was not before. Without the flag an unattended run refuses at once, exactly as before (no new exit code).
- **Added:** protocol 2: the CLI sends `X-Bodega-Client-Protocol: 2`, checks `GET /api/protocol` once per attach and says "This Bodega is newer than your CLI. Run `bodega update`." when needed. The release gate now lists the quoted `'/protocol'` registration so a CLI cannot ship against an engine without the route.
- **Added:** thread rows: a Brief / lead wake / resume / repair row is a dim notice line, `origin` rides `session export` JSON, "Paused: threads engine off", "Review findings", "Interrupted: <reason>"; an unknown row kind reads as "session".
- **Fixed:** a turn the CLI saved to a session now sends the same id on the stream request (`promptClientMsgId`), so the app's thread-report delivery anchors on the prompt by key rather than a content match. Nothing is sent when the turn was not saved.
- **Changed:** the idle Ask/Plan/Act toggle and `/mode` keep the session's stored mode current.

## [0.2.29] - 2026-11-27
Engine pin unchanged at `v1.0.0-beta.54.1` (release-pipeline hotfix, no CLI behaviour changes).
- **Fixed:** The standalone engine could not start on any platform (a bundled workspace package was stripped); v0.2.10 through v0.2.28 (measured) are affected when no desktop app is running. The release now bundles that package as a real copy, and before packing it checks that every module the engine requires resolves and that `bodega doctor` starts the engine and reaches `/health`.

## [0.2.28] - 2026-11-27
Engine pin unchanged at `v1.0.0-beta.54.1` (release-pipeline hotfix, no CLI behaviour changes).
- **Fixed:** the signed macOS bundle in v0.2.27 refused to start its engine. `codesign` rewrites the bundled `node` and `bodega` after `MANIFEST.json` was written, so the integrity check failed on every start. The manifest is now re-stamped after signing, and the release verifies the bundle against its manifest before packing it on every platform. If you are on v0.2.27 on macOS, update to v0.2.28.

## [0.2.27] - 2026-11-15
Bundles engine `v1.0.0-beta.54.1` (engine hotfix, no CLI changes).
- **Fixed:** in Ask mode the engine asks before starting a sub-agent, and work from a sub-agent that did not run in Act mode is kept for review instead of applied.
- **Fixed:** a loop file committed to a repository can no longer enable unattended runs or point a loop at a different target.
- **Fixed:** a merge that cannot finish is undone and the work is kept; a merge is refused when you have staged changes.
- **Fixed:** when more than one engine runs on the machine, only one does housekeeping, and applies take a cross-process lock.

## [0.2.26] - 2026-11-15
Bundles engine `v1.0.0-beta.54`.
- **Added:** git verb approval (the always-prompt and headless-reject rules apply to pushes the text check recognizes; a deliberately disguised or script-wrapped push in Act mode may not be detected, while Ask prompts for every shell line). Only the typed `git` tool's read verbs run without a prompt in Ask mode, and only when their arguments pass a per-verb allowlist (an unlisted flag, an abbreviation of one, a flag-shaped value or an extra field prompts); a shell command that mentions git always prompts in Ask. Writes prompt in Ask. Push and pull always prompt in every mode and show the destination resolved by one resolver (the push URL with credentials masked, the remote, and what is pushed: `remote.pushDefault`, `branch.*.pushRemote`, `push.default`, every refspec, `--tags`/`--all`/`--mirror` are honored). A commit on the default branch is refused unless `--allow-default-branch-commit` (REPL and `run`). `[A]` allow-for-session is never offered for a git tool.
- **Added:** unverifiable git calls. A push on a compound line or with `-c`, a `GIT_*` assignment, `--repo` or `--receive-pack`/`--exec`; git or gh run through `sh -c`, `env`, `xargs`, a subshell, `if`, a variable or backslash escapes; `-c alias.*`; an unknown or user-defined git command; `gh pr create` and other gh calls that can publish; and a commit on a line that also changes files, the branch or the directory prompt in every mode, say why, and are rejected by a headless run. A line that mentions git or gh and a publishing word in a command (not in a commit message) without being a plain push is unverifiable, as is any environment assignment before push, pull, fetch or commit; redirections such as `2>&1` are understood. A publishing word counts only as its OWN word (split on spaces, quotes, parentheses and shell separators), so `push.ts`, `src/push/x`, `push-fix`, `fix/push-retry`, `--grep=push` and `git config push.default` do not trigger it, and `git stash push` is a local write. If the line contains a backslash (or a caret under cmd.exe) the whole raw line is searched, because an escaped quote can hide a command inside a message. False positives remain, for example `git log --grep push` (a separate word), `git status && make push`, `git commit -m ok && echo push`, and any line with a backslash that also says push; the CLI prompts for these instead of guessing. A headless run REJECTS every unverifiable line, so an unattended `run` that needs one must not use that form. A single-quoted redirect target is also unverifiable under cmd.exe, and a caret on a push line is unverifiable there.
- **Added:** a commit never carries an attribution trailer (Co-Authored-By, Generated-by, Assisted-by and similar, checked in `-m`, `--trailer`, `-F` file content and heredoc messages, not in a search such as `git log --grep`), and the agent never sets or invents a git identity (`-c user.name`, `--config-env`, `--author` and its abbreviations, `GIT_AUTHOR_*`/`GIT_COMMITTER_*` including after `export`, `git config [set] user.*`). A `-F` file that cannot be read yet makes the commit unverifiable.
- **Added:** before the agent runs a git remote call (push, pull, fetch), the repository's own config is checked and the call is refused, naming the key, if it sets `credential.helper`, `remote.*.proxy/vcs/push/uploadpack/receivepack`, `url.*.insteadOf/pushInsteadOf`, `http.*`, `core.sshCommand/gitProxy`, or any `include` (local and worktree scopes); the remote must resolve to exactly one https, ssh or `user@host:path` URL (so `ext::` is refused) and a repo-local `pushurl` that differs from the fetch URL is refused. Your global config is left alone.
- **Added:** a commit the agent runs is refused when what it would record holds credentials: the staged diff, plus tracked changes for `commit -a`, plus untracked files for a pathspec commit, `-i`, `-o` or a line that stages first. A push is refused when anything it would send does: every refspec source, `--tags`/`--follow-tags`/`--all`/`--mirror`, every commit and commit message in the range (including a merge commit's own change) and annotated tag messages. The scan fails closed (a diff over 8 MB or a file over 2 MB blocks as "could not scan"); findings name the label and `file:line`, never the text.
- **Added:** `git lfs push` is a push whose destination cannot be shown; `git lfs pull`/`fetch` are remote calls. `git merge` and `git cherry-pick` scan the commits they bring in before running (a plain merge of clean commits is allowed headless with `--allow-repo-hooks`); `git revert` and `git rebase` are covered by the push scan; `git am` and `git rebase -i`/`--exec` are unverifiable. `git add -f` on a commit line is unverifiable (the scan does not read gitignored files). Trailers are also read from abbreviations (`--trail`), `merge`/`revert`/`cherry-pick`/`tag` messages and the quoted-heredoc message idiom; a message built by another command substitution is unverifiable; "Generated with" counts as an attribution only when it names an AI tool (names that are ordinary words, such as Cursor or Devin, only in the bracketed signature form `Generated with [Cursor]`).
- **Added:** hook consent. The first call in a repository that can run its own hooks (`commit`, `merge`, `rebase`, `pull`, `checkout`, `switch`, `worktree`...; including `post-checkout`, `reference-transaction`, `post-rewrite` and the `applypatch` hooks) asks once per session, naming them.
- **Added:** `bodega run --allow-repo-hooks`. An unattended run REFUSES a call that would run the repository's own hooks (naming them) unless this flag is passed; `--mode act` is not consent.
- **Added:** `bodega --worktree [name]` starts the REPL in its own git worktree under `.bodega/worktrees/<name>` on branch `bodega/<name>` (a name is generated if omitted; an existing one is resumed). On exit the worktree is removed only if nothing would be lost: no changed, untracked or gitignored file, no commit missing from the main checkout, and no commit reachable only from the worktree's own HEAD (a detached or switched HEAD). Removal never uses `--force`; only typing `discard` does, and with no terminal to ask the work is always kept and its path printed. Only `/.bodega/worktrees/` is added to the repo's local exclude file (a broader `/.bodega/` line written by an earlier build is removed on the next run). A `.bodega` that is a symlink or Windows junction is refused.
- **Added:** `bodega run --worktree[=name]` runs a headless task in its own worktree with the same rules, always keeping work it cannot ask about and printing where it is on stderr. The name must be written `--worktree=name` (a following word is the prompt). Not combinable with `--bg`, `--env`, `--from-followup` or `--parallel` in any flag spelling.
- **Fixed:** the CLI's own git calls (checkpoints, fleet, diff rendering, worktrees) no longer inherit `GIT_DIR`, `GIT_WORK_TREE`, `GIT_INDEX_FILE`, `GIT_CONFIG`/`GIT_CONFIG_COUNT`/`KEY`/`VALUE`/`PARAMETERS`, `GIT_EXEC_PATH`, ssh, pager or editor variables, or credential-bearing variables (names containing TOKEN, SECRET, PASSWORD, API_KEY, CREDENTIAL, PRIVATE_KEY, or ending in `_KEY`, such as provider API keys, `GITHUB_TOKEN`, `BODEGA_WEBHOOK_SECRET`), and run with no pager, `core.fsmonitor` off, hooks off for read-only calls, `--no-ext-diff --no-textconv` on diff-like verbs and the `ext::` transport blocked. Your own `GIT_CONFIG_GLOBAL`/`GIT_CONFIG_SYSTEM` and `GIT_CEILING_DIRECTORIES` are kept. The CLI injects no secret into any child process itself.

## [0.2.25] - 2026-11-11
Bundles engine `v1.0.0-beta.53.1`.
- **Added:** `bodega run --ctx <tokens>` sets a context window ceiling for that run only. It can lower the engine's window for the run, never raise it past what the server really has. Values below 2048 are treated as 2048. Leave it off to use the engine's own window. A value that is not a positive whole number is rejected before any request is sent. It needs an engine from beta.53.1 or later; older engines ignore the field.

## [0.2.24] - 2026-11-11
Bundles engine `v1.0.0-beta.53`.
- **Added:** `bodega run` and the REPL now wait for the llama.cpp model before the first turn. When the provider is llama.cpp and nothing is loaded, they ask the engine to load your default model and print `loading <model>... <stage>` on stderr; with `--output stream-json` each stage also arrives as a `diagnostic` frame named `llamacpp_load`, and stdout is untouched. A load that fails or times out ends the run with the reason instead of "llama.cpp is not reachable". If the engine has already started loading (or waits for the load itself), the CLI only waits.
- **Added:** `bodega models load <name> [--wait]`, `models unload`, `models status [--json]` (loaded model, state, context, CPU fallback and any blocked-load notice), `models list --local` (installed GGUFs), `models rescan`, `models add <path.gguf> [--mmproj <path>]`, and `models rm <gguf-id>` (or `rm --gguf <name>`), which is separate from removing an Ollama model.
- **Added:** `bodega doctor` shows a llama-server check when the provider is llama.cpp: ready, still loading, no model loaded, a load that was not repeated because the previous one never finished, a crash, or a silent CPU fallback.
- **Added:** `bodega config set --merge <key>=<json>` folds a JSON object into the stored map for `llamacpp.model_custom_args`, `llamacpp.flags`, `llm.model_overrides` and other object-valued keys. Without `--merge`, setting such a key prints a one-line warning that the whole map is replaced.
- **Added:** `bodega run --temperature <0-2>` sets the sampling temperature for that run only. A per-run context size (`--ctx`) is not available yet: the engine's chat request has no field for it.
- **Added:** `bodega init --local [--runtime llamacpp|ollama]` sets up a local model directly. The llama.cpp path installs the runtime if needed, uses an installed GGUF or downloads the catalog's best fit, selects it, and waits until it has loaded instead of starting a background warm-up and reporting success early.

## [0.2.23] - 2026-11-11
Bundles engine `v1.0.0-beta.52`.
- **Changed:** user-facing help, error and status text no longer uses em dashes (hyphens instead).
- **Changed:** `bodega loops create` takes `--cwd` like the other commands; `--project` still works as a hidden deprecated alias. REPL loop and sub-agent status lines use `[bracketed]` labels.
- **Fixed:** an internal panic on the main path, in the TUI's Update/View, or in a background goroutine (stream readers, approvals, backend handshake, fleet, webhook, sub-agent streams) prints one actionable line with the issue URL and exits 70 instead of a Go stack. The TUI terminal is restored first, the SessionEnd hook and the backend stop run (together bounded to 5 seconds), and every command the TUI model returns, including those inside batches and sequences, is covered. Set `BODEGA_DEBUG=1` or `true` for a real trace. Goroutines that only copy a pipe or wait on a child process are not covered; the welcome tips no longer overflow terminals under 45 columns.
- **Docs:** FEATURES.md lists trusted folders and device presets as app-only.

## [0.2.22] - 2026-11-09
Bundles engine `v1.0.0-beta.51`.

## [0.2.21] - 2026-11-09
Bundles engine `v1.0.0-beta.50`.
- **Added:** `bodega open <session>` (app deep link), `bodega session archive|restore <id>`, `bodega sessions --archived` and `--links`, `bodega pr` and `bodega pr merge` (confirm or `--yes`; uses `github.merge_method`). Mirrors the app's conductor features.
- **Added:** `bodega status` prints the next suggested step for the current git folder (the same answer as the app's "what's next" strip), with the branch and git counts; the pull request and CI status are left out under air-gap. `--json` for the raw answer.
- **Added:** `bodega fleet start "<task>" --branch <name>` runs one fleet member on your own local branch (its commits land there; apply and discard never delete it), and `--from-worktree <path>` forks a new branch from that worktree's last commit. Mirrors the app's Start from picker.
- **Fixed:** sessions over 2,000 messages load again: the CLI now reads them in pages, since the engine refuses a whole-chat read that large.
- **Fixed:** `bodega pr` says the checks are unknown when your GitHub token cannot read check runs (a fine-grained token), instead of listing none.
- **Fixed:** a run or REPL turn bound to a session (`--session`) now saves your message to that session before the reply streams, so continuing it later no longer shows only the assistant's side. If the save fails you get a warning and the turn still runs.

## [0.2.20] - 2026-11-03
- **Bundles engine `v1.0.0-beta.49`** — uses engine v1.0.0-beta.49 (`BACKEND_REF` in `.github/workflows/release.yml`).
- **Changed:** `bodega run --parallel --wait --timeout D` now exits **124** when the timeout is reached (was 3). Exit 3 is reserved for a `bodega run` that finished with nothing verifiable, so a script could not tell the two apart.

## [0.2.19] - 2026-10-28
- **Bundles engine `v1.0.0-beta.48`** — uses engine v1.0.0-beta.48 (`BACKEND_REF` in `.github/workflows/release.yml`).

## [0.2.18] - 2026-10-25
- **Bundles engine `v1.0.0-beta.47.1`** — uses engine v1.0.0-beta.47.1 (`BACKEND_REF` in `.github/workflows/release.yml`).

### Fixed
- **Attaching to a running engine checks who answers before sending its secret.** The first `/health` request now carries no credential; the engine must report a fingerprint matching `engine.json` before the bearer is sent, so another process that took over the recorded port never sees it. An engine that cannot prove its identity is not reused (a fresh one starts instead). Needs the matching engine release, which reports the fingerprint.
- **On Windows, an `engine.json` that holds a secret must be owned by you** (or Administrators), the same trust check Linux and macOS already did with file permissions.

## [0.2.17] - 2026-10-23
- **Bundles engine `v1.0.0-beta.47`** — uses engine v1.0.0-beta.47 (`BACKEND_REF` in `.github/workflows/release.yml`).

The new commands below need Bodega engine v1.0.0-beta.47 or newer, which this release bundles. Pointed at an older engine (for example an older desktop app it attaches to), each one stops with "needs Bodega engine v1.0.0-beta.47 or newer" instead of failing on a missing route.

### Added

- **`bodega env`** - saved local environments: a name for a set of folders, a git worktree per folder, files to copy into it and an optional setup script. `env list`, `env show <name>`, `env add <name> --folder PATH[:worktree][:primary]` (repeat `--folder`; add `--setup FILE`, `--copy PATTERN`, `--port-base N`, `--model`, `--effort`, `--mode`), `env edit <name>` (only the flags you give change; `--no-setup`, `--no-copy` and `--no-port-base` clear a value), `env rm <name>` (asks, or `--yes`), `env start <name>` and `env setup <session>`. Relative folder paths are made absolute for you. Only local environments exist; the engine refuses SSH and Bodega HQ ones with its own sentence.
- **`bodega run --env <name> "<task>"`** - start the environment and run the task in it as a background session. It prints the session number and `bodega attach <number>` to watch it. It takes `--mode`, `--model`, `--provider` and `--output human|json`; options that cannot apply (`--bg`, `--session`, `--cwd`, `--tier`, `--agent` and similar) are refused.
- **A setup script never runs unasked.** When a start has one, the whole script is printed with the folder it runs in and the 10 minute limit, and you are asked: `y` runs it, `N` skips it (the session still starts), `stop` cancels the session and discards its worktrees. `--yes` does not approve a script. With no terminal and no flag the approval is left waiting (a task given with `run --env` does not start until it is answered), and `bodega env setup <session> --run|--skip|--stop` answers it later. `--run-setup` and `--skip-setup` answer for you, and `--run-setup` approves only the script that was just printed: if it changed after it was shown, nothing runs. The engine's refusals (name taken, a folder is missing, no commits yet, too many sessions running, already answered) are printed in its own words.
- **`bodega btw <session> "<question>"`** - a read-only side question about a session while it keeps working. `--on same|small_local|cloud|<preset>/<model>` picks the model, `--timeout` stops waiting. The answer is printed on its own (so a pipe gets only the answer) and the model note goes to stderr; while the question waits for a free slot it says why. The engine's refusals are shown with the next step: no cloud model while air-gap is on, no smaller local or cloud model set, no model named, the spending cap reached.
- **`bodega scheduler`** - what is using a model slot and what is waiting: each running session with its model and how long, each waiting one in order with why (the GPU is busy, not enough VRAM, background slots full, a cloud limit, the spending cap), how long it has waited and whether the wait is overdue, and the GPU line. `--json` prints the engine's answer unchanged.
- **`bodega remote projects` and `bodega remote allow-project <path>`** - see and change the folders chat may open with /project. A relative path is made absolute first; `--remove` takes a folder off the list. A vaulted project is listed as "vaulted: chat cannot use it". The engine's refusals (not a folder, vaulted, too many) are printed exactly as the engine words them and exit 1.
- **`bodega sessions --tree`** now shows asides under the session they were asked about, and a failed environment setup reads as "Environment setup failed" with the first line of its output.

### Changed

- **Sonnet 4.5 retirement.** The model picker marks Sonnet 4.5 "Retires Nov 30, use Sonnet 5.5" until that date and hides it from then on, matching the app. `--model` on `run`, on the interactive session and on a parallel run (and each `--lane`) uses it as typed with a heads-up before Nov 30, and from Nov 30 switches to Sonnet 5.5 and says so, never silently.

### Fixed

- **Commands join the engine `bodega serve` is already running instead of starting their own.** The check for a running engine now sends that engine its secret (only to this computer), so a setup approval started by one command can be answered by the next. A command that starts its own engine no longer overwrites or deletes the running engine's details when it exits, and when it cannot join it says why.

## [0.2.16] - 2026-10-17

### Changed
- **Bundles engine `v1.0.0-beta.46`** — uses engine v1.0.0-beta.46 (`BACKEND_REF` in `.github/workflows/release.yml`).

- `bodega config list` prints keys grouped and indented under the app's Settings groups and pages instead of one flat `key = value` line per key. `config list --flat` prints the old format exactly (sorted, `key = value`, secrets as `***`) for scripts that parse it; `--group` still filters, and `--flat` cannot be combined with `--json`.

### Fixed

- `bodega run --parallel --wait` no longer waits forever on a lane the backend cannot read (it reports such a lane as idle, and every lane as idle if its database read fails): after 3 idle polls in a row the lane is checked in the Runs view, and a lane whose session is gone counts as failed. New `--timeout <duration>` (with `--wait`; default no limit) gives up and exits 3, leaving the lanes running.
- `bodega run --parallel --wait` no longer counts a lane that needs you (a question or an approval, `needs_input` with no outcome) as finished and exits 0 while it waits on a person; it shows "waiting on you" and keeps waiting. A run the backend started with no lanes now exits 1 instead of reporting "every lane has finished".
- `bodega attach <session-id>` exits 2 on a backend error other than "not found", as its help says (it returned 1, the not-found code).
- `bodega attach --after N <session-id>` reads N as the cursor, not as the session id.
- `bodega remote set-token slack --app --json` reports `appTokenSet` as the engine's answer (`null` when the engine did not confirm it) instead of always `true`.
- `bodega run --parallel` takes the lane bounds (2 to 4) from one place, matching the app's Compare sheet (the backend itself allows 5).

- `bodega remote set-token` no longer tells someone whose engine is hosting Remote that the token "connects the next time the desktop app starts": the app's answer on that path carries no `hosted` field, and a missing field is now read as unknown (the command points at `bodega remote status`) instead of as "not hosted".

### Added

- **`bodega plan`, `bodega recap`, `bodega followups`** - a session's plan, what its last turn did, and its suggested follow-ups, from the terminal (Session workspace). `plan [session]` shows the steps with state words (pending, in progress, done, skipped) and says whether the plan is saved with the session or is the agent's live checklist. `recap [session]` shows what changed, what the agent did, whether it was verified (a turn that edited nothing says "Not verified - nothing was edited"), what needs you and what is still open; `--text` prints the plain text the app and chat channels send. `followups <session> <id> here|background|later` acts on one follow-up: `here` queues it behind a running turn, or, on an idle session, asks you to confirm and then sends it to the session in that session's own permission mode (act stays act and says so, plan stays plan, ask or unknown runs as plan because a headless run cannot ask; `--mode` overrides); `background` starts it as its own run in its own worktree; `later` adds it to the plan. A follow-up can be acted on once, and a repeat returns the first result. All three take `--json`. Exit 0 done, 1 refused or not found, 2 usage error or backend unreachable. With no session id, the latest Code Mode session is used and named.
- **`bodega run --from-followup <session>:<id>`** - start a recap follow-up as a background run (the Background button). It takes no prompt and no other run flags; the run uses the parent session's settings and stops at its first approval.
- **`bodega remote`** - Bodega Remote from the terminal: `status`, `enable [platform]` (prints the privacy notice first; `--i-understand` for scripts), `disable`, `set-token <platform>` (the bot token is read from stdin, never accepted as an argument and never printed), `link telegram|discord` (a pairing link, with a QR drawn in the terminal for Telegram), `pairing`, `pair <platform> <code>` (confirmed by a person at a terminal, y/N, with no flag that answers for you), `senders`, `unpair`/`revoke`, `doctor`, `log`. Everything is off by default and is refused while air-gap is on, with the app's own sentence: "Bodega Remote is unavailable while Air-gap is on". `--json` on all.
- **`bodega sessions`** - the app's Runs view in the terminal (Session workspace): `sessions [--needs-input] [--working] [--done] [--all] [--tree] [--json]` lists what needs you (an approval, a question, a winner to pick, a worktree ready to apply, a loop that failed or fell below the bar), what is working and what is done and unread, with where each ran and its QEL verdict. Filters combine; `--tree` shows child sessions under their parent. `sessions seen <id>` marks a session read on every device. Exit 0, 1 session not found, 2 usage error or backend unreachable.
- **`bodega attach <session-id>`** - watch a session live: replies, tool calls, approvals it is waiting on, replayed from `--after N` (default the start) and then followed until the run ends (`GET /api/sessions/:id/live?after=`, cursor mode). Ctrl+C detaches and the session keeps running. `--thinking` also shows reasoning, `--json` prints one frame per line. A session id is a number (`12`, `#12`, or `--session 12`); `bodega attach <task_id>` for a `run --bg` task is unchanged. Exit 0 ended or detached, 1 no such session, 2 usage or backend error, 4 the run ended with an error.
- **`bodega run --parallel "<task>"`** - the app's parallel run: the same task in 2-4 worktree lanes on the backend, with a different model per lane via `--lane N=<model>` (or `<model>@<provider>`), `--lanes N`, `--mode act|plan` and `--wait`, which follows each lane's state until all have finished (exit 1 if one failed or was stopped), reading the run's own lane statuses when the backend reports them and the Runs view otherwise. The backend refuses a run with a network lane while air-gap is on, as a whole, and checks the spend cap. Several quoted tasks are refused rather than joined: different tasks per lane is not available yet.
- **Slack in `bodega remote`** - `remote set-token slack` checks it was given the bot token (`xoxb-`), `remote set-token slack --app` saves the app-level token (`xapp-`) Socket Mode needs, and an engine that does not take the app-level token yet is named as such. `remote status` shows a Slack bot token without its app-level token as `bot`. `remote doctor` warns when a bot is in more than one Discord server or Slack workspace, when Slack's app-level token is missing, and prints any warning the backend sends.
- **`bodega serve --channels telegram,discord`** - run the engine headless with Bodega Remote on. It exits 2 under air-gap before starting anything, needs a saved bot token and an accepted privacy notice (or `--i-understand`), never takes a token as an argument, switches off every other chat app that has a token (saving remote.<app>_enabled=false), and reports each chat app's connection changes on stderr until interrupted.

## [0.2.15] - 2026-10-12

### Changed

- **Bundles engine `v1.0.0-beta.45.1`** — uses engine v1.0.0-beta.45.1 (`BACKEND_REF` in `.github/workflows/release.yml`).
- Chat replies no longer show raw text-form tool calls from models that write them out instead of calling the tool.
- Requests to write a document are no longer mistaken for commands.

## [0.2.14] - 2026-10-12

### Changed

- **Bundles engine `v1.0.0-beta.45`** — uses engine v1.0.0-beta.45 (`BACKEND_REF` in `.github/workflows/release.yml`).
- MCP servers that speak the 2026-07-28 protocol revision now connect and work through the bundled engine.
- Includes the engine's Electron-independent backend fixes, so the CLI's engine behaves the same without the desktop app.
- Desktop control (in-chat consent cards, unattended Act mode, action highlights) is desktop-app only and is not available in the CLI.

## [0.2.13] - 2026-10-12

### Changed

- **Bundles engine `v1.0.0-beta.44`** — uses engine v1.0.0-beta.44 (`BACKEND_REF` in `.github/workflows/release.yml`).

### Security

- Build with Go 1.26.9 and update golang.org/x/net, golang.org/x/text and goldmark, clearing every reachable vulnerability reported by govulncheck.
- Bundle Node 22.23.3 (was 22.23.1) with refreshed SHA-256 pins.

### Fixed

- `bodega doctor` no longer deletes the running engine's `engine.json`. It started its own engine, overwrote that file and removed it on exit, so every later command started yet another engine; it now reuses the running engine like the other commands.
- `bodega` attaches to a running Bodega One desktop app again. The app now enforces an API token by default; it publishes this launch's token in an owner-only `engine.token` file next to `engine.json`, and the CLI reads it and sends it as a Bearer token on its probe and attach calls. If the file is missing or unreadable the CLI falls back to starting its own engine, and an older app without the file is probed as before.
- `bodega acp check` now sends the ACP `protocolVersion` as the integer `1` instead of the string `"1.0"`.

### Added
- `bodega run --output stream-json` now includes two diagnostic lines per step: which harness message (a reminder, a check, a hint) was added before a model call, and what triggered each call. They help explain why a run took the steps it did.
- `bodega version` now prints a Releases link and a Star link on a terminal (not when piped or with `--json`), the
  update check points at the release notes, and `bodega star` prints the GitHub page and asks before opening it.

- `bodega init` now starts with the same question as the desktop app: run on this computer, with a cloud key, or offline only (air-gap). The provider list that follows only shows what fits the answer. Offline only turns on air-gap first and then uses a model already on this machine, or explains how to bring one over. On a machine with no GPU it says so before you choose. The answer is saved for `bodega doctor`, which now shows it as "setup path". Running `bodega init` with `-y` or without a terminal behaves as before.
- `bodega rules`: manage reusable rule sets from the terminal, the same ones the desktop app uses. `list` shows every set and which ones apply to the current project (in order), `show` prints one, `add <file>` imports AGENTS.md or another rules file (files over 32,000 characters are refused before anything is sent), `attach` / `detach` / `order` edit the current project's list, and `remove` deletes a set after asking (`--yes` in scripts). `list` and `show` take `--output json`.
- A diff preview when you approve a line-tag edit (`hashline_edit`, which the agent only has when the engine's `edit.hashline` setting is on). The approval used to show raw JSON; it now shows the usual diff. If the tags no longer match the file, it says the edit will be refused instead.

### Fixed

- The bundled engine moves to the next desktop release, which brings its fixes to the CLI. Among them: reasoning
  requests to several hosted cloud models were being rejected, newer cloud models could fail on the second turn,
  turning reasoning off failed on one model family, and long runs now reuse the prompt cache on every provider.
  These take effect once this release bundles that engine version.

- A headless run's list of changed files now includes files changed by a line-tag edit.

## [0.2.12] - 2026-09-23

### Security

- **A project `.bodega.yml` can only make safety settings stricter.** A cloned repo can no longer
  switch you from ask to act, remove your spend cap, or turn off verification. A looser project
  value is ignored, and `bodega config`, `bodega run` and the REPL tell you so.
- **The hook trust prompt shows the whole command.** Long commands are wrapped instead of cut off,
  and if the terminal is too small to show the prompt, approving is refused.

### Added

- **Keys for CI without a prompt.** `bodega config set --stdin <key>` reads the value from stdin
  and `bodega config set --from-env <VAR> <key>` reads it from an environment variable. The key
  never sits on the command line and is never printed. Passing a key as `key=value` still works
  and now warns that it can end up in shell history.
- **`bodega run --session new|<id>`.** A headless run can now be saved as a session and continued
  by a later run. The session id is shown on the result card and returned as `sessionId` in
  `--output json`.
- **Allow a tool for the session in Ask mode.** Press `A` on a tool or file-write approval to
  approve it and stop asking about that tool until `/new` or `/resume`. Nothing is saved to disk,
  and shell commands always ask.
- **Light terminal theme.** The REPL checks the terminal background and switches to a readable
  light palette, markdown included. Force it with `--theme light|dark` or `BODEGA_THEME`.

### Changed

- **Bundles engine `v1.0.0-beta.43`** (`BACKEND_REF` in `.github/workflows/release.yml`, resolved with
  `git ls-remote` and hard-checked at build). That engine reads `AGENTS.md` (including subfolders) for
  every CLI turn, ships the smarter project map, stops a running command and everything it started on
  Stop, no longer stalls about 10 seconds after a clean TypeScript or JavaScript edit, and fixes a
  search-pattern security hole.
- **`/review` and `/debug` now run the built-in skills the README describes.** The REPL's own
  commands took those names first, so the skills never ran. The diff reviewer is now
  `/review-diff` and the layout diagnostics are `/layout`.

### Fixed

- An engine warning that is not fatal no longer fails `bodega run` or cuts a REPL answer in two.
- A lost connection to the engine now says "connection lost" instead of looking like a finished turn.
- A second `bodega` command no longer dies when the first one exits; engines tied to one command are
  not shared, and `--bench-sandbox-root` always starts its own engine and says so.
- Shutting down gives the engine time to exit cleanly and never hangs; Ctrl-C on Windows now also
  stops the engine's child processes (such as a local model server holding GPU memory).
- `bodega run --bg` restarts the same `bodega` binary you ran, not whichever is first on your PATH.
- Vision-model hints from the engine are now shown, as in the app.
- A steered REPL turn can no longer be ended early by the previous turn finishing.

## [0.2.11] - 2026-09-19

### Changed

- **Bundles engine `v1.0.0-beta.42.2`** (`BACKEND_REF` in `.github/workflows/release.yml`, resolved with
  `git ls-remote` and hard-checked at build). That engine fixes provider error reporting, makes
  OpenCode Zen and Go work properly, and adds the provider account data `/accounts` reads.

### Added

- **`/accounts`** shows what each provider reports about the account behind your saved key: credit
  left on OpenRouter, DeepSeek and Kimi, OpenCode Go's rolling, weekly and monthly quota with reset
  times, and Featherless request slots. Providers that report nothing to a normal API key are listed
  with the reason instead of a blank. `/accounts refresh` asks the providers again rather than using
  the engine's cached answer.

### Fixed

- **A provider refusing a request is no longer reported as a bad API key.** A 403 from a model
  outside your plan, a region block, or a free tier limited to the provider's own app now prints as
  a refusal with the provider's own message, not as an invalid key.

## [0.2.10] - 2026-09-11

### Changed

- **Bundles engine `v1.0.0-beta.42.1`** (`BACKEND_REF` in `.github/workflows/release.yml`, resolved with
  `git ls-remote` and hard-checked at build). The engine is beta.42 with its macOS release pipeline
  repaired; the CLI itself is unchanged from 0.2.9.

## [0.2.9] - 2026-09-11

### Changed

- **Bundles engine `v1.0.0-beta.42`** (`BACKEND_REF` in `.github/workflows/release.yml`, resolved with
  `git ls-remote` and hard-checked at build). Bring Your Own Harness, the `ask_user` inline question,
  Bodega as an MCP server, MCP OAuth, plugin update-with-diff and export, and GPT-5/6 on OpenAI's
  Responses API all ride on this engine.

### Added

- **The agent can ask you a question without stopping.** When the engine's new `ask_user` tool fires
  mid-turn, a question card appears beside the composer while the agent keeps working. Answer it
  there (Enter, or pick an option), or press Esc to keep typing your next prompt and come back with
  Ctrl-Y. If the turn finishes before you answer, your answer is sent as the next message instead of
  being lost. The pre-run interview is unchanged: that one still waits for you.
- **A live diff pane.** `/diff` now opens a panel beside the transcript that shows your
  uncommitted changes — tracked edits against HEAD and untracked files — and keeps it current
  as the agent works: it re-reads git when a tool finishes and at the end of every turn,
  including turns run on an external harness, and after `/undo`. Scroll it with the mouse
  wheel or Shift+PgUp/PgDn, click a file in its list to jump there, `/diff` again (or
  `/diff close`) to put it away. The panel is what `git diff` says, never what a tool claimed
  it wrote, so a refused write shows nothing and an edit made by hand shows up too. Terminals
  under 110 columns keep the one-shot `/diff` (the diff printed once in the scrollback).

### Fixed

- **`bodega plugin install` now speaks the backend's real wire shape.** The client decoded a
  `pluginName` the backend never sends, read `strippedGrants` as a list when it is an object, sent skill
  names where the backend expects the staged skill objects, and treated the commit route's `201` as an
  error — so the command could never have completed against a real backend, while its tests (fake client
  shaped like the client) stayed green. The transport is now pinned against JSON recorded from the
  backend, and the mock backend answers `201` like the real route.

### Added

- **`bodega mcp login <name-or-id>` / `bodega mcp logout`** — OAuth 2.1 sign-in for a remote (HTTP) MCP
  server whose auth mode is `oauth` (`bodega mcp edit <name> --auth oauth`): prints and opens the sign-in
  link, then waits for the backend's loopback callback to connect the server. The list shows
  `sign in required` for such a server until then.
- **Plugin updates print a changes table.** Installing a plugin whose name is already installed shows
  each skill and MCP server as new / changed / removed / unchanged; `--skip skill:<name>,mcp:<name>`
  keeps members as they are. A plugin that changed between preview and commit is refused plainly.
- **`bodega plugin export <out-dir> --name <n> --skill … --mcp …`** — write your own skills and MCP
  declarations as an Agent Plugins folder. Credentials and tokens are never written.

### Removed

- **The npm publish release job.** It had never run once (no `NPM_TOKEN` was ever set, and the
  app never used the npm channel), so every release carried a job whose only outcome was a
  "skipped" note. The `packaging/npm` wrapper stays in the tree but is not published; the
  install paths are the GitHub release assets, the one-line installers, Scoop and Homebrew.

### Added

- **Shell completion.** `bodega completion bash|zsh|fish|pwsh` prints a completion script for
  your shell that completes every top-level command plus `run`'s flags. It's generated straight
  from the same command list and flag definitions the CLI itself uses, so it can't fall out of
  sync as commands or flags are added.
- **Sub-agent visibility.** When a run uses `--subagents`, the REPL now shows a live strip under
  the conversation listing each sub-agent's agent, provider/model, status, and tool-call count as
  it works — press Ctrl-G to cycle through them and see the selected one's recent activity, its
  report, and why it stopped early if it did. Headless runs (`--output stream-json`, `--bg`) get
  the same information as `subagent_status` NDJSON frames, and a capped/partial child's stop
  reason now shows up in the run's final summary too.
- **Reuse an already-running engine instead of spawning a second one.** Every `bodega` command
  used to spawn its own backend against the same local data directory the desktop app uses, with
  nothing stopping two processes from writing to the same database at once. The backend now
  leaves a small marker behind while it's running; the next `bodega` command that starts up checks
  for it and, when it finds a live, reusable one, talks to that instead of starting another.
  `bodega doctor` reports whether it found one and whether this run will reuse it.

### Fixed

- **Windows: closing the backend now closes its whole process tree.** Previously, stopping the
  bundled backend on Windows only killed the top-level process — a spawned `llama-server` or MCP
  server could keep running in the background after `bodega` exited. It now uses the same
  `taskkill /T /F` tree-kill the CLI's editor integration (ACP) already relied on.
- **Engine reuse now works with the desktop app open.** The app's backend has no per-launch
  bearer secret at all (it trusts the local loopback connection itself), so its marker file never
  carried one — and a `bodega` run always treated a marker with no secret as "can't safely reuse
  this," spawning a second backend against the same database anyway, exactly the problem the
  reuse feature exists to prevent. A `bodega` run now checks whether the engine actually requires
  a secret before giving up: if an unauthenticated request to it still succeeds, the run reuses it
  with no credential needed. `bodega doctor` reports this case as reusable ("loopback, no secret")
  separately from an engine that truly requires a secret it doesn't have.

## [0.2.8] - 2026-09-03

### Changed

- **Bundles engine `v1.0.0-beta.41`** (`BACKEND_REF` + `BACKEND_EXPECTED_COMMIT` in `release.yml`,
  resolved with `git ls-remote` and hard-checked at build). Sub-agents: the engine can hand a focused
  task to another agent on its own provider and model and get its report back — a `delegate` that
  edits in a throwaway copy with the diff verified before it lands, a read-only `researcher`, and any
  custom agent marked spawnable. Off by default, with its own spend cap, one local sub-agent at a
  time, never recursive, refused under air-gap.

### Added

- `bodega run --subagents` lets THAT run hand focused tasks to sub-agents, which run on their own
  provider and model and report back. Off by default in an unattended run: nobody is watching one, and a
  run that can spawn its own agents compounds wall-clock and spend. A sub-agent still cannot spawn a
  sub-agent — that limit lives on the child's own run and no flag relaxes it. Pair it with `--max-cost`,
  which covers the whole run including its sub-agents.
  The flag is per run: the two settings it flips are snapshotted before the run and put back when it
  ends, however it ends, so the desktop app and later headless runs are not left with sub-agents on.
- `bodega agents` lists this backend's custom agents — each one's provider ("(active)" when it
  follows yours), model, the isolation it runs under when spawned, and whether the main agent may
  hand it work. `--json` for scripts, `--all` to include disabled ones. `bodega run --agent <name>`
  has worked for a while; until now there was no way to see which names were valid without opening
  the app, and a typo failed closed with no list to check against.

## [0.2.7] - 2026-09-02

### Changed

- **Bundles engine `v1.0.0-beta.40`** (`BACKEND_REF` + `BACKEND_EXPECTED_COMMIT` in `release.yml`,
  resolved with `git ls-remote` and hard-checked at build). Runs are governed by progress now: the
  step and time limits are ceilings a run grows toward while it keeps landing files and fixing
  tests, and a stalled run stops early and says why. Also in the engine: Fable 5.1, a hardening
  audit (the local API server's agentic endpoint refuses without a key; `str_replace` cannot edit
  git hooks), old thinking no longer replayed into every local prompt, a calibrated context
  estimate, gateway providers billed at their own prices. Every forced stop names its reason, and
  `bodega run` renders it.

### Added
- `bodega run --max-time <dur>` and `--max-steps <N>`: absolute ceilings for a run. The engine
  (beta.40) now extends a run's budget while it keeps making progress and stops it early when it
  stalls; headless runs never ask, so these are the operator's hard limits. `--max-cost` now also
  sets the engine's per-run spend cap, so the CLI and the engine hold one number.

### Changed
- The end-of-run card names the real stop reason: a stagnation stop says the run stopped making
  progress, a spend-cap stop names `--max-cost`, and the time and step ceilings are named as such.
  "Stopped at a limit" is gone except for reasons this CLI does not know yet.

## [0.2.6] - 2026-09-01

### Changed

- **Bundles engine `v1.0.0-beta.39.1`** (`BACKEND_REF` + `BACKEND_EXPECTED_COMMIT` in
  `release.yml`, resolved with `git ls-remote` and hard-checked at build). A pure-fix engine
  release — everything in it that lives in the engine applies here too:

  - **An agent given full autonomy actually writes its files.** A contract gate answered any
    file write whose name your prompt had not happened to mention with a silent "skipped", so a
    run could report an hour of tool calls and leave nothing on disk. It now keys on the
    autonomy you granted rather than on how the session was launched. This affected cloud
    models as much as local ones.
  - **"Thinking: Off" turns thinking off.** On llama.cpp and Qwen models the reasoning-effort
    setting was read before the off switch, so requests went out with thinking enabled anyway.
  - **A model that is working is no longer cut short for "talking too much."** The cap meant to
    stop a model narrating instead of acting was also counting a model that *was* acting, ending
    runs mid-repair about a third of the way through their budget.
  - **A model that quietly loaded on the CPU says so** — instead of reporting itself ready while
    running many times slower, with nothing explaining why.
  - **Runs that hit a limit end honestly.** A starved context, a turn truncated mid-thought, and
    a tool call cut off mid-write are each detected, recovered where possible, and named when
    not.

### Fixed

- **Cloud spend for Sonnet 5 is billed at the correct rate.** A scheduled price increase that
  the model's vendor publicly cancelled had already taken effect in the engine's pricing table,
  so Sonnet 5 usage recorded from 2026-09-01 was overstated by 50%. Corrected to the standard
  $2/$10 per million tokens. Affects `bodega usage` totals and any spend cap keyed on them.

## [0.2.5] - 2026-08-31

### Changed

- **Bundles engine `v1.0.0-beta.39`** (`BACKEND_REF` + `BACKEND_EXPECTED_COMMIT` in `release.yml`).
  Everything in the app release that lives in the engine applies here too, notably: your
  messages keep their `<` and `>` characters (a server-side filter was silently deleting every
  angle bracket from everything you sent — pasted code lost its generics, and attaching a
  document tripped a false "message too long" error); the agentic loop defers history
  summarization when your local model is busy instead of cutting old messages; the routed
  model tiers now do what the Routing page says; quieter logs.


### Added

- **An answer that was cut short says so.** When the bundled engine stops a run at a limit -
  it stopped narrating and answered early, ran out of steps, or ran out of time - the CLI now
  prints `stopped at a limit (<reason>) - answer may be incomplete`, in the REPL and on both
  `bodega run` outputs (the card and `--output json` as `forcedStop`). Matches the app's marker
  exactly, so both transcripts agree about whether an answer was cut short.

## [0.2.4] - 2026-08-27

### Changed

- **Bundles engine `v1.0.0-beta.38`.** Everything in the app release that lives in the engine
  applies to the CLI too, notably: MCP tools with whole-number parameters (page sizes, limits)
  work now instead of being rejected for every value; a model whose last load never finished is
  not auto-loaded on the next start; managed model downloads verify the publisher's checksum;
  air-gap also blocks chat requests on every provider path, including the two that previously
  slipped through at request time; a stuck local model stops
  in seconds instead of burning the whole iteration budget; provider errors say what is actually
  wrong; eight new provider presets (36 total).
- The model catalog gains the opt-in uncensored section (`conduct` tag with provenance). The
  `--uncensored` list filter is planned for a future CLI release; the catalog data already
  arrives via the bundled catalog refresh.

## [0.2.3] - 2026-08-23

### Added

- Bundles engine `v1.0.0-beta.37` (`BACKEND_REF` + `BACKEND_EXPECTED_COMMIT` in `release.yml`) — the
  backend this CLI bundles now carries the agent-browser wave (snapshot/refs, `wait_for`, six new preview
  actions, persisted site approvals, never-automate list) and the V2 hardening pass.
- `bodega config set browser.widened_enabled=true` / `browser.persistent_sessions=true`
  now accepts the explicit `--i-understand-this-allows-agent-web-browsing` flag
  as an alternative to opening the desktop app's Settings → Safety panel — the
  same "the agent may act as you, until revoked" consequence is printed as a
  warning either way, so a CLI-only operator has a documented path forward
  instead of being told to go install the app.
- Headless runs (`bodega run`) now name WHY a browser-approval frame
  (`preview_interaction:*` / `preview_script`) was auto-rejected —
  `headless_no_approver` — in the run log's `approval_resolved` event and on
  the outgoing approval POST, instead of a silent, unlabeled auto-reject. The
  CLI has never been able to render this client's browser consent card, in
  any mode; the rejection itself is unchanged, only its reason is now stated.

### Fixed

- `bodega harness revert` no longer names "memory and knowledge" as the reason
  a revert is refused — those domains have had revert wiring since the
  pinned engine's beta.36, so the docs and the refusal message were stale.
  The refusal path itself is unchanged: an unsupported domain still refuses
  plainly rather than faking success, and now reads the backend's structured
  refusal code instead of matching a substring in its error text.
- `bodega --effort minimal` (and `/effort minimal` in the REPL) is accepted —
  the backend has supported it since it added GPT-5's minimal reasoning tier;
  the CLI was rejecting it client-side before the request ever reached the
  backend.
- `bodega --help` now shows `bodega serve --webhook` and `bodega skills
  revoke` — both commands worked before this fix, they just didn't appear in
  the top-level help.
- Documented that the app's "Uncensored" prompt template has no CLI
  equivalent today (it's an app setting); a CLI user gets the same effect via
  `bodega refine "persona: ..."` or the app's own template picker.

## [0.2.2] - 2026-08-20

> `v0.2.2`'s own first publish attempt (2026-08-20) also made an EMPTY
> release on the mirror — same silent-publish shape as `v0.2.0` below, a
> different cause: beta.36's backend re-exports the `provider-wire-core`
> package, and a cold clone has no `dist/` for it until `build:core` runs
> first, so all five platform builds failed `TS2305` after `create-release`
> had already cut the (asset-less) release. Fixed same-day by building
> `provider-wire-core` before the backend payload's `tsc` — the same
> prerequisite step the app repo's own pipeline already carries. The tag
> below is the fixed, actually-published build.

### Added

- **`bodega skills revoke <name>`** — withdraws SEC-2 approval for a project
  skill (`.bodega/skills/`). There was previously no way to undo `bodega
  skills approve` short of hand-editing the trust file on disk. `bodega
  skills trust` now also tells you which command undoes an approved entry.

### Changed

- **`bodega skills approve` now confirms before it acts**, the same way
  `bodega loops delete` and `bodega reset` do: on a real terminal it asks
  y/N, in a script or CI it refuses unless you pass `--yes`/`-y`. This is
  also what fixes a real gap — the backend's approval gate now requires the
  caller to report that a human actually confirmed the action whenever the
  app is in Ask or Plan permission mode, and the CLI had no way to send that
  report at all, so `bodega skills approve` would fail with a 403 in those
  modes no matter what you did. If you still hit that 403 (for example the
  permission mode changed between the prompt and the request), the CLI now
  says plainly what to do about it instead of printing a bare "unexpected
  status 403".



> `v0.2.0` was tagged but never published — its release run failed in the
> backend-bundling step before any asset was uploaded (the pinned engine's
> lockfile lost its libc metadata to an npm-11 regeneration, so the bundler
> installed two Linux anydoc slices and its own guard refused the bundle; the
> mac/windows jobs hit a missing root-dependency install in the same step).
> Nothing shipped as 0.2.0; this release supersedes it with the bundler fixed.
> Everything below describes what changed since 0.1.7.

Bundles engine `v1.0.0-beta.36` (`BACKEND_REF` in
`.github/workflows/release.yml`), which carries the backend half of every
command added below.

### Added

- **`--agent <name-or-id>`** on `bodega run` selects a custom agent for the
  turn — the CLI half of the app's custom agents feature. Accepts either the
  agent's name (matched case-insensitively) or its numeric id; a numeric value
  is used directly as the id with no lookup, matching how the app's own picker
  sends one. Resolved against `GET /agent-definitions` before the stream
  opens, so a typo'd name or a disabled agent fails the run immediately
  instead of silently falling back to the default agent.
- **`/memory`** — read back what the agent has remembered across sessions,
  scoped to the current project when it knows one and global otherwise. The app
  has had persistent memory for a while; the CLI had no way to see it, so you
  could not tell whether something had been remembered until it either came up or
  didn't.
- **The status bar shows the active session's title**, next to the model. Useful
  the moment you have more than one session and `/resume` stops being obvious.
- `bodega skills list` / `bodega skills show <name>` and a `/skills` REPL
  command — see what skills are available (including the twelve built-in
  ones) and their descriptions. This is discovery only: skills already ran
  from the CLI before this (the REPL forwards an unrecognised slash command
  to the backend, which trigger-matches it), but there was no way to see
  what existed without reading source. Enabled/disabled state still lives
  backend-side; the REPL doesn't register skills as its own slash commands.
- `bodega plugin install <path>` — install a plugin (a folder or `.zip` bundling
  skills and/or MCP servers) from the command line. Prints what the plugin
  contains before anything is written, asks for approval on any skill that
  wants elevated permissions (`--approve-grants skill:grant,...` outside a
  terminal), and warns rather than fails when one of the plugin's MCP servers
  needs network access you've blocked with air-gap mode. `--dry-run` previews
  without installing anything.
- `bodega harness log` / `bodega harness revert <id>` — see a history of
  those edits and undo one by id. A revert either fully happens or is
  refused with a clear reason (a newer edit stands in the way, or a file was
  changed outside the app since); it never reports success on something it
  didn't actually undo. Reverting memory or knowledge-base edits isn't
  supported yet and this command says so plainly instead of pretending it
  worked.
- `bodega refine "<instruction>"` — propose (and, with `--apply`, write) a
  continual-harness edit from a plain-language instruction. This is a
  deterministic heuristic today, not an AI-authored diff: an instruction
  starting with `persona:` (e.g. `persona: always be terse`) proposes a
  change to your persona overlay, and anything else proposes a shared memory
  note recording the instruction text. Without `--apply` it only prints what
  it would do; nothing is written until you add `--apply`, and applied edits
  show up in `bodega harness log` and can be undone with
  `bodega harness revert`. Project-rule and skill edits aren't supported
  yet.

### Changed

- Startup now verifies the bundled skills and the documentation corpus, not
  just the Node runtime and the server entry point. Every file in a bundle is
  listed in its integrity manifest, but startup only re-checked two of them, so
  a modified skill file or documentation corpus loaded without complaint. Both
  are read by the agent — skills as instructions, the corpus as answers to your
  questions about Bodega — so they are now checked every time. Costs under a
  millisecond. `bodega doctor` still verifies the whole bundle.

- If you're timing `bodega run` on a verification-heavy task (lots of file
  reads to check its own work) and see it taking longer or doing more
  iterations than before, that's expected with this release — a fix
  landed that stops the harness from cutting off verification early. Slower
  wall-clock time here is the harness reading more thoroughly, not a
  performance regression.

### Fixed

- **Four of the six lifecycle hook events never actually ran.** `PreToolUse`,
  `PostToolUse`, `SessionStart` and `SessionEnd` were documented, validated and
  put through the trust prompt — then never fired. Only `UserPromptSubmit` and
  `Stop` did. A hook you wrote, approved, and saw accepted would sit there doing
  nothing, with no way to tell. All six fire now. If you have hooks configured
  for those events, **they will start running**: a `PreToolUse` hook exiting 2
  now genuinely blocks the tool, and a `SessionStart` hook exiting 2 stops the
  session from opening. Worth re-reading anything you wrote against the old
  behaviour before you upgrade.
- Hook scripts had no way to tell which event invoked them — the event name was
  always sent empty, so one script couldn't branch on it. It's populated now.
- `SessionEnd` hook output was written to a screen already torn down, so a
  failing or blocked end-hook was completely silent. It prints properly now.
- Zed's generated custom-agent config snippet (`bodega serve --acp
  --print-config zed`) omitted `"type": "custom"` on the `agent_servers`
  entry, so pasting it into Zed's settings produced a config Zed would not
  accept. Fixed and pinned by a test.
- The CLI never told the backend it was running from a terminal instead of
  the desktop app. This meant a fix that adjusts documentation answers for
  CLI users (so `query_docs` doesn't confidently describe an app-only UI
  panel to someone at a command line) was silently doing nothing for every
  CLI session. Every place the CLI starts the backend — `run`, `serve`
  (both `--acp` and `--webhook`), the interactive REPL, and every other
  command that talks to the backend — now sets this correctly.
- Ship the 12 built-in skills in CLI bundles (`bab5436`). Every assembled
  bundle since the skills feature shipped was missing the `skills/` folder —
  the backend looked for it, found nothing, and loaded silently with zero
  skills. No error was shown. If you noticed the built-in skills weren't
  available, this is why.
- Ship the correct native module for each platform, and catch this kind of
  bug automatically going forward (`b3c4fe9`). Two of five release builds
  were getting a native binary built for the wrong OS/CPU baked in
  (Windows builds shipping a Linux binary; Intel Mac builds shipping an
  Apple Silicon one). Both would fail immediately on the affected machine.
  A packaging test now checks the contents of every release bundle before
  it ships.
- The interactive REPL (`bodega` with no arguments) sent a reasoning-effort
  level of "medium" to the model on every message, even when you didn't ask
  for one. `bodega run` already did the right thing here — it leaves effort
  unset unless you pass `--effort`, so the model (or your settings) picks
  its own default. The REPL now matches. If you run a local model whose
  default reasoning effort is not "medium", you'll see different (and
  usually better-suited) behavior in the REPL starting with this release.
  This also means: if you're comparing timing or quality between an older
  and a newer CLI, effort level is one more thing that can differ — check
  with `/effort` if you want to pin it explicitly.
- `bodega --effort bogus` used to be silently accepted and sent to the
  backend as-is. It's now rejected at startup with a list of valid values,
  matching how `bodega run --effort bogus` already behaved.
- Updating an installed plugin could delete MCP servers it had nothing to do
  with, including ones you'd enabled yourself. The update logic treated "not
  in this update's bundle" as "remove it," when it should have only removed
  servers the plugin itself had previously declared and then dropped.
- Verification was matching a written file to its expected deliverable by
  filename alone, so a write to `test/index.ts` could be graded against a
  deliverable declared as `src/index.ts` — passing or failing work for the
  wrong file. Matching is now path-aware, with a bare-filename fallback for
  deliverables that don't specify a directory.
- `bodega serve --webhook` and `bodega self-update` started anyway when they
  couldn't read your configuration, instead of refusing. That meant an
  admin-pinned air-gap policy could be silently skipped if the config file
  was unreadable or corrupt — an unknown air-gap state was being treated as
  "off." Both now refuse and say why when the configuration can't be read.
- `bodega run --agent <name>` could silently fall back to the default agent
  instead of failing when the backend transport couldn't be asked to list
  agent definitions. In normal use this never triggered — only the real
  backend client serves a run, and it always supports the lookup — but a
  named `--agent` is an explicit selection, and a path existed where it could
  be dropped without a word. It's a hard error now, matching the existing
  unknown-name and disabled-agent failures.
- A PreToolUse hook that rewrites a tool's input on stdout was captured
  internally but had no way to reach the backend (the approval POST has no
  field for it yet). The REPL already surfaced a notice saying so rather
  than silently running the original input as if the rewrite had applied —
  that behavior is now pinned by a test so it can't regress unnoticed while
  the wire protocol catches up.

### Security

- `bodega skills trust` / `bodega skills approve <name>` — a cloned repo's
  `.bodega/skills/` do not load until approved; this is the CLI-side view and
  approval path for that gate (approving from the app worked before this,
  approving from the CLI did not). `trust` lists each project skill and
  whether it's approved; `approve <name>` approves one and prints the content
  hash it was approved against. **Approval is bound to that exact file
  content** — edit an approved skill afterward and it goes back to pending,
  because the hash it was approved under no longer matches. Re-approving
  after every edit is the intended behavior, not a bug: approval means "I've
  reviewed *this* text," not "I trust this filename forever."
- The CLI now refuses `preview_interaction` approvals by name, with a reason,
  instead of happening to reject them because it couldn't read a field it didn't
  know about. Same outcome as before, but a decision rather than an accident — a
  browser consent card can't render in a terminal, so it shouldn't be approvable
  from one.
- A project's `.bodega.yml` can no longer turn air-gap *off* for your whole
  install. Project config can tighten, never loosen; your own flag or env var
  still wins, as does a machine policy pin.
- `--air-gap` no longer runs a turn with air-gap unenforced when the backend
  connection can't apply settings. Previously that case was skipped silently: you
  passed the flag, nothing was pushed, and the run used whatever air-gap state the
  backend already had. It now fails the run and says which value it couldn't
  enforce. Runs where you expressed no air-gap opinion are unchanged — those never
  touched the backend's setting and still don't.
- `bodega config set` refuses to flip the agent-browser switches
  (`browser.widened_enabled`, `browser.persistent_sessions`) and points at the
  app's Safety panel instead. Those enable outbound browsing and persistent
  logins, and both are meant to go through the confirmation there rather than a
  one-liner in a terminal.


## [0.2.1] - 2026-08-14

Superseded by `v0.2.2` above; documented here for the record rather than left
as a silent gap in the version history. `v0.2.1` republished `v0.2.0`'s
feature set unchanged, with only the fix below — see the `v0.2.0` note further
down for what `v0.2.0` itself was.

### Fixed

- The release bundler needed the same two fixes already applied to the app
  repo's own pipelines (an npm-11 lockfile regeneration losing libc metadata,
  and a missing root-dependency install step), so `v0.2.0`'s asset-less
  release could actually publish.

## [0.1.7] - 2026-08-05

Bundles engine `v1.0.0-beta.34` (app commit `ff479d15`), pinned so a moved tag
cannot swap the backend under this release. The previous bundle was
`v1.0.0-beta.33`.

### Engine fixes that land with this refresh

Fixed in the app and shipped here. Listed because several matter more to the
command line than they do in the window.

- **DeepSeek models reason by default again.** The engine was sending an explicit
  instruction not to think unless you had chosen a reasoning level yourself.
  DeepSeek turns thinking on by default, so anyone who had not touched that
  setting was running the model with its headline capability off. On a public
  benchmark of 89 tasks it cost 14 solutions.
- **Long answers from DeepSeek are no longer cut off early.** The output ceiling
  was set to a fraction of what the current models actually support.
- **Three safety rules stopped refusing ordinary commands.** Deleting a directory
  inside your project read as an attempt to wipe the filesystem; flags containing
  the letters of a shutdown command were refused; and a one-line script printing a
  variable named `key` was treated as leaking a certificate. This costs more
  headless than in the window: there is nobody to re-prompt, so a false refusal
  can take the whole run with it.
- **Verification stops failing work for checks it could not run.** This matters
  more at the command line than in the window, because the exit code is the whole
  interface: a run that did the job correctly could still exit non-zero, and in a
  script that is indistinguishable from real breakage. Checks that do not apply
  to the request - no framework to look for, no content requirements to match, no
  test to run - were counted as zero rather than left out, so a short correct file
  could not reach a passing score at any setting. They are now excluded from the
  total, and a file is credited for existing even when it is short.

  Partial, and worth knowing the shape of it: the case that prompted the fix went
  from 35 to 50 out of 100 and still does not pass. The rest is blocked on a
  minimum-length rule that cannot be lifted yet without letting stub files
  certify as verified.
- **Overnight and scheduled runs record their verification results.** Runs
  started without a window never passed a project path into the result handler,
  so nothing they verified was ever written down, and nothing could be re-checked
  for regressions later. This is a headless-only bug: it never affected anyone
  working in the app, and it silently affected everything running under `run`.
- **The model's reasoning is saved for runs without a window.** The window used
  to be the only thing writing it, so headless runs stored none at all.
- **Long tasks on a small context window stop losing their place.** The trigger
  that decides when to summarise was measuring against the whole window,
  including the part that cannot be summarised away, so on a small window it
  summarised roughly every third step and reclaimed almost nothing. One task
  spent eighty-six tool calls re-reading the same nine files. This lands hardest
  on local models and on long unattended runs, which is the CLI's territory.
- **Summaries stopped piling up on top of each other**, each one shrinking the
  room left for the next.
- **The task-list reminder reaches the model again.** It was skipped whenever the
  turn's text began with a brace, which is most of them.
- **A background task can no longer have its working copy deleted while it is
  still running**, and a failed comparison no longer reports "nothing to apply".
- **Answers are no longer written to the transcript twice.**
- **Connected tool servers**: arguments containing spaces are no longer split,
  paginated servers expose all their tools rather than the first page, results
  that are not text say so instead of reporting an empty success, and cancelling
  a run now cancels the request on the server.

### Added - in the CLI itself, not waiting on the engine tag

- **`--output stream-json` now records why a run stopped.** A run that ran out
  of time and a run that finished looked identical in the log. The engine has
  always announced its own budget exits - whether it declined to start another
  step because the remaining time would not cover finishing up, or a step was
  cut off mid-flight - and the CLI was discarding those lines before they
  reached the log.

  Both now appear as `diagnostic` lines carrying the reason in the engine's own
  words, the elapsed time, and the budget it was working against. The reason is
  the only place the actual amount of time held back for finishing up is
  recorded; it varies per run, so a fixed number cannot be assumed.

  This is one line per run at most. Found while measuring the engine on a public
  benchmark: the same set of runs was analysed twice and produced opposite
  conclusions about whether the agent was quitting early or being cut off,
  because the line that settles it was being thrown away.

- **The count of files a run changed now includes files written through the
  shell.** It only counted the dedicated file tools, so writing with a redirect,
  a heredoc, `tee` or `sed -i` - how a model actually writes in a terminal -
  counted as nothing. Runs that had done substantial work reported changing zero
  files, and, decisively, so did six runs that completed their task
  successfully.

  The figure remains a documented lower bound rather than a file list, and it
  deliberately stays conservative: a command that only reads must never be
  counted. Two ways of miscounting were found by replaying 635 real commands
  from a benchmark - a `>` inside quotes is text rather than a redirect, and a
  heredoc feeding a script to an interpreter is input being read, not a file
  being written.

- **`--output stream-json` now records what a run decided to do about its own
  verification result.** The verdict was already in the log; the decision taken
  on it was not. A run could grade its work a failure and stop, and nothing said
  whether a repair had even been considered - so a run that gave up early and a
  run that tried and could not were indistinguishable afterwards.

  Each verification round now writes a `diagnostic` line carrying the score, the
  verdict, and which repair round produced it. A score of zero, a failed verdict
  and "repair round 0" are all written out explicitly rather than omitted,
  because those three together are precisely the case worth finding: a run that
  graded itself a total failure and never attempted a fix.

  Found while measuring the engine against other tools on a public benchmark -
  29 of 33 graded failures had never attempted a repair, and the run logs could
  not explain why. Runs that never reach verification produce byte-for-byte the
  same log as before.

- **`--output stream-json` now records when the engine is pacing itself
  against a provider's rate limit.** A client-side wait of up to 45 seconds
  before a request left no trace in the log - the message rode a channel the
  headless route replaces with a no-op - so a slow run and a paced run looked
  identical. Both the wait and the case where the engine decides not to wait
  now appear as `diagnostic` lines.

  This is bounded by construction: the engine only emits it when a delay is
  actually applied or deliberately skipped, so a healthy run against a
  well-provisioned account writes none of these lines. Found the same way as
  the budget-exit gap above - the cost had to be inferred from timing until
  something finally named it.

- **The `bodega-run-v1.json` schema now describes the diagnostic lines it
  already ships.** The `diagnostic` frame gained roughly two dozen fields over
  recent releases - the per-call timing breakdown, the rate-limit pacing
  fields, the loop-exit reason, the verification-repair fields - and the
  published schema still only listed the original six. Anyone validating the
  stream against the schema we publish would have rejected every diagnostic
  line the engine now emits. The schema still rejects unknown fields; it now
  also lists the ones that are real. A validating test for the diagnostic
  frame was added so the two cannot drift apart again silently.
- **`bodega run` can forward a sandbox-widening root to the backend again,
  now safely.** The app moved this switch from an environment variable
  (`BENCH_SANDBOX_ROOT`) to a backend argv flag, because an environment
  variable inherits across every child process a shell spawns - a leftover
  export from an earlier session silently widened the agent's filesystem
  sandbox on a later, unrelated run. Argv does not inherit, so the new form
  cannot do that by accident.

  This closes the gap that switch left in the CLI: there was no way to pass
  the new flag through, so a Terminal-Bench task whose deliverables lived
  outside the task's working directory could not pass. The new flag is
  intentionally undocumented in `bodega run --help` - it is an operator/bench
  knob, not something a normal run needs - and it validates the path at the
  command line before the engine ever sees it: a value shaped like a Windows
  path is rejected immediately, naming the Git-Bash path-rewriting bug that
  causes it and the two ways to avoid it, rather than failing later with less
  context. A run that does not pass the flag is unaffected - the engine
  receives exactly the arguments it always has.

### Also worth carrying at the same time

- The installer shrank by about 39% in the app. The CLI bundles the engine rather
  than the shell, so the packaging work does not carry directly - but the backend
  dependency pruning does, and the bundling step should be re-measured after the
  refresh to see whether the same `--omit=dev` staging helps here.

## [0.1.6] - 2026-07-27

### Added
- **The bundled engine is now beta.33, the verification release.** The CLI ships
  its own copy of the engine, and that copy was two releases behind, so none of
  the grading work had reached the command line. It has now.

  The change that matters: the engine used to report finished work as failed.
  Measured against an independent verifier across 89 real tasks, it solved 35 and
  called 29 of those failures, because "I could not observe this working" was
  treated the same as "I watched this fail". Only an observed failure fails a task
  now. If you gate CI on `bodega run`, expect fewer spurious non-zero exits.

  Carried over from the release hold that followed: a dropped connection can no
  longer cause the same request to run twice and apply every file edit a second
  time; the credential scanner can no longer be defeated by padding a secret with
  filler, and a second copy of that scanner, which feeds output that leaves the
  machine, had been missed entirely; and a correct plain-text or Markdown file is
  no longer scored 20 out of 100 and reported as a failure, which had capped every
  non-code artifact the engine produced.

  One behaviour change worth knowing: a request naming a range of files with "to"
  or a hyphen ("create out1.txt to out5.txt") is no longer expanded into the files
  in between. The files you actually named are contracted and the run reports as
  unverified rather than claiming success over a partial list. Ranges written with
  "through" still expand.

- **Runs report what they cost.** A finished run now carries token counts, cache
  usage and spend alongside the existing timing and tool counts, in the streamed
  output and in `--output json`. Previously a headless run said nothing about its
  own usage, so there was no way to see what a long job had consumed without
  opening your provider's dashboard.
- **A run identifies itself as unattended.** `bodega run` now tells the engine it
  is running headlessly. Several behaviours meant for unattended work were gated
  on that signal and had never once taken effect from the command line, because
  the signal was never sent: capable models were held to guard rails intended for
  small local ones, and an unattended run was not given the extra room it was
  meant to have. Interactive and editor sessions are unaffected, and the field is
  omitted entirely when it does not apply, so an older engine sees no change.

### Changed
- **Exit code 3 now also means "the run could not be graded".** The engine has
  started reporting a new outcome: when it edits files under a task it could not
  classify, the only thing it can check the work against is the list of files it
  just edited, so every check would pass by construction. Rather than report a
  pass it did not earn, it now marks the run ungraded.

  Read literally, that outcome looks like a verification failure, and without this
  release the CLI would report it as one — a run that exited `0` yesterday would
  exit `1` today and print `FAILED`, with a score to match and nothing you could
  act on. That is wrong twice over: the work usually happened, and nothing about
  it was actually checked.

  So an ungraded run now exits `3` — the code that already means "the run
  finished and nothing was verified" — and reads `NOT VERIFIED`, not `FAILED`. It
  is deliberately not `0`: nothing was verified, so it should stay visible rather
  than pass silently. `--qel-threshold` no longer applies to these runs, because
  the score it would compare against is meaningless. If your pipeline should not
  fail on an unverified run, `qel: { no_verification_is: pass }` in `.bodega.yml`
  maps `3` to `0` and now covers this case — while a genuine verification failure
  still exits `1` and is still not maskable that way.

  **If you gate CI on the exit code, check how you treat `3`.** `--output json`
  and `--output stream-json` carry a new `ungraded` field alongside `passed`, so
  a script can tell an ungraded run from a task that simply had nothing to verify.
- **`bodega loops run` still exits 0 for a parked run**, and now accepts
  `--output json` so a script can read the run's `status` (`applied`, `parked`,
  `no_changes`, `qel_failed`, `failed`, `cancelled`) and act on the difference. A
  parked run means nothing was applied and it needs your review — a real outcome,
  not a break — and more runs will park now that the engine grades more strictly.
  Changing the exit code would have broken every pipeline that reads non-zero as
  "the loop failed", so the detail lives in the output instead.

### Fixed
- **Cloud Boost spend now counts against `--max-cost`.** Boost is billed on a
  separate channel from your own provider keys, and the CLI was only watching the
  key-based one. A run served entirely by Boost reported a cost of $0 and never
  reached its ceiling, no matter how much it spent. The interactive session had
  the same blind spot: the on-screen counter sat at $0, and the warning at 80% and
  the block at 100% never fired. Both surfaces now count it. The two channels are
  tracked separately and added together, so neither figure can distort the other.
- **`.bodega.yml` keys that the built-in help documented now actually work.**
  `bodega help air-gap` described `privacy: { air_gap: true }` and
  `bodega help modes` described `permission_mode:`; neither key was ever read, so
  a config written from that help did nothing and said nothing — including, in the
  air-gap case, leaving someone who believed their data stayed local un-gapped.
  Both spellings are now honoured, and the help has been corrected to name the
  real keys (`general.air_gap` and `mode`).
- **Built-in help no longer documents things that do not exist.**
  `bodega help air-gap` offered `bodega --air-gap` for an interactive session;
  there is no such option there and it exited with an error. Use
  `BODEGA_AIR_GAP=1` or `.bodega.yml` for the REPL, and `bodega run --air-gap`
  for a single run. `bodega attach --help` and `bodega run --help` listed an exit
  code 5 that is reserved and never returned, and `attach --help` omitted codes
  6, 7 and 8 that it genuinely forwards.
- **Prompts that start with a dash no longer fail to run.** A prompt whose first
  line began with `-` was read as an unknown command-line option and the run
  refused to start. Prompts beginning with `-` or `--` now work, `--` still ends
  the options explicitly, and genuinely malformed options still fail loudly.
- **A failed run now tells you why.** Runs that ended without a verdict exited
  with a bare error code and no explanation at all. They now report what
  happened, how long they ran and how much work they did — in the streamed
  output, in `--output json`, and as a line on standard error.
- **Works on older Linux distributions again.** The bundled database library was
  built against a newer system C library than Debian 11, RHEL 8 and similar
  ship, so the CLI failed on startup there. Linux builds now target an older
  baseline, and the build fails if that ever regresses.
- **A run that produced nothing now says where it stopped.** If a run stalled
  before it began working, the log held one line saying it had started and then
  nothing at all — no error, no clue, no way to tell a stuck engine from a slow
  model. The engine had been reporting its startup progress the whole time and
  the CLI was discarding it. Those messages now appear in the run log, so silence
  is diagnosable rather than opaque.
- **The count of changed files was almost always zero.** Writes were matched
  against a list of tool names that did not include the one the engine actually
  uses to write files. Anything reading that count — a script deciding whether a
  run did any work — saw finished work as a no-op. It now also confirms a file
  was written rather than merely read, so the count does not swing the other way.
- **Runs report per-step progress.** The engine marks each step of its loop and
  the CLI was dropping those markers, so a long quiet stretch could not be
  explained: there was no way to tell one very slow step from several ordinary
  ones. They now appear in the streamed output, which is enough to see where a
  run's time actually went.

## [0.1.5] - 2026-07-24

### Changed
- **The bundled engine is updated to the beta.32.1 desktop release.** Headless
  and REPL runs now inherit a wave of agentic-loop and small-model reliability
  fixes: a deadlock fix for tool calls that pass array/string parameters in
  unexpected shapes, a better greeting/small-talk gate and coaching messages
  for lighter local models, a cap on repeated narration with a nudge when a
  model invents its own tool-call syntax, recovery for three more invented
  tool-call formats, better routing of memory-related requests, compatibility
  with community model files that used a strict system-prompt template and
  previously rejected every request, a fallback for reading free GPU memory
  when the primary method is unavailable, and a fix for stale verification
  state leaking between sessions. The CLI's own code has no changes required
  for this wave.

## [0.1.4] - 2026-07-17

### Added
- **A workspace trust prompt before a cloned repo's config can run anything.**
  A project's `.bodega.yml` or `.bodega/mcp.json` can define MCP servers, and
  `.bodega.yml` can define lint and test commands for the repair loop. Opening a
  repository no longer applies those automatically. The first time a project
  wants to register an MCP server or run a project-defined command, it is held
  until you approve it, and approval is remembered per project. Editing the
  command, its arguments, its credential variable, or its network setting asks
  again. In a non-interactive run, an unapproved command is skipped rather than
  run.
- **A machine policy that a single session cannot loosen.** An administrator can
  place a policy file that forces air-gap on, adds tools to the deny list, or
  disables the repair loop. A per-session flag can make a session stricter but
  never weaker than the policy, at startup and during a session.

### Changed
- **The bundled engine is updated to the beta.32 desktop release.** Headless and
  REPL runs now inherit that release's agent-reliability and safety work,
  including the vendor-tuned sampling defaults for local model families, the
  centralized cloud-spend recording and caps, and the wider air-gap coverage.

### Fixed
- **Secrets are removed from traces and session exports.** A `--trace` file and
  a `session export` now redact API keys, tokens, and private keys that appear
  in tool output, so a run that reads a credentials file does not copy it into
  the exported record. Redaction happens before anything is written to disk.
- **The built-in update channel is pinned to its official host.** The default
  self-update source is checked to be the official host before it is used, so a
  tampered configuration cannot silently repoint it. An explicitly configured
  custom channel is still honored.

## [0.1.3] - 2026-07-10

### Changed
- **Bundled desktop engine refreshed** so headless and REPL runs inherit the
  latest desktop-release agent-reliability fixes. (Released without a detailed
  changelog entry at the time; recorded here for completeness.)

## [0.1.2] - 2026-07-09

### Added
- **`bodega loops` is now a full scheduling surface.** The backend's scheduled
  automations (cron/interval agentic tasks, QEL-gated apply, run in isolated
  worktrees) were already there; the CLI now drives all of them:
  - `loops list` shows each loop's trigger, enabled state, last run
    (status + QEL score) and next fire time. `--output json` emits the same
    with the full last-run row embedded for scripts.
  - `loops create --name N --prompt "..." --cron "0 3 * * *"` defines a loop.
    Cron is sanity-checked client-side (field count) before the round-trip; the
    backend stays authoritative. `--disabled` defines a loop without arming it;
    `--every`, `--on-comment`, and `--on-map-stale` cover the other triggers.
  - `loops enable|disable|delete <name-or-id>` manage a loop by name or id.
    `delete` asks for confirmation on an interactive terminal (`--yes` skips it;
    a non-interactive shell without `--yes` is refused rather than run blind).
  - `loops runs [name-or-id]` lists recent runs; `--follow` streams the live
    `loop_run_status` channel until you press Ctrl-C, optionally filtered to one
    loop. Every subcommand works non-interactively with clean tabular or JSON
    output, and fails soft against an older backend that lacks loops.
- **Verification moat is now visible.** The CLI surfaces three QEL verification
  lanes it already inherits from the backend but never showed:
  - **Answer grounding.** On question turns that used tools, the score card and
    the human / headless run summary now note when an answer was NOT grounded
    (for example, it cited a file it never read). A grounded answer prints
    nothing to avoid noise; `/proof` shows the full verdict either way. It is
    advisory - it never changes the verdict or the exit code.
  - **Modification proofs.** The project's own lint/test results (such as
    `npm run lint --silent` and `npm test --silent`) now appear as pass/fail
    proof-gate lines on fix/modification tasks, as fix evidence.
  - **Contract review.** Code-review findings surface on the card and in `/proof`
    when the backend's contract-review lane is on.

  In `--output stream-json`, the `qel_score` envelope carries three new optional
  fields - `proof_gates`, `answer_grounding`, and `code_review` - documented in
  `docs/schemas/bodega-run-v1.json`. They are additive and omitted when absent, so
  existing consumers and older backends are unaffected. No exit-code semantics
  change; this is visibility only.
- **Drift badge in the status bar.** When the connected backend has a recorded
  Drift Radar scan showing regressions in the current project's contracts, the
  status bar now shows a `drift: N` indicator and drops a one-time note into the
  scrollback pointing you at the desktop app's Drift Radar for the full report.
  It is read-only (the CLI never runs a scan itself) and fails silent against an
  older backend that predates Drift Radar, so it never breaks or warns spuriously.
- **Keyless first run lands you on a local model.** First launch with no cloud
  key configured now offers a local option (Ollama or bundled llama.cpp) right
  in the onboarding flow, driving the backend's own hardware-fit and install
  logic. Pick it and onboarding installs the runtime if needed, pulls a
  recommended model for your machine, and verifies it responds, so you can
  start coding with no API key at all. Onboarding never touches licensing.

### Changed
- **`bodega run` splits transport death into its own exit code.** Exit `3`
  previously meant two different things: a task that finished with nothing to
  verify, and the backend connection dropping mid-run. Scripts could not tell an
  unverifiable success from a lost connection. Exit `3` now means only
  "finished, nothing to verify"; a mid-run connection drop is a new exit `8`. A
  retry is pointless on a `3` but may help on an `8`. Pre-run spawn/connect
  failures are still exit `2`, and `no_verification_is: pass` still maps `3` to
  `0` but never masks an `8`.

### Fixed
- **Piped stdin can no longer hang or exhaust memory on a runaway pipe.**
  Headless prompt reads from stdin are now bounded to 10 MiB, so a
  misconfigured pipe (or a mistaken `cat /dev/zero |`) fails fast instead of
  reading forever.
- **Em-dashes normalized to hyphens across CLI output.** All user-facing
  messages (TUI notices, headless summaries, error text, help copy) now use
  plain hyphens for consistency; comments and internal identifiers are
  unaffected.

## [0.1.1] - 2026-07-07

### Added
- **`--model` is validated at launch.** A mistyped model id (`bodega --model
  qwen3.6:27` for an installed `qwen3.6:27b`) used to boot a normal-looking
  session whose first message errored with "model not found". The REPL now
  checks an explicitly passed `--model` against the provider's installed list
  at boot and fails fast with a did-you-mean suggestion plus the installed
  models. Best-effort by design: offline boots, disconnected providers, and
  empty lists skip the check - the pre-flight can never block a boot.

### Fixed
- **Linux builds now run on mainstream distributions.** The bundled SQLite
  native module required GLIBC 2.38, so the CLI crashed on startup on every
  Linux older than Ubuntu 24.04 - that includes Ubuntu 22.04 LTS, Debian
  11/12, RHEL 8/9, and Amazon Linux. Because every command loads the database
  first, the whole CLI was affected, not one feature. The release now compiles
  the Linux native modules from source against an older GLIBC (2.35), and the
  pipeline fails the build if the result still needs a too-new GLIBC, so a
  Linux binary can never silently ship broken again.
- **Switching models before your first message no longer blanks the screen.**
  A pre-first-turn `/model` switch dropped the welcome pane, leaving only a
  lone "switched to …" line on an empty screen. The switch notice is now a
  quiet note: the welcome pane stays up (its header already shows the new
  model) and the notice renders in the scrollback once real conversation
  exists. Error and command-reply notes still surface immediately.

## [0.1.0] - 2026-07-06

The first public release of Bodega One Code (CLI): the terminal surface of the
Bodega One family. Local-first agentic coding with BYOK cloud models or fully
local models (Ollama / llama.cpp), a hard air-gap mode, MCP management,
parallel fleet runs with QEL-verified winner selection, scheduled QEL-gated
loops, and a data dir shared with the Bodega One desktop app and agent.

### Added
- **`bodega loops` - scheduled agentic tasks from the terminal** (gap C4). Create,
  list, run, inspect the history of, import, and delete Bodega Loops: recurring
  agent tasks that run on your machine in an isolated git worktree, gated by QEL
  verification. `bodega loops create --name nightly-docs --task "Sync inline docs"
  --every "0 2 * * *"` (cron; or `--every 30` interval minutes, `--on-comment`,
  `--on-map-stale N`); `--apply park|auto-if-pass|dry-run`. The CLI implements no
  scheduler of its own - loops live in the shared backend, so a loop created here
  is the same one the desktop app manages, and vice-versa. `run` waits for the
  verified result and derives its exit code from it (QEL-failed → 1) so a script
  can gate on the outcome. The scheduler fires while loops are enabled (Settings
  → AI Behavior → Loops).
- **Family-shared canonical data dir** (gap S1, CLI half). The three Bodega apps
  (desktop IDE, CLI, agent) historically resolved *three different* data dirs, so
  a provider key / MCP server / session set in one was invisible to the others.
  The CLI now resolves a neutral canonical location - `%LOCALAPPDATA%\BodegaOne`
  (Windows), `~/Library/Application Support/BodegaOne` (macOS),
  `${XDG_DATA_HOME:-~/.local/share}/bodegaone` (Linux) - shared with the other
  surfaces, with `BODEGA_USER_DATA_DIR` as the family override. Migration is
  strictly safe: **copy-not-move** (a legacy dir is never touched, so no data can
  be lost), auto-migrating only the unambiguous single-legacy-source case;
  when multiple populated legacy dirs exist it does **not** guess which is
  authoritative - it keeps using the app's own historical dir (zero regression)
  and drops a `.consolidation-pending.json` marker for a deliberate consolidation
  step. A hot source (a legacy app actively writing its DB) defers migration to a
  later launch. Verified live on a 3-dir machine: the CLI kept its own dir and the
  48MB desktop DB was byte-identical afterward. Agent + desktop halves land next.
- **`bodega fleet`** - run one task N ways in parallel and pick the best (gap
  C2a). `bodega fleet "<task>" --split 3` forks 2–5 isolated git worktrees
  (branch `fleet/<id>/m<n>`), runs each as an independent detached background
  run with its own backend process and its own QEL verdict, then
  `fleet attach` aggregates the results (status, exit, QEL score, diffstat per
  member) and RECOMMENDS the highest-QEL passing member - apply stays explicit
  (`fleet apply <id> --member <n> [--strategy squash|merge]`, clean-tree-only),
  matching the backend GUI's own manual-winner posture. `fleet
  status|list|discard` complete the lifecycle. The 2–5 split cap is the C2a
  concurrency gate (mirrors the backend's VRAM ceiling policy - unbounded
  concurrent heavy runs have taken machines down in live testing). Run flags
  after the prompt (`--model`, `--deny-tools`, `--qel-threshold`, …) forward to
  every member; `--cwd/--bg/--task-id/--output` are fleet-owned and rejected.
- **`bodega models`** - local runtimes and models from the terminal (gap C3). A
  keyless user on a bare machine no longer needs the desktop app to get a local
  model: `bodega models` shows runtime status (Ollama + bundled llama.cpp) plus
  hardware-fit model recommendations for THIS machine; `models install-runtime
  [--runtime ollama|llamacpp] [--flavor <gpu>]` drives the backend's existing
  checksum-pinned installers with live progress; `models pull <name>` /
  `models rm <name>` download and delete models via the backend's model hub
  (idempotent pulls - attaching to an in-flight download is not an error). The
  CLI re-implements zero install logic: platform installers, SHA256 manifests,
  path sandboxing, and the air-gap gate all stay in the shared backend (installs
  and pulls are refused under air-gap; read-only status still works). Onboarding-
  wizard integration ("set up a local model" as a first-run choice) is queued as
  the follow-up slice.
- **MCP management from the CLI** - `bodega mcp add / edit / remove / credential`
  give a CLI-only user full parity with the desktop app's MCP settings, by driving
  the backend's existing per-server CRUD routes (duplicate-name rejection,
  cmd validation, auto-connect on add, and live reconcile on edit all come from the
  shared backend for free). `add --from <file>` imports a portable
  `{"mcpServers": {...}}` JSON config (stdio entries only - remote url/SSE/HTTP
  entries are rejected loudly since the backend is stdio-only; `--url` is reserved
  and errors with the same explanation). Credentials go through the encrypted
  credential route: `credential set <server> --stdin` keeps secrets out of shell
  history; multi-var `env` blocks import their first key and warn about the rest.
- **Project-local `.bodega/mcp.json`** - a second, tool-portable declarative source
  next to the `.bodega.yml` `mcp:` block (YAML wins on any id collision, with a
  warning). Embedded credential values are never auto-stored at startup - a warning
  points at the one-time `bodega mcp add --from` import instead.
- **Headless MCP reconcile** - `bodega run` now applies the project's MCP config
  before streaming, exactly like the REPL always did. Previously the reconcile was
  REPL-only, so scripted/CI runs silently saw none of the project's MCP servers.
- The `.bodega.yml` `mcp:` block (and the reconcile diff) now supports
  `enabled_tools` / `disabled_tools` / `required` - these backend config fields were
  previously unreachable from the CLI's write path entirely.
- **`bodega self-update`** (alias `bodega update`) - a non-destructive check of the
  release channel that reports whether a newer version is published and how to get
  it. `--channel <url>` (or `$BODEGA_UPDATE_URL`) points at a release manifest;
  `--json` emits the raw status. This closes a shipped broken promise: the
  CLI-vs-backend version-skew warning already told users to "run: bodega self-update",
  but no such command existed. In-place binary replacement is deliberately deferred
  until signed releases are published and the swap can be verified per platform
  (the Windows running-exe lock is the tricky case); today the command checks and
  instructs. Dev/un-stamped builds and an unreachable channel both fail soft - a
  version check never breaks the CLI or a wrapper script.
- **Portable sessions** - `bodega session export <id> --out <file>` writes a session's
  transcript to a versioned, self-describing JSON artifact so it can be backed up,
  shared, or moved to another machine (`/resume` only reaches the local backend).
  `bodega session import <file> [--print]` validates the artifact (failing closed on
  an unknown/future version) and optionally renders it; `bodega session list` shows
  persisted sessions. Export refuses a transcript that looks like it contains secrets
  unless `--force` is passed.

### Security
- **`--deny-tools` is now honored no matter where it sits on the command line.**
  Because Go's flag parser stops at the first positional, `bodega run "<prompt>"
  --deny-tools shell` silently dropped the deny list (and folded the flags into the
  prompt text) - a headless run you believed was sandboxed had no tool restriction
  at all. `run` now permutes flags and positionals, so flags before *and* after the
  prompt are parsed. `--provider`/`--model`/`--mode` placed after the prompt were
  dropped the same way and are now honored too. (Backend companion fix: the deny
  list is now also alias-aware, so `--deny-tools shell` blocks `bash`/`run`/`git`.)

### Fixed
- **`--output stream-json` emits only the documented v1 envelopes.** The raw
  internal frame journal used to ride the same stdout, interleaving a second
  undocumented schema (in one run, 256 journal frames drowned 13 v1 envelopes)
  - a consumer filtering on `schema_version: "1"` saw almost no stream and
  everyone else got duplicate events. Raw frames remain available via
  `--trace <file>` and `bodega logs`.
- **The REPL frame always fills the terminal.** The rendered frame was shorter
  than the window, so the whole UI top-anchored in the alt-screen with dead rows
  under the input - a constant float that grew as an open `/`-command palette
  narrowed while typing. The frame is now trued up to the exact terminal height
  by construction (a drifted pane can cost a scrollback row, never float the UI).
- **You vs Bodega turns are now distinct at a glance.** The two turn labels were
  lowercase words differing only in color; the user turn is now `❯ You` with the
  body dimmed and the agent turn `◆ Bodega` in the brand accent, with a hairline
  rule between exchanges and a live typing cursor on the in-flight response.
- **`bodega fleet status` / `attach` default to the latest fleet.** A bare
  `fleet attach` errored "a fleet id is required" even though the universal flow
  is `fleet "<task>"` immediately followed by `attach`; the read-only verbs now
  target the most recently created fleet (apply/discard still require the id).
- **`bodega mcp` no longer reports a just-added server as disconnected.** Each
  invocation spawns a fresh backend that reports *live* connection state, so
  `mcp list` showed every enabled server "disconnected · 0 tools" a second after
  `mcp add` proved it connects. `list` now connects enabled servers first, then
  reports what actually happened.
- **Onboarding never offers an embedding model as the default.** The model pick
  listed the provider catalog alphabetically and the non-interactive path takes
  the first entry, so a machine whose first model was an embedder got an
  un-chattable default. Embedding models are filtered from the pick list.
- **Context-window overflow is no longer a silent failure.** When a run's prompt
  exceeds the model's resolved context window (common on local models - the
  backend caps `num_ctx` to a VRAM-safe size, so a big model on a modest GPU can
  resolve to as little as 4096), the model quietly loses the task, does no
  verifiable work, and the run exits 3 with an empty-looking result - no clue
  why. The human card now warns with the actual numbers ("the prompt (8190
  tokens) exceeded this model's context window (4096) on your hardware…") and
  suggests a smaller/larger-VRAM model; `--output json` carries a
  `contextOverflow` object. Found + fixed during in-house battle-testing of
  `bodega fleet`, where two members reproduced the failure identically.
- **`bodega models` reported a running Ollama as "not installed."** The status
  decoder used `installed`/`version` but the route emits
  `alreadyInstalled`/`pinnedVersion` - so the fields silently defaulted to
  false/empty. Now decodes the routes' real keys, with fixture-shaped regression
  tests so a future rename fails the test instead of the UI. (Battle-test find.)
- **Battle suite is hermetic against the host environment.** With
  `BODEGA_INSTALL_ROOT` (or `BODEGA_NODE`) set in the shell, the suite would drive
  the binary against the *real* backend instead of the in-repo mock - leaking a
  process and (on Windows) hanging ~60s then failing on temp-dir cleanup. The gate
  now neutralizes both for every battle test.

### Added
- **Image input** - attach images to a prompt for vision models: `@path/to/image.png`
  in the REPL composer, or repeatable `--image <path>` on `bodega run`
  (png/jpg/jpeg/gif/webp). Paths go through the same sandbox as `@file` refs. If the
  resolved model can't see images, the CLI warns you up front instead of silently
  dropping them.
- **Full-turn checkpoints** - `/undo` now reverts both the files *and* the
  conversation for the last turn (previously files only), and a new **`/rewind`** steps
  back N turns at once: `/rewind` lists available checkpoints, `/rewind <n>` rolls back
  to that point.
- **Per-session cost budget** - cap BYOK/cloud spend with `bodega run --max-cost <usd>`
  or `budget.max_cost_usd` in config. A `/budget` command shows spend against the
  ceiling in the REPL; the CLI warns at 80% and hard-stops at 100%. An over-budget
  headless run exits with a new distinct code **7**, so CI can tell "too expensive"
  apart from a QEL failure.
- **Two-phase backend readiness** - headless runs now wait (by default) for the
  backend's full toolset (MCP servers + skills) to finish loading after the health
  gate, so a run dispatched at startup doesn't execute with a partial toolset.
  `--no-wait-settle` opts out and dispatches at first ready; if the backend never
  reports settled within the timeout, the run proceeds with a note rather than failing.
- **`bodega run --bg`** - detach a headless run and get a task id back immediately,
  with `bodega attach <id>` to wait for the result, plus `logs` and `runs` to inspect
  background tasks.
- **`bodega run --mode ask|plan|act`** + **`--profile <name>`** - set the permission
  mode explicitly in headless runs, or apply a named permission profile stored in the
  backend's settings.
- **Versioned `stream-json` output** - `--output stream-json` events now carry a v1
  envelope, so scripts can pin against a stable event taxonomy.
- **Session lifecycle tracking** - the CLI now tracks session state transitions
  explicitly, so resumed, replaced, and ended sessions can't be written to after the
  fact.
- **Richer diff rendering in the REPL** - word-level inline highlighting for modified
  lines, and unchanged context collapses behind a summary line instead of filling the
  scrollback.
- **Permission-mode pill** - the REPL status bar shows the current permission mode in
  color, cycles it with Shift+Tab, and adds a prompt-cache hit-rate segment. - a GitHub webhook ingress that turns a labeled (or
  opened-with-label) issue into a verified, QEL-gated automation run. Every delivery is
  HMAC-SHA256-verified over the raw body against the shared secret
  (`--webhook-secret` or `$BODEGA_WEBHOOK_SECRET`) *before* its body is interpreted -
  an unsigned/mis-signed request is rejected `401` and never dispatches. A matching
  delivery (default trigger label `bodega`, set with `--webhook-label`) runs through the
  backend's verified-automation pipeline (isolated worktree → headless run → PR) via
  `POST /api/github/run-task`; the GitHub PAT stays server-side and never crosses the
  CLI boundary. Runs dispatch serially (the backend is single-flight) and asynchronously
  (within GitHub's ~10s delivery window). Binds to `127.0.0.1:8787` by default
  (`--webhook-addr`); front it with a tunnel/reverse-proxy for external delivery.
  Exactly one of `--acp` or `--webhook` is required.
- **`bodega run --tier fast|smart|code`** + **`/tier`** - force the routing tier for a
  turn. The CLI resolves the tier to a concrete model via the backend router
  (`llm.fast_model` / `smart_model` / `code_model`) and hard-pins it (`modelPinned=true`,
  so routing rules are skipped - an explicit tier outranks rules). `--tier` is mutually
  exclusive with `--model` and `--dual`; `/tier off` reverts to the pre-force model.
  Single-active presets (llama.cpp / LM Studio) resolve every tier to the default model
  and the CLI surfaces that verbatim. Reuses `POST /api/routing/classify`; no backend
  change.
- **Shell-fix offer in the REPL** - when a `!<cmd>` exits non-zero, a one-key
  "press y to ask the agent to fix it" appears; `y` sends the failing command +
  its output to the agent as the next prompt. Any other key dismisses it.
- **`bodega run --output-schema <file>`** - validate the run's final answer against a
  JSON Schema. On a mismatch (or a non-JSON answer) the run exits **6** - a distinct
  code so CI/jq pipelines can gate on a typed answer shape, separate from the QEL
  verdict. It's the last gate (only turns a passing run into a failure) and is skipped
  under `--dry-run`. A surrounding ```json fence is tolerated.
- **`bodega review`** + **`/review`** - AI code review of your uncommitted changes
  (working-tree diff, or branch-vs-base), printing structured Critical / High /
  Suggestions findings. `--full` / `/review full` ignores the per-project delta cache.
  Reuses the backend reviewer; honors air-gap (needs a local model when on).
- **`bodega init --analyze`** - scan the project and draft `BODEGA_PROJECT.md`
  (stack, build/lint/test commands, structure) in one command, instead of running
  the onboarding wizard. Reuses the backend ProjectAnalyzer.
- **`bodega run --fallback <csv>`** + **`/fallback`** - set the failover model chain
  (`llm.fallback_models`). On a retriable primary failure (rate-limit/5xx/timeout) the
  backend fails over to the next healthy model. `/fallback off` clears it.
- **`bodega run --dual architect=<id>,editor=<id>`** + **`/dual`** - enable the
  sequential dual-model pipeline (`agent.dual_model`): a planner model drafts, an editor
  model executes. Distinct from `/model architect …` (which writes concurrent routing
  rules). `/dual off` disables it.
- **`@file` line-ranges** - attach a precise slice of a file: `@path/file.go:10-40`
  (also `:N` for one line, `:N-` to EOF, `:-M` from the top). Strictly additive - a ref
  with no range reads the whole file as before; the path sandbox is unchanged.
- **`.gitignore` / `.bodegaignore`-aware `@`-picker** - the file autocomplete now reads
  the project-root `.gitignore` (and a `.bodegaignore` supplement) and prunes those
  paths, with glob support (`*.snap`, `gen/*`). Build output and generated files no
  longer clutter the picker.
- **`bodega run --effort`** - set the reasoning tier (off|low|medium|high|xhigh|max) in
  headless/CI runs (previously REPL-only). Out-of-range tiers clamp per model.
- **`bodega --bare`** - start the REPL with no project customizations (hooks, custom
  commands, MCP reconcile) for a clean, reproducible session and config bisecting.
- Interactive REPL (Bubble Tea): streaming, tool/plan approvals, unified diffs, the QEL
  score card, model + dual-model picker, slash commands, `@`-file / `!`-shell composer.
- Headless `bodega run` with the QEL-derived exit-code contract (0–5), `--output`
  human|json|quiet|stream-json, `--trace`, `--deny-tools`, `--qel-threshold`,
  `--dry-run`, `--answers`, `--air-gap`, and stdin-piped prompts.
- `bodega serve --acp` - ACP stdio relay for editor integration (`--check` to diagnose).
- Slash commands: `/model` (+ dual-model), `/provider`, `/connect` (masked in-session
  key entry), `/effort`, `/mode`, `/goal`, `/mcp`, `/loops`, `/diff`, `/undo`, `/resume`,
  `/proof`, `/repair`, `/tokens`, `/stats`, `/compact`, `/new`, `/clear`, `/help`.
- `bodega doctor` (environment diagnostics, `--json`), `init` onboarding wizard,
  `config get/set/list` with per-key provenance, `mcp` enable/disable.
- Lifecycle hooks, custom project commands (`.bodega/commands/*.md`), MCP reconcile from
  `.bodega.yml`, the `/repair` lint/test loop, and git-checkpoint `/undo`.
- Air-gap enforcement: outbound network paths fail closed when air-gap is enabled.
- Packaging: cross-platform builds, bundled Node runtime, install scripts
  (curl/irm + Scoop/Homebrew/npm), and a tag-triggered release pipeline.

### Changed
- **Faster interactive rendering** - the REPL scrollback re-renders incrementally from
  a cached prefix instead of rebuilding the whole transcript every frame, which keeps
  large sessions responsive.
- **Faster startup** - independent post-onboarding boot round-trips now run in
  parallel instead of sequentially.
- **Background file indexing** - the `@`-autocomplete file index is built off the UI
  thread at startup, so the first `@` no longer stalls the composer in large projects.
- The REPL usage text now documents `--repair` and `--effort`.
- The reasoning-tier valid set + validation are now a single source of truth in
  `internal/core/model` (shared by `bodega run --effort` and the REPL `/effort`).
- A pre-release battle-test suite now gates the first release (internal; no user-facing
  behavior change).

### Fixed
- `/undo` after switching sessions (`/resume` or `/new`) no longer restores files from
  the previous session - checkpoints are invalidated on any state-replacing transition.
- The REPL renders on the alternate screen buffer, so quitting restores your terminal
  scrollback instead of leaving the session transcript behind.
- Stacked overlays (pickers, approvals) no longer collapse the scrollback when the
  terminal is short - chrome height is clamped.
- `bodega review` sends the resolved project path instead of the raw `--cwd` flag
  value.

### Notes
- The release mirror is `BodegaoneAI/bodegaone-releases`.
