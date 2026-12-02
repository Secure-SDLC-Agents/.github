# .github

Organization-wide defaults for the **SDLC Agents** repositories. GitHub uses these files in every repository of the organization that does not have its own copy.

| Path | Purpose |
|---|---|
| `profile/README.md` | Organization profile shown on the organization's GitHub page |
| `CODE_OF_CONDUCT.md` | Community standards |
| `CONTRIBUTING.md` | How to propose and make changes |
| `SECURITY.md` | How to report a vulnerability privately |
| `SUPPORT.md` | Where to ask questions |
| `.github/ISSUE_TEMPLATE/` | Issue forms (bug report, improvement) and the issue chooser |
| `.github/pull_request_template.md` | Default pull request description |

This repository must be **public** for the defaults to apply to public repositories, and must be named exactly `.github`.

Conduct reports use GitHub's **Report content** feature, so turn on **Settings → Moderation options → Reported content** in each public repository. If the project later gets a dedicated contact address (never a personal one), add it to `CODE_OF_CONDUCT.md`.
