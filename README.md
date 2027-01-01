# Pi Coding Agent in Docker

My personal configuration for running [Pi Agent](https://github.com/earendil-works/pi) inside a Docker container on my Linux machine.

This setup provides a degree of isolation while sharing Pi's configuration, project files, host Node.js global modules, and local services. This is not a completely isolated sandbox.

What this setup provides:
- Workspace isolation: Pi starts in the mounted project directory. Other host directories and files are not explicitly exposed through the workspace mount, reducing accidental access and removal to unrelated personal files.
- File-level protection: Selected Pi configuration files, including auth.json and AGENTS.md, are mounted read-only. Pi can read them but cannot modify or delete them through their mount points.
- Shared Pi configuration: Extensions, skills, prompts, themes, settings, and model definitions remain synchronised between the container and the regular host installation.
- Local service access: Host networking allows Pi to communicate with locally running services such as Ollama and LM Studio.

**Disclaimer**: This is my personal configuration, not a universal security recommendation. It reflects my own convenience and security tradeoffs. Feel free to adapt it to your needs.

## Requirements

- Docker
- Linux
- Bash
- NVM with Node.js v24.22.0 installed on the host

## 1. Build the image

```bash
docker build -t pi-sandbox -f pi_sandbox_dockerfile . --no-cache
```

The Dockerfile installs Node.js 24 and Pi Coding Agent.

### Choose an entrypoint

The Dockerfile provides two options. Option 1 is more straight-forward, but I like the option to inspect files and run commands before starting Pi, so I personally use Option 2. Uncomment the one you want and keep the other commented out:

```dockerfile
# Option 1: Start Pi automatically.
# ENTRYPOINT ["pi"]

# Option 2: Start Bash and launch Pi manually.
ENTRYPOINT ["/bin/bash"]
```

## 2. Install the launcher

Make the script executable:

```bash
chmod +x pi-sandbox
```

Optionally install it in `~/.local/bin`:

```bash
mkdir -p "$HOME/.local/bin"
cp pi-sandbox "$HOME/.local/bin/"
```

Ensure `~/.local/bin` is in your `PATH`.

## 3. Run

Navigate to the project directory:

```bash
cd /path/to/your/project
pi-sandbox
```

With the default Bash entrypoint, start Pi manually:

```bash
pi
```

Exit the container with `exit` or Ctrl+D.

## Volume mounts

| Host path | Access | Purpose |
|---|---|---|
| `~/.pi/agent` | Read-write | Shared Pi configuration |
| `~/.pi/agent/auth.json` | Read-only | API credentials |
| `~/.pi/agent/AGENTS.md` | Read-only | Global instructions |
| `~/.npm` | Read-write | npm cache |
| `~/.nvm/versions/node/v24.22.0/lib/node_modules` | Read-write | Host global Node.js modules |
| Current project directory | Read-write | Project files |

The read-only file mounts override the corresponding files in the writable Pi configuration mount.

## Security considerations

This configuration provides some filesystem isolation, but it is not a complete security sandbox.

- **Credentials:** Pi can read `auth.json`, but cannot modify it through the read-only mount. Read-only does not prevent credential disclosure.
- **Extensions:** Changes to `~/.pi/agent/extensions/` are shared with the host. Extensions installed or modified in the container may execute when regular Pi loads them. Review them before use.
- **Project files:** Pi has read-write access to the mounted project directory.
- **Networking:** `--network host` allows access to host services such as LM Studio (`localhost:1234`) and Ollama (`localhost:11434`), but reduces network isolation.
- **Node.js modules:** Host global npm modules are mounted read-write. Container processes can modify them. Native modules may have compatibility issues between host and container environments.

These are intentional tradeoffs in my configuration.

## Customisation

To protect another existing configuration file, such as `SYSTEM.md`, add a read-only mount to the `docker run` command:

```bash
-v "$P/SYSTEM.md:$P/SYSTEM.md:ro" \
```

Only add the mount if the file exists on the host. These more specific mounts override the permissions of the parent directory mount.
