# Security Policy

## Reporting a vulnerability

Please do not disclose security vulnerabilities through public GitHub issues or pull requests.

Report the issue privately by emailing the repository maintainer through the contact information shown on the [GitHub profile](https://github.com/Maliseni1). Include:

- A description of the vulnerability
- Steps to reproduce it
- The affected endpoint or component
- Potential impact
- Any proof-of-concept details that are safe to share

## Response

We aim to acknowledge valid reports promptly and will work with you to confirm the issue and coordinate a fix. Please allow reasonable time for investigation and remediation before public disclosure.

## Safe handling

- Do not access or modify data that does not belong to you.
- Do not perform destructive testing or deny service.
- Do not collect personal or authentication data.
- Use a minimal local reproduction whenever possible.

## Credential safety

Never commit MongoDB credentials, JWT secrets, OAuth secrets, email app passwords, Cloudinary credentials, or analytics keys. Rotate an exposed secret immediately.
