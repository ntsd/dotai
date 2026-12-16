# DotAI Infrastructure Troubleshooting

## Systemd Services

### Services not starting

```bash
# Check status
sudo systemctl status agentsview

# Check logs
sudo journalctl -u agentsview -f
```

**Fix:** Ensure the env file exists and has correct paths:
- `~/agentsview.env`

Verify systemd units point to the correct paths:
```bash
cat /etc/systemd/system/agentsview.service | grep ExecStart
```

### Service won't start after reboot

```bash
sudo systemctl daemon-reload
make systemd-link
make systemd-enable
```

### PATH not set in systemd

Services source `.bashrc`. If custom binaries are needed:

```bash
# In agentsview.env or .bashrc
export PATH="$PATH:/path/to/bin"
```

### AgentsView not starting or unreachable

```bash
# Check status
sudo systemctl status agentsview

# Check logs
sudo journalctl -u agentsview -f
```

**Fix:** Ensure the env file exists (it is optional but read if present):
- `~/agentsview.env`

The unit exits 127 when the `agentsview` binary is not found after sourcing `.bashrc`:
```bash
# Verify the binary resolves in a login shell
/bin/bash -lc 'command -v agentsview'
```

Verify the systemd unit points to the correct path:
```bash
cat /etc/systemd/system/agentsview.service | grep ExecStart
```

The service binds to `127.0.0.1:8080` and is exposed via nginx (`agentsview.pi.ntsd.dev`, public origin https://pi.ntsd.dev:10002). If the UI is unreachable, check the nginx config is linked (`make nginx-link-agentsview`) and reload nginx.


## GPU Issues (vLLM)

### vLLM not finding GPU

```bash
nvidia-smi
docker ps | grep vllm
```

### OOM errors

Reduce context window or batch size in `vllm/*/docker-compose.yml`.

### Docker port conflicts

```bash
# Check if port 8000 is in use
ss -tlnp | grep 8000

# Modify docker-compose.yml to use a different port
# Then update config.yaml base_url
```
