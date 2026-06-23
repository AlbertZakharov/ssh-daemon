# SSH Tunnel Daemon

A lightweight Docker container (Alpine-based) that establishes and maintains one or more SSH tunnels configured entirely via environment variables.

## How It Works

On startup, the container runs `ssh-tunnel-connector.sh`, which:

1. Reads environment variables to discover tunnel configurations.
2. Launches each tunnel as a background `ssh` process with local port forwarding (`-L`).
3. Verifies every tunnel process is alive before handing off to `tail -f /dev/null` to keep the container running.

If any tunnel fails to start within 10 seconds, the script prints the SSH debug log and exits with a non-zero code (so Docker/Kubernetes can restart the container).

## Environment Variables

Each tunnel is configured by a group of numbered variables. Use the suffix `0`, `1`, `2`, … for multiple tunnels.

| Variable | Description |
|---|---|
| `SSH_KEY_NAME<N>` | Filename of the SSH private key inside `/ssh-keys/` |
| `TUNNEL_USER<N>` | SSH user on the remote host |
| `TUNNEL_IP<N>` | IP address (or hostname) of the remote SSH server |
| `LOCAL_PORT<N>` | Local port to bind inside the container |
| `REMOTE_PORT<N>` | Port on the target host to forward traffic to |
| `URL_FOR_TUNNEL<N>` | Target hostname/IP reachable from the remote SSH server |

> **Single tunnel shortcut** — you may omit the numeric suffix (`SSH_KEY_NAME`, `TUNNEL_USER`, …) and the script will automatically treat them as tunnel `0`.

## SSH Keys

Mount a directory containing your private key files into `/ssh-keys/` inside the container. The key filenames must match the values set in `SSH_KEY_NAME<N>`.

```
/ssh-keys/
  my-key.pem
  another-key.pem
```

## Usage Examples

### Single tunnel

```bash
docker run -d \
  -v /path/to/keys:/ssh-keys \
  -e SSH_KEY_NAME=my-key.pem \
  -e TUNNEL_USER=ubuntu \
  -e TUNNEL_IP=203.0.113.10 \
  -e LOCAL_PORT=5432 \
  -e URL_FOR_TUNNEL=internal-db.example.com \
  -e REMOTE_PORT=5432 \
  ghcr.io/you/ssh-daemon
```

This opens `localhost:5432` inside the container, forwarding to `internal-db.example.com:5432` via the remote SSH server.

### Multiple tunnels

```bash
docker run -d \
  -v /path/to/keys:/ssh-keys \
  -e SSH_KEY_NAME0=key-prod.pem \
  -e TUNNEL_USER0=ubuntu \
  -e TUNNEL_IP0=203.0.113.10 \
  -e LOCAL_PORT0=5432 \
  -e URL_FOR_TUNNEL0=prod-db.internal \
  -e REMOTE_PORT0=5432 \
  \
  -e SSH_KEY_NAME1=key-staging.pem \
  -e TUNNEL_USER1=ec2-user \
  -e TUNNEL_IP1=203.0.113.20 \
  -e LOCAL_PORT1=6379 \
  -e URL_FOR_TUNNEL1=staging-redis.internal \
  -e REMOTE_PORT1=6379 \
  ghcr.io/you/ssh-daemon
```

### Docker Compose example

```yaml
services:
  ssh-tunnels:
    image: ghcr.io/you/ssh-daemon
    volumes:
      - ./ssh-keys:/ssh-keys
    environment:
      # Tunnel 0 — PostgreSQL
      SSH_KEY_NAME0: key-prod.pem
      TUNNEL_USER0: ubuntu
      TUNNEL_IP0: 203.0.113.10
      LOCAL_PORT0: 5432
      URL_FOR_TUNNEL0: prod-db.internal
      REMOTE_PORT0: 5432

      # Tunnel 1 — Redis
      SSH_KEY_NAME1: key-staging.pem
      TUNNEL_USER1: ec2-user
      TUNNEL_IP1: 203.0.113.20
      LOCAL_PORT1: 6379
      URL_FOR_TUNNEL1: staging-redis.internal
      REMOTE_PORT1: 6379
    restart: unless-stopped
```

## Building Locally

```bash
docker build -t ssh-daemon .
```

## Logs

Each tunnel writes its SSH verbose output (`-vvv`) to `ssh-tunnel-<N>.log` in the working directory. These logs are also printed to stderr if a tunnel fails to start.

## Notes

- `StrictHostKeyChecking` is disabled — suitable for dynamic infrastructure. Add known host fingerprints to a `known_hosts` file and mount it if you need stricter security.
- The container uses `ServerAliveInterval=30` and `ServerAliveCountMax=5`, so a dead connection is detected within ~2.5 minutes and the container will exit (allowing a restart policy to reconnect).
