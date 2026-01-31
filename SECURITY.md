# Security Policy

## Reporting a Vulnerability

The OpenALBA project takes security seriously. If you discover a security vulnerability in the specification or any reference implementations, please report it responsibly.

### How to Report

**Email**: [security@openalba.org](mailto:security@openalba.org)

Please include:

- Description of the vulnerability
- Steps to reproduce (if applicable)
- Potential impact
- Any suggested remediation

### What to Expect

1. **Acknowledgment**: We will acknowledge receipt within 48 hours
2. **Assessment**: We will assess the report and determine severity within 7 days
3. **Updates**: We will provide status updates at least every 14 days
4. **Resolution**: We aim to resolve critical issues within 90 days

### Coordinated Disclosure

We follow a 90-day coordinated disclosure timeline:

- Day 0: Report received
- Day 0-7: Initial assessment
- Day 7-90: Remediation period
- Day 90: Public disclosure (unless extension agreed)

We request that you:

- Do not publicly disclose the vulnerability before the agreed timeline
- Do not exploit the vulnerability beyond what is necessary to demonstrate it
- Provide us reasonable time to address the issue

### Scope

This security policy covers:

- The OpenALBA specification documents
- Reference implementations in the `openalba` GitHub organization
- The openalba.org website

### Recognition

We appreciate responsible disclosure and will acknowledge security researchers in our release notes (unless you prefer to remain anonymous).

## Security Best Practices

When implementing OpenALBA, consider these security practices:

### Data Protection

- Aggregate behavioral data to avoid storing PII where possible
- Implement appropriate access controls for baseline and score data
- Encrypt data at rest and in transit

### Baseline Security

- Use robust statistics (MAD, winsorized) to resist poisoning
- Monitor for anomalous baseline drift
- Maintain historical baselines for comparison

### Alert Handling

- Sanitize alert content to prevent injection attacks
- Implement rate limiting on alert endpoints
- Validate webhook signatures

## Contact

- Security issues: [security@openalba.org](mailto:security@openalba.org)
- General questions: [contact@openalba.org](mailto:contact@openalba.org)
