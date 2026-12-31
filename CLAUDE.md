# CLAUDE.md

okfit-dev's plugin marketplace. The manifests are `.claude-plugin/marketplace.json` (Claude Code) and `.github/plugin/marketplace.json` (GitHub Copilot); validate the first with the command in README.md. A release of okfit's plugin moves the `sha` in both through `.github/workflows/update-okfit-plugin.yml`.

- The pages about this repository are the bundle `marketplace` of `okfit-dev/okf`, which every okfit repository mounts. They are the submodule `okf/`, at the commit that this repository was written against. After `pnpm install`, and after a pull, get them with `pnpm exec okfit bundles mount`. `pnpm exec okfit bundles update` moves the submodule to the newest pages and stages that, for you to commit.
- Start at `okf/marketplace/index.md`. A page goes in the bundle of the repository whose work would make it wrong, and what affects several repositories goes in `tooling`.
- Edit a page in `okf/` and send it with `pnpm exec okfit bundles submit shared --topic <topic> --title "<title>"`, which sends every edit there. Never commit inside `okf/` by hand.
- Pull requests run `.github/workflows/silk.yml`: `savvy-web/silk-action@dev` (unreleased) with an inline plan.
  Keep the plan's operations in step with the checks described in CONTRIBUTING.md.
- Commits are conventional and DCO signed off; never commit on `main`.
- Lint with `pnpm run lint` and `pnpm run lint:md`.
