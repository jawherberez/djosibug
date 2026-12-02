# djosibug

A Codex plugin for planning software changes, debugging regressions, testing browser flows, and reviewing pull requests.

## Install from GitHub

With the Codex CLI installed, run these commands from a terminal:

```bash
codex --version
codex plugin marketplace add jawherberez/djosibug
codex plugin add djosibug@djosibug
```

If your CLI does not recognize these commands, update Codex and retry.

If you prefer the desktop app, run the marketplace command, then open **Plugins**, select the **djosibug** marketplace, and install **djosibug**.

Start a new Codex chat and try asking: "Use djosibug to diagnose this bug and verify the fix."

### Update

```bash
codex plugin marketplace upgrade djosibug
codex plugin add djosibug@djosibug
```


## Integrations

- GitHub MCP requires a GitHub token with access to the repositories you want to use. For the local Codex compatibility configuration, expose it as GITHUB_MCP_TOKEN in the environment that starts Codex.
- Playwright MCP runs locally through Node.js and npx. A compatible browser must be available.
- The review skill can use OpenQodex in repositories where it is already installed and configured.

The packaged skills also support workflows that do not require those integrations.

## Bundled upstream skills

The upstream skill directories and supporting files are shipped byte-for-byte. The original MIT notices are in [licenses](plugins/djosibug/licenses).

- [Superpowers](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7)
- [Matt Pocock’s Skills](https://github.com/mattpocock/skills/tree/fe3b143d813e0d9f0b22531e4e4c5f239745d643)

Some Superpowers instructions refer to skills under the original superpowers namespace. Those references are preserved in the upstream files. Use the matching skill in the djosibug namespace when invoking it from this bundle.
