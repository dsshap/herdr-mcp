# herdr-mcp lockdown runbook

Implemented Dec 21, 2026 on the private fork (`dsshap/herdr-mcp`, branch `lockdown`, based on v1.7.1 / `0562bc80`). This replaces the original Dec 19 planning document with the as-built state and operating notes.

## Goal

Let Grok read pi sessions in the Herdr app and type the next prompt into them, with three rules:

1. Nothing auto-updates.
2. The machine connects only to our own Cloudflare Worker.
3. Remote callers can only read and type into existing terminals; everything else is refused unless explicitly added to the allowlist.

## Architecture

```text
Grok connector  ->  herdr-edge.dsshap.workers.dev (our Cloudflare Worker)
                ->  outbound WebSocket Link (no inbound port)
                ->  herdr-mcp runtime (herdr-core backend)
                ->  Herdr Core terminal panes (pi sessions)
```

## Installed state (devbox)

- Worker: `herdr-edge` at `https://herdr-edge.dsshap.workers.dev` (Edge epoch 9, runtime contract epoch 7, `EDGE_VERSION=1.7.1`).
- Device: `devbox` (`dev_01MACVWJ7EN50JB8ZSE191376K`), Ed25519 key bound, status online.
- Connector: `conn_i5A0gQGl52TiIlwBrEHpyc` (`Grok`), active, OAuth token issued and used.
- Runtime: installed managed generation `rust-91b70567fab2a008`, version 1.7.1, 18 tools.
- Config: `~/.config/herdr-mcp/config.json`
  - `runtime.backend = "herdr-core"`
  - `update.check = false`
  - `edge.public_origin = "https://herdr-edge.dsshap.workers.dev"`
  - `agent_skill.targets = []`
  - `tailnet` disabled by default
- Service plist environment: only `HERDR_SKILL_NETWORK=0` (plus standard service values). `HERDR_MCP_READONLY` is off.
- Services: `dev.herdr-mcp.server` and `dev.herdr-mcp.link-prod` loaded; no `dev.herdr-mcp.auto-update` job.

## Code changes in the lockdown build

Runtime (`crates/herdr-mcp/src/`):

- **Updates disabled.** `updater.rs` (`auto`, `apply`, `major_apply`) and `worker_bootstrap.rs` (`update_current_worker`) refuse with `updates disabled in this build`. `update_scheduler.rs` no longer installs the auto-update LaunchAgent and removes any existing one. `skill.rs` no longer advertises `self_update`.
- **Bundled skill only.** `skill.rs` forces the bundled policy and no network fetch; `DEFAULT_PROJECT_SKILL_URL` and `HERDR_MCP_SKILL_URL` are removed from the effective path.
- **Settings survival.** `service_manager/macos.rs` preserves `HERDR_MCP_READONLY`, `HERDR_MCP_WRITE_ROOTS`, `HERDR_MCP_AGENT_ALLOW` and `HERDR_SKILL_NETWORK` across reinstall.
- **No author Edge fallback.** `link/run.rs` and `link/install.rs` refuse to run without `edge.public_origin`; `HERDR_EDGE_URL` must match the configured origin; the built-in author Edge URL is deleted.
- **Remote allowlist.** `mcp.rs` gates every remote/relay/Tailnet/browser/WebChat caller with `terminal_caller_is_remote_or_relay` before dispatch/ledger/admission. Direct tools allowed: `herdr_inspect`, `herdr_since`, `herdr_skill`, `herdr_git` (read-only actions), `herdr_fs_read`, `herdr_fs_list`, `herdr_fs_grep`. Through `herdr_call`, only `herdr_mcp.core.status` and `core.terminals.{list,get,read,send}`. Everything else returns `lockdown_tool_denied` / `not_delivered`. The 18-tool catalog is unchanged.
- **Machine backstop.** `machine_router.rs` refuses every remote `herdr_mcp.machine.*` call (`remote_machine_access_denied`).
- **Worker/identity.** Bootstrap uses fixed Worker name `herdr-edge`, accepts `HERDR_MCP_EDGE_BUNDLE_PATH` regardless of build channel, and retries only transient post-deploy health propagation errors (404/5xx/timeout). `worker update` is disabled; Worker redeploys are manual.
- **No author relays.** `link/ladder.rs` has no embedded relays; `link/daemon.rs` and `link/run.rs` never consume cached relay pools; pairing-via-relay fails closed with no relays.
- **Author URL cleanup.** Author Worker/GitHub/docs/store URLs replaced with this fork's (`herdr-edge.dsshap.workers.dev`, `dsshap/herdr-mcp`, `dsshap.github.io/herdr-mcp`) or removed. `bin/herdr-cloudflare-token` requires `--zone`; `bin/herdr-cloudflare-domain` has no default domain/Worker; wrangler configs target our Worker; relay allowlists/tests use our Worker/example hosts. Historical release/history docs keep provenance text without live author URLs. The TCC broker signing identifier `cc.agentforme.herdr.tcc-broker` is retained because it is not a URL and changing it breaks broker identity.

Edge (`edge/cloudflare/src/oauth-public.ts`):

- **DCR public-client fix.** A client registered with `token_endpoint_auth_method: none` may present the secret returned by `/oauth/register` (or an empty Basic secret) on token exchange; PKCE is still required. Without this, Grok failed with `client_auth_method_mismatch`. Regression test added in `edge/cloudflare/tests/oauth-client-management.test.mjs`.

## Permission profiles

The remote-caller allowlist is selected per installed runtime from `config.json`:

```json
{
  "remote_access": { "profile": "relaxed" }
}
```

- `lockdown` (default, and the fallback when the key is absent, the config is unreadable/corrupt, or a context has no pinned admitted config): the original strict allowlist described below, plus refusal of remote machine-plane calls.
- `relaxed`: skips the lockdown allowlist refusal and the remote machine-plane backstop, restoring upstream remote-caller admission. The global gates still apply: `HERDR_MCP_READONLY`, `HERDR_MCP_WRITE_ROOTS`, receipt-gated terminal relay writes, `terminals.remote_read_allowlist`, and backend capability admission.

`remote_access` is omitted when rendering the default `lockdown` profile, so existing config files and older binaries that use `deny_unknown_fields` are unaffected. Install a runtime that supports this key before adding it to a machine's `config.json`; prodbox should leave it unset (lockdown) while devbox may opt into `relaxed`.

## What Grok can and cannot do

Allowed: read/inspect runtime, read/list/grep files, read-only git (`status`/`diff`/`log`/`identity`), list/get/read core terminals, and send text into an existing core terminal.

Refused (`lockdown_tool_denied`): shell/exec (`herdr_exec*`, `terminal.run/exec/put/keys/kill/rm`), file mutations (`herdr_fs_write/edit/patch/image`), git mutations, agent dispatch/prompt, browser control, WebChat lifecycle, all `herdr_mcp.machine.*`, and any unknown/other `herdr_call` method. Edge-local `herdr_devices` is read-only device listing. `herdr_skill` is allowlisted but currently returns `runtime_capability_unsupported` on `herdr-core`; `herdr_since` is TUI-oriented as well. `herdr_methods` is denied.

## Verification completed

- `herdr_inspect` through Grok returned version 1.7.1, device `devbox`, backend `herdr-core`.
- `herdr_call herdr_mcp.core.terminals.list` returned live pi terminals; `.read` returned pane output; `.send` delivered a prompt (`delivery_state: submitted`, pi replied `PONG` in the `grok-write-test` tab).
- `herdr_exec`, `herdr_fs_write`, and `herdr_mcp.machine.list` all refused with `lockdown_tool_denied`, `delivery_state: not_delivered`.
- Worker connector inspect: `Approval: approved`, `Token exchange: received`, `Token issued: yes`, `MCP initialized: yes`, `First tool call: observed`, `usage_state: used`.
- `herdr-mcp update` and `herdr-mcp worker update` refuse; no auto-update LaunchAgent; service plist preserves values across reinstall.
- Rust clippy/fmt pass; targeted `link::ladder`, `link::run`, `link::relay_manifest` tests pass; Edge TypeScript + OAuth tests pass; 84 targeted Node tests pass.

## Not run

- UDM-Pro blocks for the original author domains/hosts (backstop only; runtime no longer contacts them).
- Full-day outbound traffic capture.
- Stop-Link offline error check.
- Deno relay tests (Deno not installed on this box).
- Some worker pairing-via-relay tests abort during fixture setup with a pre-existing `TestPki` `KeyMismatch` before reaching assertions.

## Day-to-day operations

- **Pause writes:** add `HERDR_MCP_READONLY=1` to the server plist, then `herdr-mcp service stop && herdr-mcp service start` (a plain `restart` does not reload launchd's cached environment).
- **Revoke access:** `herdr-mcp connector revoke conn_i5A0gQGl52TiIlwBrEHpyc --confirm` for Grok; `herdr-mcp device revoke <device-id> --confirm` for a computer; `herdr-mcp link uninstall` removes the outbound Link (candidate only; production Link is managed by service/device lifecycle). Kill switch: disable/delete the Worker in Cloudflare.
- **Rotate secrets:** rotate the Cloudflare token after redeploy; rotate device credentials with `worker credential-repair` or revoke/re-enroll.
- **Updating this build:** read upstream diff, rebase `lockdown`, rebuild `cargo build --release --locked -p herdr-mcp` with `HERDR_MCP_BUILD_COMMIT=$(git rev-parse HEAD)`, rebuild the Edge bundle with `npx wrangler@4.131.1 deploy --dry-run --outdir ...`, upload the Worker intentionally (runtime `worker update` is disabled), reinstall the generation, and rerun the checklist.
- **Second machine (prod):** use the same patches/config; enroll from dev with `herdr-mcp worker pair` then `herdr-mcp worker connect "<pairing-address>"` (or `worker enroll --on <machine>` from the enrolled dev instance), rename with `herdr-mcp device rename prodbox`, and always name the target box when asking Grok. Never add either box as an SSH machine in the other's Herdr app.

## Go-live checklist

- [x] No `dev.herdr-mcp.auto-update` job in `launchctl list`.
- [x] `herdr-mcp update` and `herdr-mcp worker update` refuse.
- [x] `edge.public_origin` is our Worker; `link status` shows only `wss://herdr-edge.dsshap.workers.dev/ws`; no env/link_upstream override.
- [x] Grok connector active; device list shows only `devbox`.
- [x] Shell, file write, and machine calls refused; pi read and send work.
- [x] Service reinstall preserves settings; `HERDR_MCP_READONLY` off, `HERDR_SKILL_NETWORK=0` retained (redundant once skill fetch code is removed).
- [ ] Router backstop blocks original author domains/hosts.
- [ ] Outbound traffic watch shows only our Worker.
- [ ] Stop Link confirms Grok gets a workstation-offline error.
