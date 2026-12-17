# Security Policy

## Supported Versions
The following versions of the project currently receive security updates:

| Version | Security update status |
|---------|------------------------|
| 0.1.x   | ✅ Supported          |

## Reporting a Vulnerability

We take security seriously. If you discover a security vulnerability, please:

**DO NOT** disclose security vulnerabilities through public GitHub issues, discussions, or pull requests.

**Prefered Reporting Method**

If GitHub Private Vulnerability Reporting is enabled, please use the repository's Security tab to submit a private vulnerability report.

**Alternative Contact**
email us at: **security@ccoh.io**

**Information to Include**

When reporting a vulnerability, please provide:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fixes

## Response Timelines

We will respond within 48 hours and work to resolve the issue promptly.

## Responsible Disclosure
- Please allow maintainers reasonable time to investigate and resolve reported vulnerabilities.
- Coordinate public disclosure with maintainers.
- Avoid accessing unnecessary sensitive information, disrupting services, or testing without authorization.

## Vulnerability Assessment and Resolution

Maintainers will:
- Review the vulnerability report.
- Assess validity, impact, and severity.
- Investigate affected versions.
- Develop and test an appropriate fix.
- Coordinate updates with the reporter.
- Publish a security advisory when appropriate.

## Security Updates and Communication

- Confirmed vulnerabilities may be addressed through security patches, updated releases, and GitHub Security Advisories.
- Maintainers will coordinate the timing and content of public security announcements with reporters where appropriate

## Security Best Practices for Contributors

When contributing code, please ensure:
- No hardcoded secrets or credentials
- Input validation on all user inputs
- SQL injection prevention (use parameterized queries)
- XSS protection
- CSRF protection where applicable

## Data Protection

This tool handles cloud credentials. We recommend:
- Running CCOH in a private network
- Using IAM roles instead of access keys when possible
- Encrypting credentials at rest
- Regular security audits
