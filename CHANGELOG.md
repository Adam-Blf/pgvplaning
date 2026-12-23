# Changelog

All notable changes to this project are documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [SemVer](https://semver.org/).

## [Unreleased]

### Fixed

- The app builds again: the navigation shell and the home page had lost lines of code, which
  had blocked every Vercel deployment. The shell is back to its last working version.
- `framer-motion`, used by the home page, is now declared as a dependency.
- The settings link on the exports page and the iCal route match the current Next.js types.
- The home page no longer shows a personal portfolio banner.

### Security

- Removed a Firebase service account file from the repository and its history.
- Compatible npm updates, no critical advisory left.

## [18.0.0] - 2026-10-07

First tagged release. Latest changes:

- docs: add colors to mermaid diagrams (#4)
- chore: star-history retire (#3)
- docs: add semver version badge (18.0.0) to README (#2)
- docs: typography pass, no em dash or middle dot (#1)
- docs: add proprietary license
- docs: add star history chart to readme
- docs: add architecture diagram, badges and repo topics
- docs: add commits/visits/last-commit/language/license badges
- chore(topics): update .github/workflows/sync-topics.yml
- chore(topics): update .github/workflows/sync-topics.yml
- chore(topics): add .github/workflows/sync-topics.yml
- chore(topics): add .github/topics.yml
- docs: add shields.io badges to README
- docs: replace em dashes with medio-points and add LinkedIn to footer
- docs: add branded footer linking to adam.beloucif.com
