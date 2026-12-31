# okfit-dev/skills

The plugin marketplace for okfit's agent plugins, for Claude Code and GitHub Copilot.

| Plugin | What it does |
| --- | --- |
| [`okfit`](https://github.com/okfit-dev/okfit) | Teaches AI coding agents the Open Knowledge Format and keeps a repository's knowledge bundles current |

## Installing a plugin

In Claude Code:

```bash
claude plugin marketplace add okfit-dev/skills
claude plugin install okfit@okfit
```

In GitHub Copilot CLI:

```bash
copilot plugin marketplace add okfit-dev/skills
copilot plugin install okfit@okfit
```

## How a release arrives

Each host has its own manifest: [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) for Claude Code and [`.github/plugin/marketplace.json`](.github/plugin/marketplace.json) for Copilot. An entry names the commit of `okfit-dev/okfit` that holds the built plugin.

When okfit releases the plugin, its repository starts [`update-okfit-plugin.yml`](.github/workflows/update-okfit-plugin.yml) here. That opens a pull request that moves both entries to the released commit, and the pull request merges when its checks pass. To do it by hand, start the workflow with the full commit SHA:

```bash
gh workflow run update-okfit-plugin.yml --repo okfit-dev/skills -f sha=<commit>
```

After you edit a manifest by hand, validate the Claude Code one:

```bash
pnpm dlx --allow-build=@anthropic-ai/claude-code @anthropic-ai/claude-code@2.1.346 plugin validate .
```

## Development

```bash
pnpm install
pnpm run lint
pnpm run lint:md
```

Pull requests are checked by [`silk.yml`](.github/workflows/silk.yml), which runs
[savvy-web/silk-action](https://github.com/savvy-web/silk-action) with an inline plan. Commits are
conventional and signed off ([DCO](DCO)). See [CONTRIBUTING.md](CONTRIBUTING.md).
