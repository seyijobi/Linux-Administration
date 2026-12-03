# Linux Administration

Ubuntu server administration, container management and backup recovery practice.

## Completed work
- Configured a non-root administrative account and hardened SSH authentication.
- Installed Docker and verified a hello-world container.
- Installed Portainer and accessed its management interface.
- Deployed Authentik and verified service readiness and TOTP authentication.
- Configured Restic with object storage and verified a backup restoration.

## Diagnostic reference
Run on an authorised Ubuntu host:

```bash
free -h
df -h
docker ps
docker compose ps
```

These show memory, filesystem usage, running containers and Compose service status respectively. Run the last command from the relevant Compose project directory.

## Evidence status
The restore test was recorded as successful. Detailed logs and redacted screenshots have not yet been attached. Credentials and server identifiers are excluded.
