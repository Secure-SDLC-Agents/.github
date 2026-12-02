# Security policy

This policy applies to every SDLC Agents repository that does not have its own `SECURITY.md`.

## Reporting a vulnerability

Please **do not** open a public issue, discussion or pull request. Report privately through GitHub: open the affected repository, then **Security → Report a vulnerability** (private vulnerability reporting).

Include:

- the repository, plugin and version (or commit);
- what you found and how to reproduce it;
- the impact you expect.

We aim to acknowledge a report within 5 working days, keep you updated while we work on it, and agree a fix and disclosure date with you. We credit reporters who want to be credited.

## Scope

In scope:

- agents, skills, commands, hooks and helper scripts in our plugins, for example a way to make them run commands, read secrets, change files or reach hosts they should not;
- prompt-injection paths that bypass a plugin's guardrails or safety hooks;
- our reusable CI workflows and policies, for example a way to skip a security gate or leak a secret;
- the marketplace in `sdlc-hub`, for example a way to make it install unreviewed code.

Out of scope:

- vulnerabilities in third-party scanners or tools that our plugins call (report them upstream);
- issues that need an already-compromised machine or account;
- model behaviour that does not cross a guardrail this project claims to provide.

## Supported versions

Only the latest released version of each plugin receives security fixes. The `sdlc-hub` marketplace is updated to the fixed version.
