# UI Operations

## Request Path

Browser -> UI nginx -> KIO1 API -> external Ollama or selected agent. Nginx preserves `/api/` paths and query strings and forwards request bodies, authorization headers, and upstream error status codes. Only KIO1 makes dispatch decisions. UI settings contain model name, capability catalog, and whether dispatch is configured, never credentials.

Nginx uses Docker's embedded DNS resolver. Settings are loaded once per page load, matching the old rendered-page behavior. Restart KIO1 after prompt/catalog changes and reload UI. A settings error does not enable dispatch. A UI `/health` response alone is not backend readiness.

## Three-Terminal Deployment

1. Dummy terminal: `make build run` in the dummy-kios checkout.
2. KIO1 terminal: `make prepare build`, verify external Ollama, then `make run AGENT_CONFIG=agents.json` using a local registry copied from its example.
3. UI terminal: `make build run`, then open `http://127.0.0.1:5000`.

Use one shared network and build each project independently. Detached `make up` targets keep containers running after logout, provided Docker and external Ollama remain running. SSH tunnels expose only loopback browser access; retain host firewall restrictions on Ollama.

## Server Deployment

1. **Prepare the server.** SSH in (`ssh server` if you have that alias, otherwise `ssh LOGIN@SERVER`). You need Git, Make, and a running Docker daemon that your login can use. If the UI is not already checked out, run `git clone git@github.com:ai4sweng/kio1.ui.git` with a GitHub credential that can read the repository, then `cd kio1.ui`.
2. **Start the backend.** Follow the KIO1 deployment instructions and verify its Ollama connection. Start dummy-kios only if your KIO1 agent registry uses it. By default, KIO1 must be reachable as `kio1:5000` from containers on `kio1-network`. The UI target creates that Docker network if missing, but does not start KIO1 or attach it to the network.
3. **Build, start, and verify.** From the UI checkout on the server:

   ```bash
   make server-build && make server-run
   make status
   curl -fsS http://127.0.0.1:5000/health
   curl -fsS http://127.0.0.1:5000/api/settings
   ```

   `/health` should return `ok`; `/api/settings` should return KIO1 settings as JSON. If the first check passes and the second fails, troubleshoot the backend or proxy connection rather than the UI port. `make server-run` is an alias for `make up`: it starts `kio-ui` detached with `--restart unless-stopped`, so it keeps running after logout.
4. **Open the UI from your laptop.** Keep this command running in a local terminal and open [http://127.0.0.1:5000](http://127.0.0.1:5000):

   ```bash
   ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:5000:127.0.0.1:5000 LOGIN@SERVER
   ```

   Closing SSH closes the tunnel, not the container. Do not publish the single-operator UI directly to the internet; use SSH forwarding or an authenticated reverse proxy.

### Override Ports or Backend Address

If the server's port `5000` is occupied, start the UI with `make server-run UI_PORT=5001` and use `5001` in the server-side checks and as the **destination** port of the SSH tunnel. If only the laptop port is occupied, change the **first** port in `-L` and the browser URL, leaving the server port unchanged.

If KIO1 uses a different Docker network or address, pass `KIO_NETWORK` and/or `KIO1_API_URL` to `make server-run`. The API URL must be a trusted HTTP(S) base URL reachable from the UI container, without a path or trailing slash. Reuse these overrides whenever you recreate the UI container.

### Update or Stop

Use `make logs` to follow logs and `make status` to see the container state. Use `make stop` to stop it and `docker start kio-ui` to resume the same container.

After updating the checkout, build the new image before stopping the old container. With no existing `kio-ui-previous` container, run:

```bash
make server-build &&
  make stop &&
  docker rename kio-ui kio-ui-previous &&
  make server-run
```

Repeat both HTTP checks. Once verified, remove the stopped backup with `docker rm kio-ui-previous`. If you need to roll back, remove the replacement with `make down` (if it exists), then run `docker rename kio-ui-previous kio-ui && docker start kio-ui`. If an older container reports `Permission denied` on the Nginx template, rebuild and recreate it; restarting alone still uses the old image.

## Troubleshooting

- UI unavailable: inspect `make logs` and `make status`; verify the published port.
- Settings/proxy 502: check `kio1` network membership, DNS alias, and API startup logs. Model preload completes before the API binds. Reload when recovered.
- Settings invalid: verify `GET /api/settings` comes from the expected KIO1 API, not an old combined deployment.
- Workflow controls absent: configure a trusted registry in KIO1 and reload UI.
- Upload rejected: preserve nginx's 2 GiB limit and KIO1's category and filename validation. Storage remains in KIO1.
- Long request timeout: compare nginx's one-hour timeout against configured model/workflow limits before changing either.
- Remote reverse proxy: change its upstream to UI's loopback published port, not KIO1's private API container.
