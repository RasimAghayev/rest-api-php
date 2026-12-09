# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.0.0   | :white_check_mark: |
| 0.9.0 | :x:                |

Only the latest stable release receives security updates. Please upgrade promptly.

## Reporting a Vulnerability

**Do not report security vulnerabilities via public GitHub issues.**

Instead, please report them privately through:

1. **GitHub Security Advisories** (preferred): https://github.com/RasimAghayev/rest-api-php/security/advisories/new
2. **Email**: security@rasimaghayev.com

Include the following information:

- **Description**: Clear description of the vulnerability
- **Impact**: What can an attacker achieve?
- **Reproduction Steps**: Minimal steps to reproduce
- **Affected Versions**: Which versions/branches are affected
- **Suggested Fix**: If you have one

## Response Timeline

| Severity | Response Time | Resolution Target |
| -------- | ------------- | ----------------- |
| P0 - Critical | Immediate (within 4 hours) | 24 hours |
| P1 - High | 24 hours | 72 hours |
| P2 - Medium | 72 hours | 2 weeks |
| P3 - Low | 1 week | Next release |

## Scope

This policy covers vulnerabilities in:

- Application code
- CI/CD pipelines and GitHub Actions workflows
- Docker images and base images
- Dependencies (Composer, npm, Go modules, etc.)
- Secrets management
- Infrastructure-as-code (Terraform, Kubernetes manifests)

## Process After a Report

1. **Acknowledge**: We confirm receipt within the response time above
2. **Triage**: Assess severity, impact, and exploitability
3. **Fix**: Develop and test a fix in a private branch
4. **Coordinated Disclosure**: 
   - Prepare security advisory
   - Release patched version
   - Publish advisory after users have time to upgrade
5. **Rotate Secrets**: Any exposed credentials are rotated immediately

## Security Best Practices for Contributors

- Never commit secrets, keys, or `.env` files
- Use `.env.example` with placeholders only
- Enable GitHub secret scanning and push protection
- Use BuildKit `--mount=type=secret` for Docker build secrets
- Pin GitHub Actions by commit SHA, not tags
- Run `make security-scan` before submitting PRs

## Security Contact

For questions about this policy: security@rasimaghayev.com
