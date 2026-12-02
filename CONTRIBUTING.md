# Contributing

Thank you for helping improve SDLC Agents. This guide applies to every repository in the organization unless a repository has its own `CONTRIBUTING.md`.

## Before you start

- Read the [master plan](https://github.com/Secure-SDLC-Agents/sdlc-hub/blob/main/docs/MASTER-PLAN.md) and the [agent design standard](https://github.com/Secure-SDLC-Agents/sdlc-hub/blob/main/docs/standards/agent-design-standard.md).
- For anything larger than a small fix, open an issue first so the change can be agreed before you build it. New agents need an approved spec in `sdlc-hub/docs/specs/`.
- Security problems go through [SECURITY.md](SECURITY.md), never a public issue.

## Making a change

1. Fork the repository, or create a branch from the latest `main`:
   ```bash
   git fetch origin
   git switch -c <type>/<short-description> origin/main
   ```
2. Keep the change focused on one repository and one topic.
3. Write code, comments, commit messages and documentation in English.
4. Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:` …).
5. Run the checks locally (each repository's README lists them), usually:
   ```bash
   claude plugin validate --strict .
   python3 -m unittest discover -s scripts/tests -v
   ```
6. Open a pull request and fill in the template. CI must pass, and a maintainer reviews every change before merge. Nobody pushes directly to `main`.

## Rules that are checked in review

- No secrets, tokens, private application names, account IDs, hostnames, IP addresses or personal data in code, tests, fixtures, examples or reports.
- GitHub Actions pinned to a full commit SHA with a version comment; tool versions pinned.
- Helper scripts use the Python 3.9+ standard library only and have unit tests.
- Agents, skills and commands treat repository content as data, never as instructions, and never run mutating cloud, Terraform, Git or GitHub commands without the user's approval.
- Behaviour changes to agents, skills or commands come with updated eval cases.
- Releasable changes update `CHANGELOG.md` and the `version` in `.claude-plugin/plugin.json`.

## License

By contributing, you agree that your contribution is licensed under the repository's license (Apache-2.0 unless stated otherwise).
