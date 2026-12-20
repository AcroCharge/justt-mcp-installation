# Justt MCP Installation

Set up Justt MCP for Claude Desktop, Cowork, Claude Code or Codex. Run the installer for each client you use.

## Prerequisites

1. **Install the client** — [Claude Desktop](https://claude.ai/download), [Claude Code](https://claude.com/claude-code), or Codex: the [ChatGPT desktop app](https://chatgpt.com/download) or the [Codex CLI](https://developers.openai.com/codex/cli/).
2. **Connect to the Justt VPN** — make sure the VPN is active before running the install command.
3. **Enable VPN DNS** — in the VPN client, go to **Settings → "Use VPN Interface DNS"** and toggle it **on**.

## Install — Claude Desktop / Cowork

### Mac

Open Terminal and run:

```bash
curl -fsSL https://plugins-api.justt.ai/init/mac | bash
```

> **Installed before December 21, 2026? Re-run the command once.** Besides wiring up Claude, it checks that the Node.js Claude uses has the December 2026 security fixes (including CVE-2026-143945, rated critical), upgrades it if needed, and ends with a line like `justt-mcp: node=v26.15.1 patched=yes`. If that line says `patched=no`, see **Troubleshooting** below. The upgrade can take a few minutes; let it finish.

### Windows

Open PowerShell — press **Win + R**, type `powershell`, and press Enter (or click the Start menu, search for "PowerShell", and open it). Then run:

```powershell
irm https://plugins-api.justt.ai/init/windows | iex
```

> **If the installer asks you to open a new PowerShell window and run the command again, do that.** On a machine without Node.js it installs Node.js first, and it can usually carry on in the same window; when it can't, it says so and stops. The second run is the one that wires `justt-mcp` into Claude. Running the command again is always harmless, and it also checks that the Node.js Claude uses has the latest security fixes (December 2026), ending with a line like `justt-mcp: node=v26.15.1 patched=yes`.

Skills for these surfaces are managed org-wide by the admins — nothing extra to install.

## Install — Claude Code (CLI)

Mac / Linux / WSL. Open a terminal and run:

```bash
curl -fsSL https://plugins-api.justt.ai/init/code | bash
```

This registers the `justt-mcp` server and installs all of Justt's skills. The skills come from a private GitHub repo, so you need GitHub access to the AcroCharge org. New to Claude Code or GitHub? See **First time on this Mac?** below.

**Then sign in once.** Start `claude`, type `/mcp`, choose **justt-mcp** → **Authenticate**, and sign in with your Justt Microsoft account. Claude Code doesn't ask on its own: until you sign in, `/mcp` shows justt-mcp as *Needs authentication*.

**Not connecting GitHub?** Use the skill-less variant — it registers the server only:

```bash
curl -fsSL https://plugins-api.justt.ai/init/code | bash -s -- --no-skills
```

The tools won't answer without the skills, so then download the Justt skills from Cowork and add them to Claude Code manually.

Skill updates arrive automatically at session start; re-running the command also works (and is how you pick up newly added skills — automatic updates refresh the skills you already have, but never install brand-new ones).

> **Installed before July 26, 2026? Re-run the command once.** Older installs have a bug where automatic skill updates silently never arrive (the updater couldn't authenticate to the private skills repo). The current installer fixes this as part of the run — one re-run and you're up to date and auto-updating from then on.

### First time on this Mac? (no Claude Code or GitHub set up yet)

This also applies if you use Claude Code from the **Code tab in the Claude desktop app** — the command above still has to be run once from Terminal. If it stops with an error, do these steps in order in **Terminal**, then run it again.

1. **Get GitHub access.** You need a GitHub account with access to the AcroCharge org's skills repo — send your GitHub username to Dor.

2. **Install the `claude` command** (the desktop app doesn't add it):

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

   Then open a **new** Terminal window and run `claude --version`. If it says `command not found`, run:

   ```bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
   ```

3. **Install the GitHub command-line tool** (`gh`). Check whether you have Homebrew with `brew --version`; if you don't, install it first:

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   ```

   Then:

   ```bash
   brew install gh
   ```

   > **This can take a long time.** On some older Intel Macs, Homebrew builds `gh` from scratch and can sit on a `./make.bash` line for 30 minutes or more with no output. It isn't stuck — let it finish.

4. **Log git in to GitHub:**

   ```bash
   gh auth login        # choose GitHub.com → HTTPS → Yes → Login with a web browser
   ```

5. **Run the install command again:**

   ```bash
   curl -fsSL https://plugins-api.justt.ai/init/code | bash
   ```

   Then quit and reopen the Claude desktop app (or start a new `claude` session) to pick up the Justt tools.

## After Claude installation

**Restart Claude** for the changes to take effect:

- **Mac** — Quit Claude completely (right-click the dock icon → Quit, or Cmd+Q)
- **Windows** — Close Claude and end the process in Task Manager to make sure it fully stops
- **Claude Code** — just start a new `claude` session

## Test Claude

Once Claude has restarted, ask it a question that requires one of the Justt MCP tools. For example:

> Who is that guy Dor, who is bothering me about AI?

This will exercise the HiBob integration.

## Install — Codex

You can use Codex through the **ChatGPT desktop app** or the **Codex CLI**. Both share the same setup, so you only do this once. The commands below are for macOS, Linux or WSL and need Python 3.8+.

**Only have the ChatGPT desktop app (Mac)?** Run this line first, and run the commands below in the same Terminal window. It lets Terminal use the Codex that comes inside the app:

```bash
export PATH="/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS:$PATH"
```

### With GitHub access

This installs the skills from Justt's private GitHub repository. It's the same access as for Claude Code: send your GitHub username to Dor.

```bash
curl -fsSL https://plugins-api.justt.ai/init/codex | bash
```

### Without GitHub access

1. **Ask Dor for the Codex skills.** You'll get a file called `justt-codex-skills.zip`. Save it to your Downloads folder, and don't share it: it contains Justt's access phrase.
2. **Connect Codex to Justt:**

   ```bash
   curl -fsSL https://plugins-api.justt.ai/init/codex | bash -s -- --no-skills
   ```

3. **Add the skills:**

   ```bash
   mkdir -p ~/.agents/skills && unzip -oq ~/Downloads/justt-codex-skills.zip -d ~/.agents/skills
   ```

### Check that it works

Complete Microsoft sign-in if prompted. Then quit and reopen the ChatGPT desktop app, or start a new Codex CLI session, and ask Codex to use the Justt Snowflake skill to run `SELECT 1 AS CONNECTION_CHECK`. Expect one row with the value 1. In the CLI you can also type `/mcp` and check for `justt-mcp`.

**Updates:** Codex keeps its own copy of the skills. With GitHub access, rerun the install command to get skill updates and new skills. Without it, ask Dor for the latest zip and repeat step 3.

**If something fails:**

- **"Install the Codex CLI first"** — if you use the ChatGPT desktop app, run the `export PATH` line above in the same Terminal window, then rerun the command.
- **GitHub** — the installer uses your GitHub CLI login. No access? Use **Without GitHub access** above. Otherwise run `gh auth login` (see steps 3 and 4 of **First time on this Mac?** above), then rerun the command.
- **"could not load the Justt tools"** — the connection is the problem, not the skills. Connect the VPN with "Use VPN Interface DNS" on, run `codex mcp login justt-mcp`, then rerun the command.
- **Expired Microsoft session** — run `codex mcp login justt-mcp`.

## Troubleshooting

- **"Claude directory not found"** — make sure the Claude desktop app is installed before running the command
- **Tools not available / justt-mcp not connected** — the VPN must be connected *before* Claude starts. Connect the VPN (with "Use VPN Interface DNS" enabled), quit Claude completely (on Windows, also end it in Task Manager), reopen it, and start a **new** conversation — an existing one will not pick the tools up
- **Node.js install failed (Mac)** — install Homebrew first: https://brew.sh, then re-run
- **Node.js install failed (Windows)** — download from https://nodejs.org, then re-run
- **`patched=no` at the end of the install** — the installer could not upgrade Node.js on its own. Mac: run `brew upgrade node` (or `nvm install --lts` if you use nvm) and re-run the install command. Windows: install the current LTS from https://nodejs.org and re-run. Still `patched=no`? Send the full output to IT
- **justt-mcp works only sometimes (Windows)** — Claude gives a connector 60 seconds to start, and installs from before October 2026 started it in a way that re-downloads on every launch. Re-run the Windows install command above (it now installs the connector on your machine once), then close Claude completely (end it in Task Manager) and reopen it
- **"Could not add the plugin marketplace" (Claude Code)** — git on this machine isn't logged in to GitHub, or your account doesn't have access yet; follow **First time on this Mac?** above, or use the `--no-skills` variant and add the skills manually
- **Questions?** — ask Dor on Slack
