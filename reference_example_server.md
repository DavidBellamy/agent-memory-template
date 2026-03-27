---
name: Staging server access
description: Example server reference -- replace with your own infrastructure details
type: reference
---

This is an example reference file for documenting server or cluster access. Replace it with your own, or delete it.

## Staging Server
- **Host**: `staging.example.com`
- **SSH**: `ssh deploy@staging.example.com` (key: `~/.ssh/staging_rsa`)
- **App directory**: `/opt/acme-dashboard/`
- **Logs**: `/var/log/acme/`
- **Deploy**: `git push origin main` triggers CI/CD

## Production
- **Host**: Managed via AWS ECS (no direct SSH)
- **Logs**: CloudWatch log group `/ecs/acme-dashboard`
- **Deploy**: Tag a release on GitHub, CI handles the rest
