# quinn.ie: rules for coding agents

Binding for every coding tool in this repo. `CLAUDE.md` only imports this
file. This project follows Andy's build standards,
`~/.claude/BUILD-STANDARDS.md`. This file holds the project's own rules and
wins where it is more specific.
Not applicable here, by design: databases, secrets and credentials (standards
D1 to D5), tests, CI and a pre-commit hook (Part B), and `GLOSSARY.md`, ADRs
and `docs/agents/` (no domain model, and no issues are tracked), since there
is no backend, no build and no dependencies. If any of that changes, the
matching part of the standards applies from that commit.

## What this is

Static one-page landing site for quinn.ie, linking to the projects on its
subdomains. Hosted on GitHub Pages; `index.html` is the whole site, with
`assets/` for images and the contour SVG. `CNAME` pins the custom domain and
`.nojekyll` skips Jekyll. See [README.md](./README.md).

## Never do these

- **Never force-push, rewrite pushed history, or delete a branch (other than
  a PR branch you just merged) without Andy's go-ahead.** Otherwise the agent
  handles git: a branch per non-trivial change, one Conventional Commit per
  logical change, push, and a PR via `gh`. The agent merges its own PR with a
  merge commit once nothing on it is red, deletes the branch and tells Andy
  after. The site is served by GitHub Pages, so treat a merge to `main` as
  publishing to quinn.ie.
- **This repo is public.** Nothing private goes in any file, commit message
  or PR: no secrets, no personal details beyond what the page already shows.
- No build step and no npm dependencies: `index.html` stays the whole site.
- Never remove or change `CNAME` or `.nojekyll`; the live domain depends on them.

## Verification

Serve the folder locally (`npx -y serve -l 4173 .`, as in `.claude/launch.json`)
and check the page; hand Andy a short checklist for visual changes.

## Scope discipline

- Touch only what the task needs. No drive-by restyling or reformatting of
  `index.html`.
- Prefer the smallest diff that solves the problem completely.
- Fonts and images are self-hosted in `assets/`; the page makes no
  third-party requests. Keep it that way.

## Docs are part of the change

`README.md` is the one engineering doc: how the page is built, hosted and
themed. A change to hosting, fonts, assets or structure updates it in the
same PR.
