# Security Policy

## Supported Versions

We currently support the following versions of O Blockchain:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in the O Blockchain, please report it responsibly:

1. **Do not** open a public issue
2. **Email** security details to: security@o.international
3. **Include**:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fixes (if any)

## Security Features

> This is a research prototype with known consensus-critical defects, listed on [Open Problems](Open-Problems). It protects nothing of value and must not be used to. The list below is the design's intent.

The O Blockchain design includes several security features:

- **Bitcoin Core Security**: Built on proven Bitcoin Core security model
- **Proof of Personhood**: Prevents Sybil attacks
- **Several identity methods**: government ID, video call, document review, biometrics, third-party providers such as BrightID (no provider is chosen yet)
- **Geographic Access Control**: Jurisdiction-based access management
- **Stabilization Mining**: Economic attack prevention

## Security Considerations

- **Water Price Manipulation**: Protected by Gaussian filtering and multiple validators
- **Exchange Rate Attacks**: Limited by deviation thresholds and measurement quality
- **Network Attacks**: Protected by Bitcoin Core's robust network layer
- **Economic Attacks**: Mitigated by stabilization mining mechanisms

## Responsible Disclosure

We follow responsible disclosure practices:
- 90-day disclosure timeline
- Credit given to security researchers
- Coordinated release of fixes