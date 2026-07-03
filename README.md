# Sample Dockerfiles for Misconfig Detection

Each file here is standalone and focused on one or two misconfig patterns, meant to be
dropped into different repos to test Semgrep's Dockerfile/Compose misconfig rules in isolation.

| File | Misconfig focus |
|---|---|
| `Dockerfile.root-user` | Container runs as root (no `USER` instruction) |
| `Dockerfile.latest-tag` | Unpinned/mutable base image tag (`:latest`) |
| `Dockerfile.hardcoded-secrets` | Secrets baked into image via `ENV`/`ARG` |
| `Dockerfile.add-remote-url` | `ADD` from remote URL, curl-pipe-to-shell at build time |
| `Dockerfile.no-healthcheck-permissive` | Missing `HEALTHCHECK`, `chmod 777`, hardcoded root password |
| `docker-compose.privileged.yml` | `privileged: true`, Docker socket mount, `SYS_ADMIN` capability |
| `docker-compose.exposed-ports.yml` | Services bound to `0.0.0.0`, plaintext DB credentials |

Suggested scan:

```bash
semgrep scan --config "p/dockerfile" .
```
