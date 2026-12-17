# Sansa's fork of Sculta

This is Sansa's fork of [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta), used as a plugin in Koda, Sansa's desktop app for AI coding agents.

- **Licence:** Sculta is GPL-3.0 (see `LICENSE`), and so is everything in this fork, including our changes. Koda runs Sculta as a separate program (`sculta-mcp`, over MCP). Sculta's code is not built into Koda.
- **Our changes** live on `main` here, each with a commit message saying why. Where they help everyone, we offer them upstream as pull requests.
- **Keeping up with upstream:** `.github/workflows/upstream-check.yml` runs on the 1st of each month. It opens (or updates) an issue listing upstream's new commits and releases. Merging them is done by a person, through a pull request.
- **Koda's plugin manifest** is `koda-plugin.json`.
