<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/evo-logo-dark.svg">
    <img src="assets/evo-logo-light.svg" alt="Proto" width="120">
  </picture>
</p>

# Proto for Gemini CLI and Antigravity

A [Gemini CLI](https://github.com/google-gemini/gemini-cli) extension and an
[Antigravity](https://antigravity.google) plugin that connect to our hosted MCP server at
`https://mcp.evodesign.org/mcp`. They give the agent access to Proto's catalog of generative-biology tools.

## Gemini CLI

```bash
gemini extensions install https://github.com/evo-design/proto-gemini-extension
```

Start Gemini CLI and run `/mcp auth proto` to sign in to your Proto account. Then run `/mcp` to
confirm that the server is connected.

## Antigravity

```bash
git clone https://github.com/evo-design/proto-gemini-extension
agy plugin install ./proto-gemini-extension
```

Open `/plugin`, expand **proto** under Installed, and choose **Sign in**.

## Without the extension

You can add the server directly instead:

```bash
gemini mcp add --transport http proto https://mcp.evodesign.org/mcp -s user
```

## Documentation

See https://proto.evodesign.org/docs/mcp/installation.

## License

MIT. See [LICENSE](LICENSE).
