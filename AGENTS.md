# HA M3 Cards

Monorepo of M3-styled HACS dashboard cards: one folder per card with a single JS file, its own preview.html and docs/ screenshots. The weather card is TypeScript + vite; scripts/build.sh concatenates the weather bundle plus the plain-JS cards into dist/ha-m3-cards.js — the file copied to config/www/ on the dashboard host. dist/ is uncommitted: rebuild it after every card change.

## Workflow
- Every successful change gets committed right away, one commit per change.
- Every push gets a new version: a GitHub release from a semver tag (minor for a new card or user-facing option, patch for fixes and tweaks), with dist/ha-m3-cards.js — rebuilt via scripts/build.sh — attached as the asset. HACS updates from releases, not tags.
- After a card's look changes, regenerate its docs/ screenshots headless from preview.html (?only=card|rows|editor).
