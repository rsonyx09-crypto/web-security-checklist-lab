# Repo Blueprint 1 — `web-security-checklist-lab`
**Purpose:** prove hands-on web-security depth with a defensive checklist + local lab. Lab-only: run against your own test app, never third-party sites without written permission.

## Folder structure
```
web-security-checklist-lab/
├── README.md
├── checklist/
│   ├── authentication.md      # hashing, verification, recovery, rate limits
│   ├── session-and-csrf.md
│   ├── input-and-sql.md       # prepared statements, output escaping
│   ├── secrets-and-encryption.md
│   └── headers-and-hardening.md
├── lab/
│   ├── vulnerable-app/        # intentionally weak local PHP app
│   └── fixed-app/             # same app, hardened — diff = the lesson
└── tools/
    └── header-check.py        # checks YOUR site's security headers
```

## README template
```markdown
# Web Security Checklist & Lab — by Iyad Blal (RS)
A practical, production-tested checklist for securing PHP/MySQL web apps,
plus a local vulnerable-vs-fixed lab so you can see each fix as a diff.

## Quick start (local only)
1. Run lab/vulnerable-app locally, work through checklist/ top to bottom.
2. Compare with lab/fixed-app. Every checklist item maps to a code change.
3. Run tools/header-check.py against your own domain.

## Checklist highlights
- Passwords hashed (Argon2id/bcrypt), PINs/codes hashed, never plaintext
- Registration fails closed when email verification is unavailable
- CSRF token on every state-changing form; prepared statements everywhere
- AES-256-GCM for recoverable secrets; keys outside web root / in env
- Rate limits + audit log on login, recovery, and value-moving actions

⚠️ Defensive/educational use only. Test only systems you own or have written permission to test.
— Iyad Blal (RS) · إياد بلال · builder of RS GAMES
```
