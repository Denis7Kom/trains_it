# Security policy

## Reporting a vulnerability

Please do not open a public issue for a security problem.
Report it privately through **Security → Report a vulnerability** on this repository
(GitHub private vulnerability reporting).

Include the affected page, steps to reproduce, and the impact you expect.
I reply within 7 days and will credit you in the fix unless you prefer otherwise.

## Scope

BINARIO is a static site served by GitHub Pages: https://denis7kom.github.io/trains_it/
It has no accounts, no server code and stores nothing about visitors.
Relevant reports are mainly cross-site scripting, unsafe third-party scripts and
problems in the GitHub Actions workflows.

## How this repository is checked

| Check | What it does |
|---|---|
| CodeQL (`codeql.yml`) | Static analysis of JavaScript, Python and the workflows, on every PR and weekly |
| Dependency review | Blocks a PR that adds a dependency with a high or critical advisory |
| Source quality (`quality.yml`) | Formatting, lint and page verification on every PR |
| Dependabot | Weekly updates for npm dev tools and GitHub Actions |
| Secret scanning + push protection | Blocks commits that contain known credential formats |
