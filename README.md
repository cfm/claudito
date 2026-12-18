# Claudito

This project is a container for running [Claude Code](https://docs.claude.com/claude-code) in a sandbox, so it can't access your data outside of your working directory, your SSH keys, or anything else.

(Claudito, as in Little Claude, because it's Claude playing in a sandbox... get it?)

## Prerequisites

- [Podman](https://podman.io/docs/installation) 4.3 or later, running rootless (on macOS/Windows, a running `podman machine`)
- A [Claude Code account](https://claude.ai/) with API access

## Quick Start

Install claudito:

```bash
curl -sSL https://raw.githubusercontent.com/micahflee/claudito/main/claudito -o /usr/local/bin/claudito && \
chmod +x /usr/local/bin/claudito
```

Change to your project's folder and run claudito:

```bash
claudito
```

That's it! The first run will automatically pull the container image and start Claude Code in your current directory.

## Usage

### Basic Usage

Run claudito in your current directory:

```bash
claudito
```

### Passing Arguments

Pass any arguments directly to Claude Code:

```bash
claudito --help
claudito --version
```

### Mounting Additional Volumes

By default, claudito mounts your current working directory to `/src` in the container. If you need to access additional directories, you can mount them using the `--volume` (or `-V`) flag:

```bash
# Mount a single additional directory
claudito --volume /path/on/host:/path/in/container

# Mount multiple directories
claudito --volume /data:/data --volume /config:/etc/myapp

# Mount with read-only access
claudito --volume /readonly/data:/data:ro

# Combine with Claude Code arguments
claudito --volume /extra/data:/data -- --help
```

**Note:** The `--volume` flag is a claudito option and must come before any Claude Code arguments. Use `--` to explicitly separate claudito options from Claude Code arguments if needed.

## File Ownership

Claudito runs the container with `--userns=keep-id:uid=1000,gid=1000`, which maps your host user to the `claudito` user (UID/GID 1000) inside the container. Files Claude creates in your working directory are owned by you on the host, whatever your host UID is.

## Authentication

Claude Code requires authentication with your Anthropic API key. On first run, Claude Code will guide you through the authentication process.

Before each session, claudito shows which Claude account is signed in (email, organization and plan) and asks you to confirm it. Answer `y` (or press Enter) to continue, `n` to quit, or `l` to log out so Claude Code asks you to sign in again. Pass `--yes` (or `-y`) to skip the prompt. Claudito also skips it when stdin isn't a terminal or when no account is signed in.

Your credentials are stored in a Podman named volume (`claudito-home`) that persists across container runs. This is completely separate from any Claude Code installation you may have on your host system.
