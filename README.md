# okfit-dev/skills

The [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces) for okfit's agent plugins, defined by [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json). It lists no plugins yet.

## Adding a plugin

Add an entry to the manifest's `plugins` list with the plugin's `name`, `source` and `description`, then
validate the manifest:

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
