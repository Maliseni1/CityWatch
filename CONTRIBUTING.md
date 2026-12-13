# Contributing to CityWatch

Thank you for helping improve CityWatch. Contributions of code, documentation, bug reports, and feature ideas are welcome.

## Before you start

- Search existing issues and pull requests before opening a new one.
- For substantial features or API changes, open an issue to discuss the approach first.
- Keep pull requests focused; small, reviewable changes are easier to merge.

## Development setup

1. Install Node.js 18 or newer and MongoDB.
2. Follow the setup instructions in [README.md](README.md).
3. Copy `.env.example` to `.env` and configure your local credentials.
4. Start the API and client in separate terminals.

```bash
npm run dev

cd client
npm run dev
```

## Making changes

1. Create a branch from the latest `main` branch.
2. Follow the existing JavaScript, React, and formatting conventions.
3. Add or update documentation when behavior or configuration changes.
4. Do not commit secrets, generated dependencies, database data, or environment files.
5. Test API changes and run the client lint/build checks before submitting.

```bash
cd client
npm run lint
npm run build
```

## Reporting bugs

Include:

- A clear description of the problem
- Steps to reproduce it
- Expected and actual behavior
- Screenshots or logs when relevant
- Node.js, browser, and operating system versions

## Submitting a pull request

- Give the pull request a clear title and summary.
- Link related issues.
- Describe how you tested the changes.
- Note any configuration, migration, or deployment requirements.
- Keep commits focused and write meaningful commit messages.

For security vulnerabilities, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.
