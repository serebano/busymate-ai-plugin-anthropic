# Busymate AI for Claude

## What it is for

With this plugin, a business that uses Busymate AI works from a Claude conversation: it reads its inbox, answers handoff requests and looks after its knowledge. You sign in with your Busymate AI account, and the tools you get follow your role.

## What is in it

Anthropic directory listings for [Busymate AI](https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-anthropic):

1. **MCP connector.** The hosted server at `https://busymate.ai/mcp` is submitted by URL in the developer portal at [claude.ai/directory/manage](https://claude.ai/directory/manage). The listing copy, example prompts and reviewer steps are in [`submission/`](submission/).
2. **Plugin bundle.** The folder [`plugin/`](plugin/) bundles the same server with two skills for claude.ai, Cowork and Claude Code. Submit it with plugin path `plugin`.

Both submissions use the one Busymate AI server, `https://busymate.ai/mcp`, the same server every AI assistant uses (`https://busymate.ai/mcp/claude` stays a permanent alias). `node scripts/scan-live.mjs` compares it with `submission/tools.json`. Submission status: [docs/submission-checklist.md](docs/submission-checklist.md).

## Layout

| Path | Purpose |
|---|---|
| `plugin/` | The plugin as users install it: `.claude-plugin/plugin.json`, `.mcp.json`, `skills/`, README, LICENSE |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin straight from this repo |
| `submission/connector-listing.md` | Connector listing copy, data-handling answers, example prompts, reviewer steps (no credentials) |
| `submission/tools.json` | Declared tool profile with Claude's annotation rule |
| `scripts/validate.mjs` | Offline checks that mirror the directory's validation |
| `scripts/scan-live.mjs` | Compares the live `tools/list` with `submission/tools.json`; fails closed |

```sh
node scripts/validate.mjs
claude plugin validate plugin && claude plugin validate .
node scripts/scan-live.mjs                          # pre-auth view
BUSYMATE_MCP_TOKEN=... node scripts/scan-live.mjs   # signed-in view
```

## What is not in this repo

The MCP server, tool definitions, OAuth, the privacy policy and the reviewer workspace live in the Busymate product source. Change tools there.

## Part of Busymate AI

[Busymate AI](https://busymate.ai?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-anthropic) gives a business its own AI assistant. It answers customers on the website, in messaging apps, by email and inside the business's own apps, and hands over to a person when one is needed. The product itself is closed source; these are its public repositories:

- **Start here:** [busymate-ai](https://github.com/serebano/busymate-ai), with what the product is, issues and discussions
- **SDKs:** [Web](https://github.com/serebano/busymate-ai-sdk-web) · [iOS](https://github.com/serebano/busymate-ai-sdk-ios) · [Android](https://github.com/serebano/busymate-ai-sdk-android) · [macOS](https://github.com/serebano/busymate-ai-sdk-macos) · [Windows](https://github.com/serebano/busymate-ai-sdk-windows) · [Linux](https://github.com/serebano/busymate-ai-sdk-linux) · [Electron](https://github.com/serebano/busymate-ai-sdk-electron) · [Tauri](https://github.com/serebano/busymate-ai-sdk-tauri) · [Verify](https://github.com/serebano/busymate-ai-sdk-verify)
- **Plugins for AI apps:** **Claude** (this one) · [ChatGPT and Codex](https://github.com/serebano/busymate-ai-plugin-openai)
- **Integrations and apps:** [Shopify app](https://github.com/serebano/busymate-ai-connector-shopify) · [Desktop app downloads](https://github.com/serebano/busymate-ai-desktop)

[Documentation](https://busymate.ai/docs?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-anthropic) · [SDK overview](https://busymate.ai/docs/guides/sdks?utm_source=github&utm_medium=readme&utm_campaign=busymate-ai-plugin-anthropic) · [Report a problem](https://github.com/serebano/busymate-ai/issues/new/choose)

## License

[MIT](LICENSE)
