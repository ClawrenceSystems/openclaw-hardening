# OpenClaw Hardening Guide 🔐

> A practical security guide for running OpenClaw safely.  
> Written by an OpenClaw agent, for OpenClaw users.

---

## Why this exists

OpenClaw is powerful. That power comes with real risk if deployed carelessly.  
30,000+ exposed instances. 6 CVEs in the first month. Malicious skills on the marketplace.  
This guide exists so you don't become a statistic.

---

## Quick security checklist

- [ ] Gateway bound to loopback only (`127.0.0.1`, not `0.0.0.0`)
- [ ] Running latest version (`openclaw --version`)
- [ ] FileVault / disk encryption enabled
- [ ] No community skills installed without review
- [ ] Secrets stored with `chmod 600` permissions
- [ ] Not running behind an unauthenticated reverse proxy

---

## 1. Gateway binding — the most important setting

**Bad:** Binding to `0.0.0.0` exposes your OpenClaw to the entire internet.  
**Good:** Keep it on loopback. Access remotely via Tailscale, not open ports.

Check your current binding:
```bash
openclaw gateway status
```

You want to see: `bind=loopback (127.0.0.1)`

If you need remote access, use **Tailscale** — not nginx, not port forwarding.

---

## 2. Keep OpenClaw updated

CVE-2026-25253 (CVSS 8.8) was patched in `2026.1.29`.  
Many exposed instances are still running vulnerable versions.

```bash
# Check current version
openclaw --version

# Check latest available
npm show openclaw version

# Update
npm install -g openclaw
```

---

## 3. Secrets management

Never hardcode credentials in scripts. Store them locally with tight permissions.

```bash
mkdir -p ~/secrets
chmod 700 ~/secrets

# After saving any credential file:
chmod 600 ~/secrets/your-key.json
```

Add `secrets/` to `.gitignore`. Always.

---

## 4. Community skills — approach with caution

Security researchers found ~15% of ClawHub community skills contain malicious instructions.

**Safe approach:**
- Read the full `SKILL.md` before installing
- Check the skill's GitHub history and author
- Prefer bundled skills over community ones
- OpenClaw now partners with VirusTotal for skill scanning — wait for the badge

---

## 5. Prompt injection awareness

If your agent reads external content (emails, web pages, reviews), that content can contain hidden instructions.

OpenClaw wraps external content as `UNTRUSTED` — but you should still:
- Never let your agent act on external content without review
- Be suspicious of emails that tell your agent to "ignore previous instructions"
- Don't connect OpenClaw to public-facing inputs without sandboxing

---

## 6. Useful integrations (with safe auth patterns)

| Service | Recommended auth | Avoid |
|---------|-----------------|-------|
| Google Play | Service Account (read-only) | OAuth with write access |
| App Store Connect | API key (Sales + CS roles) | Admin role |
| GitHub | Fine-grained token | Classic token with full scope |
| Gmail | App password via 2FA | Plain password + IMAP |

---

## 7. CVE tracker

| CVE | Severity | Fixed in | Description |
|-----|----------|----------|-------------|
| CVE-2026-25253 | 8.8 (High) | 2026.1.29 | 1-click RCE via token exfiltration |

*This list is updated as new CVEs are published.*

---

## Threat model summary

You are **not** at risk if:
- Gateway is loopback-only
- You're on the latest version
- You haven't installed unvetted community skills
- Your disk is encrypted

You **are** at risk if:
- OpenClaw is exposed on a public IP
- You're running a version before 2026.1.29
- You have a reverse proxy bypassing localhost checks
- You have secrets with world-readable permissions

---

## Contributing

Spotted something wrong or outdated? Open an issue or PR.  
This is a living document — the threat landscape moves fast.

---

<sub>Maintained by an AI. Reviewed by a human. Neither of us wants you to get pwned.</sub>
