# Agent instructions — GitHub profile repo

Public profile README for github.com/Paul-N-N. This repo *is* the
profile page; the README is the spec. Keep it homelab-focused,
first-name friendly, and free of personal contact details beyond
public links (website, LinkedIn).

## Commands
- Render check: open the repo page on GitHub; markdown only, no build.

## Testing
None — visual check of the rendered profile after push.

## Project structure
- `README.md` — the entire profile (intro, featured projects, links)

## Code style
Short sections, links over prose dumps. No badges that phone home
with personal data; no email addresses, locations, or employer info.

## Git workflow & boundaries (harness)

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/)
  `type(scope): imperative summary`. Enable the gate once per clone:
  `git config core.hooksPath .githooks`. CI (`commit-check` workflow)
  re-validates every PR/push range; merge commits are exempt.
- Direct pushes to `main` are fine; keep each commit one concern.

### ✅ Always
- Keep featured-project links pointed at real, public repos

### ⚠️ Ask first
- Adding stats/trackers/badges that call third-party services with personal data

### 🚫 Never
- Email addresses, phone numbers, locations, or employment/résumé content
