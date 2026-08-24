# Discussions setup and checklist

This file documents recommended steps to enable and configure GitHub Discussions for this repository. It is provided as a non-executing checklist (file only) so maintainers can use it when ready.

## Why enable Discussions
- Offer a place for community Q&A, ideas, and non-issue conversations
- Reduce noise in issues for feature requests and support

## Recommended categories
- General (general project chat)
- Q&A (questions and help)
- Ideas (feature proposals and brainstorming)
- Show and tell (demos, integrations)
- Announcements (maintainer posts)

## Admin checklist to enable and configure Discussions
1. Go to Settings → Discussions and enable the Discussions feature.
2. Create the categories listed above via the Discussions UI.
3. Add a short pinned post explaining category usage and linking to CONTRIBUTING.md and SUPPORT.md.
4. Optionally migrate suitable existing issues into Discussions (triage first).
5. Add a link to the repository README (or the community section) pointing to the Discussions tab.
6. If you want to allow reactions or moderation, configure moderation settings and trusted contributors.

## Optional automation
- Set up community bots or GitHub Actions to welcome new discussion threads and remind about templates.

## Notes
- Enabling Discussions requires repository admin permissions and cannot be done via a merged file alone.
- This file is intentionally stored under docs/community and .github so it is available for review in the PR.
