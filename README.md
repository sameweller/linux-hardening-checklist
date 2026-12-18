# Linux Server Hardening Checklist

A practical checklist for securing a fresh Linux server before it goes into production. Work through it top to bottom, then re-check it after every major change.

## Accounts and access

- [ ] Create a non-root admin user and disable direct root login over SSH
- [ ] Use SSH keys only, disable password authentication
- [ ] Change the default SSH port only as noise reduction, never as your main defence
- [ ] Remove or lock unused user accounts
- [ ] Require sudo for admin tasks and review who is in the sudo group

## Updates and packages

- [ ] Apply all security updates on first boot
- [ ] Enable automatic security updates
- [ ] Remove packages and services you do not need
- [ ] Check listening ports with `ss -tulpn` and close anything unexpected

## Firewall and network

- [ ] Default deny incoming traffic, allow only the ports you serve
- [ ] Rate limit SSH and consider fail2ban for repeated login attempts
- [ ] Restrict admin panels and databases to trusted IPs or a VPN
- [ ] Disable unused network services and IPv6 if you do not use it

## Web and TLS

- [ ] Serve everything over HTTPS with a valid certificate and automatic renewal
- [ ] Redirect HTTP to HTTPS and enable HSTS where it fits
- [ ] Hide server version banners where practical
- [ ] Keep web root files owned by the right user with least-privilege permissions

## Logging and monitoring

- [ ] Make sure auth logs and web logs are being written and rotated
- [ ] Review failed login attempts regularly
- [ ] Set up alerts for disk full, service down and unusual CPU or network use
- [ ] Keep system time synced so logs line up across machines

## Backups and recovery

- [ ] Automated backups stored off the server
- [ ] Test a restore, a backup you have never restored is a hope, not a backup
- [ ] Document how to rebuild the server from scratch

## Ongoing habits

- [ ] Review user accounts and SSH keys every month
- [ ] Patch on a schedule, not only when something breaks
- [ ] After any incident, write down what happened and what changed

Security is a habit, not a one-time setup. Small checks done regularly beat a perfect setup that is never reviewed again.

## Quick verification commands

Run these after hardening to confirm the settings actually took effect:

- `ss -tulpn` shows only the ports you intend to serve
- `sudo sshd -T | grep -E 'passwordauthentication|permitrootlogin'` confirms key-only SSH and no direct root login
- `sudo ufw status verbose` or your firewall equivalent shows default deny incoming
- `systemctl list-timers` confirms automatic updates and backups are scheduled
- `lastb | head` shows recent failed login attempts worth reviewing
