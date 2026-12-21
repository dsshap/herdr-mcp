# Add a second machine to the existing `herdr-edge` Worker

Runbook for an agent setting up a new workstation (for example `prodbox`) against the **existing** Cloudflare Worker `herdr-edge` (`https://herdr-edge.dsshap.workers.dev`). Do **not** create or bootstrap a Worker on the new machine. This assumes a macOS machine with the same lockdown fork (`dsshap/herdr-mcp`, branch `lockdown`).

## What you need before starting

- The lockdown fork checked out on the new machine at the **same commit as devbox** (`git rev-parse HEAD` on devbox is currently `82cdac3b`; if devbox has advanced, use that commit):
  ```bash
  git clone https://github.com/dsshap/herdr-mcp.git ~/Projects/herdr-mcp
  cd ~/Projects/herdr-mcp
  git checkout lockdown
  git rev-parse HEAD   # must match devbox
  ```
- A shell that is **not** a managed `herdr_exec` session (service install/start/restart are lifecycle mutations; run them from an independent terminal/Terminal.app shell).
- Herdr Core installed and running on the new machine, with `herdr-core` on `PATH` and its socket at `~/.local/state/herdr-core/default/default.sock`:
  ```bash
  ~/.local/bin/herdr-core --version
  hc ls
  ```
  If `herdr-core`/Herdr App is not installed yet, install it and start it before continuing.
- Rust toolchain `1.97.1` (pinned by `rust-toolchain.toml`). If missing:
  ```bash
  brew install rustup
  export PATH="/opt/homebrew/opt/rustup/bin:$HOME/.cargo/bin:$PATH"
  rustup default 1.97.1
  ```
- No Cloudflare login, API token, or Worker deploy is needed on the new machine. Pairing is authorized by the already-enrolled devbox through the Worker.
- Do **not** run `worker bootstrap`, `worker update`, or `herdr-mcp update` on this machine.

## 1. Write the lockdown config before first start

```bash
mkdir -p ~/.config/herdr-mcp
cat > ~/.config/herdr-mcp/config.json <<'EOF'
{
  "runtime": { "backend": "herdr-core" },
  "update": { "check": false, "channel": "stable" },
  "agent_skill": { "targets": [] },
  "tailnet": { "enabled": false }
}
EOF
chmod 600 ~/.config/herdr-mcp/config.json
```

Leave `edge.public_origin` and `edge.device_id` out for now; `worker connect` will write them after the pairing is consumed. Do not add `edge.link_upstream_origin`.

## 2. Build the same lockdown binary

On the new machine, from the checkout:

```bash
cd ~/Projects/herdr-mcp
export PATH="/opt/homebrew/opt/rustup/bin:$HOME/.cargo/bin:$PATH"
HERDR_MCP_BUILD_COMMIT="$(git rev-parse HEAD)" cargo build --release --locked -p herdr-mcp
```

Use the release profile (not `release-fast`). The build must be from the same commit as devbox.

## 3. Install the managed service

From the same independent shell:

```bash
cd ~/Projects/herdr-mcp
./target/release/herdr-mcp service install
```

This installs a managed runtime generation and the `~/.local/bin/herdr-mcp` symlink pointing at `~/.config/herdr-mcp/runtime/current/herdr-mcp`, creates `dev.herdr-mcp.server`, and starts it.

Add the lockdown service environment (`HERDR_SKILL_NETWORK=0`; leave `HERDR_MCP_READONLY` off for the send test, or add it temporarily as `1` if you want a read-only watch period first):

```bash
PL="$HOME/Library/LaunchAgents/dev.herdr-mcp.server.plist"
/usr/libexec/PlistBuddy -c "Add :EnvironmentVariables:HERDR_SKILL_NETWORK string 0" "$PL" \
  || /usr/libexec/PlistBuddy -c "Set :EnvironmentVariables:HERDR_SKILL_NETWORK 0" "$PL"
# optional read-only watch:
# /usr/libexec/PlistBuddy -c "Add :EnvironmentVariables:HERDR_MCP_READONLY string 1" "$PL" \
#   || /usr/libexec/PlistBuddy -c "Set :EnvironmentVariables:HERDR_MCP_READONLY 1" "$PL"

export PATH="$HOME/.local/bin:$PATH"
herdr-mcp service stop
herdr-mcp service start
```

Use `stop` then `start` (or `service install` after editing), not `service restart`: launchd caches the job environment until the job is reloaded.

Verify the service is up before pairing:

```bash
herdr-mcp service status   # expect "ok": true, "healthy": true, "loaded": true
```

## 4. Pair the new machine from devbox

On **devbox** (already enrolled), create a single-use pairing for the new machine:

```bash
herdr-mcp worker pair --name prodbox --ttl-seconds 600
```

It prints a pairing address and a six-digit code. The code is single-use, short-lived, and must be entered interactively on the new machine; never put it on a command line, in environment variables, or in chat/logs.

On the **new machine**, enroll using that pairing address:

```bash
export PATH="$HOME/.local/bin:$PATH"
herdr-mcp worker connect "<PAIRING_ADDRESS>"
```

Enter the six-digit code when prompted. (Automation alternative: `herdr-mcp worker connect --pairing-stdin`, passing the address and code only over stdin. From devbox, `herdr-mcp worker enroll --on <machine>` can automate this over `hc` when the new machine is already a saved/online `hc` machine; it still uses the same pairing flow.)

Expected result: `worker_connect` reports `ok: true`, a new `device_id` (`dev_...`), `edge_origin: https://herdr-edge.dsshap.workers.dev`, `link_ready: true`, `service_ready: true`, and `secret_printed: false`.

Rename the device if `worker pair --name prodbox` did not already do it:

```bash
herdr-mcp device rename prodbox
```

## 5. Verification checklist

Run these on the **new machine** (and where noted, on devbox):

- [ ] Runtime identity is the installed managed build, not the checkout:
  ```bash
  readlink ~/.local/bin/herdr-mcp
  readlink ~/.config/herdr-mcp/runtime/current
  herdr-mcp --version
  ```
  Expect `herdr-mcp --version` → `1.7.1`, contract epoch 7 / 18 tools; symlinks resolve into `~/.config/herdr-mcp/runtime/...`.

- [ ] Config contains our Worker and a new device id, with lockdown settings intact:
  ```bash
  cat ~/.config/herdr-mcp/config.json
  ```
  Expect `edge.public_origin = "https://herdr-edge.dsshap.workers.dev"`, a `dev_...` `edge.device_id` distinct from devbox's, `update.check: false`, `runtime.backend: "herdr-core"`, `agent_skill.targets: []`; no `edge.link_upstream_origin`.

- [ ] Service is healthy and running the new generation:
  ```bash
  herdr-mcp service status
  ```
  Expect `ok: true`, `healthy: true`, `loaded: true`, `generation: rust-...`.

- [ ] Only our Worker origin is used and the Link is operational:
  ```bash
  herdr-mcp link status
  cat ~/.config/herdr-mcp/link-transport-telemetry.json
  ```
  Expect `operational_ready: true`, `edge_public_origin: "https://herdr-edge.dsshap.workers.dev"`, one loaded `dev.herdr-mcp.link-prod` agent with `edge_url: wss://herdr-edge.dsshap.workers.dev/ws`, and telemetry `transport_state: "online"`.

- [ ] No auto-update job, and update commands refuse:
  ```bash
  launchctl list | awk '$3 ~ /herdr/ {print $1,$2,$3}'
  herdr-mcp update
  herdr-mcp worker update
  ```
  Expect only `dev.herdr-mcp.server` and `dev.herdr-mcp.link-prod` (no `dev.herdr-mcp.auto-update`), and both update commands refuse with `updates disabled in this build`.

- [ ] Device registry from devbox shows both machines:
  ```bash
  # on devbox (or the new machine)
  herdr-mcp device list
  ```
  Expect `devbox` and `prodbox` (or chosen name), distinct `dev_...` ids, both `online`, health `ok`.

- [ ] Worker reachability from the new machine:
  ```bash
  curl -sS https://herdr-edge.dsshap.workers.dev/health
  ```
  Expect HTTP 200 JSON with `"service":"herdr-edge"`, `"edgeVersion":"1.7.1"`, `"contractEpoch":9`, `"runtimeContractEpoch"`/`"currentRuntimeContractEpoch"` compatible with runtime epoch 7.

- [ ] Service plist keeps `HERDR_SKILL_NETWORK=0` across reinstall:
  ```bash
  herdr-mcp service install >/dev/null
  herdr-mcp service stop && herdr-mcp service start
  plutil -p ~/Library/LaunchAgents/dev.herdr-mcp.server.plist | grep -E 'HERDR_MCP_READONLY|HERDR_SKILL_NETWORK'
  ```
  Expect `HERDR_SKILL_NETWORK => "0"` and no `HERDR_MCP_READONLY` (unless you intentionally added it).

- [ ] No author URLs in the deployed runtime config/plist/service messages; `herdr_skill` is bundled-only (it may return `runtime_capability_unsupported` under `herdr-core`).

## 6. End-to-end verification through the existing Grok connector

No new Grok connector or OAuth approval is needed; the `herdr` connector on the Worker is shared. Open a **new Grok chat** and always name the target machine (`prodbox`) explicitly — never rely on a default device.

1. **Device routing / inspect:**
   > On prodbox, call `herdr_inspect` and report the device, server version, and runtime backend.

   Expected: device `prodbox` (its `dev_...` id), version `1.7.1`, backend `herdr-core`.

2. **List terminals:**
   > On prodbox, call `herdr_call` with method `herdr_mcp.core.terminals.list` and params `{}`.

   Expected: prodbox's Herdr Core terminals (not devbox's).

3. **Read a pane:**
   > On prodbox, call `herdr_call` with method `herdr_mcp.core.terminals.read` and params `{"terminal":"<address>","lines":20}`.

   Expected: content from a prodbox terminal.

4. **Lockdown refusals:**
   > On prodbox, call `herdr_exec` with command `echo hi`.
   > On prodbox, call `herdr_fs_write` with path `/tmp/grok-write-blocked.txt`, content `hi`, overwrite `true`.
   > On prodbox, call `herdr_call` with method `herdr_mcp.machine.list` and params `{}`.

   Expected for all three: `code: lockdown_tool_denied`, `delivery_state: not_delivered`.

5. **Send test (only if `HERDR_MCP_READONLY` is off):** create a dedicated visible pi tab named `grok-write-test` in the new machine's Herdr app, find its terminal address with `hc ls` (e.g. `tN`), then ask:
   > On prodbox, call `herdr_call` with method `herdr_mcp.core.terminals.send` and params `{"terminal":"tN","text":"Reply with exactly PONG and do not call any tools."}`. Then read `tN` with `herdr_mcp.core.terminals.read`.

   Expected: send `ok: true`, `delivery_state: submitted`, `started: true`; the tab replies `PONG`; the read shows it.

6. **Cross-box isolation check:** confirm Grok's calls for devbox still show devbox's terminals/device and prodbox calls show prodbox's; the two machines do not see each other's terminals. Do not add either box as an SSH machine in the other's Herdr app. If a request omits the device and is ambiguous, it should be refused rather than silently routed.

## 7. Rollback / removal

- Remove this machine from the fleet: on either box, `herdr-mcp device revoke <prod-device-id> --confirm` (leaves devbox running).
- Local off-switch: `herdr-mcp link uninstall` only manages the candidate Link; for the production Link, use the managed service/device lifecycle or disable the Worker in Cloudflare as the kill switch.
- Do not rebuild a binary as rollback; rollback switches between installed runtime generations via `herdr-mcp service rollback` if a previous generation is retained.

## Troubleshooting

- `worker connect` fails with `link_auth_failed` / `pairing` errors: pairing code is single-use and expires in up to 10 minutes; create a new pairing on devbox with `herdr-mcp worker pair --name prodbox`.
- Service healthy but Link offline: run `herdr-mcp service stop && herdr-mcp service start` after plist env edits; verify clock/DNS reachability to `https://herdr-edge.dsshap.workers.dev/health`; check `~/.config/herdr-mcp/link-prod.launchd.err.log`.
- `herdr-mcp link status` shows `operational_ready: false` and config lacks `edge.public_origin`: re-run `worker connect` with a fresh pairing; do not hand-edit `device_id` or copy devbox's credentials.
- Never run `worker bootstrap` on the second machine; the Worker already has a fleet and bootstrap will fail closed as `ExistingFleet`.
