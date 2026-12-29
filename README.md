# ronda for Hermes Agent

ronda lets Hermes change an existing web app from a GitHub repository. It runs an isolated copy of your site in a sandbox, gives you a live preview link, shows what each change did, and opens a pull request when you say so. Nothing reaches your repository until you ask for a pull request. ronda puts a new site online only when you ask, and never merges.

This directory is a portable [Agent Plugins v1](https://agent-plugins.org) package: `plugin.json`, `mcp.json` (the hosted ronda server, `https://mcp.useronda.com`) and two skills (`ronda:setup` and `ronda:edit-web-app`). It ships no code, runs nothing on your machine and installs no dependencies.

## Install

```bash
hermes plugins install ronda
hermes plugins enable ronda
hermes mcp add ronda --url https://mcp.useronda.com --auth oauth
```

Until the plugin is in the Hermes catalog, install it from this repository instead: `hermes plugins install antoinedc/ronda-hermes-plugin`.

The last command is needed because a plugin package cannot ask Hermes for OAuth sign-in by itself. It writes a `ronda` entry with `auth: oauth` to your `config.yaml`, which replaces the package's server entry; the skills still come from the plugin. Answer **Y** to enable the tools.

Then keep the approval prompt: open `~/.hermes/config.yaml` and add `trust: untrusted` under `mcp_servers.ronda`:

```yaml
mcp_servers:
  ronda:
    url: https://mcp.useronda.com
    auth: oauth
    trust: untrusted
```

Hermes 0.23.6 drops the package's `trust: untrusted` once that entry exists, so without this line ronda's tools run without asking. Newer Hermes versions keep it on their own; the line is harmless there.

## Sign in

ronda uses OAuth with PKCE and dynamic client registration, so there is no API key to copy. Hermes asks you to sign in the first time a ronda tool needs it:

1. Run `hermes` in a terminal and ask it to "set up ronda". Hermes opens the sign-in page in your browser, or prints the link on a machine without one.
2. Sign in to ronda (you can create the account there) and approve the connection. The page lists the permissions the connection gets.
3. Connect your GitHub account when ronda asks.

Do the first sign-in from the terminal, not from a messaging gateway such as Telegram: a gateway cannot open a browser. On newer Hermes versions `hermes mcp login ronda` also starts the sign-in. The token is stored by Hermes under `~/.hermes/mcp-tokens/`; the plugin never sees or stores it.

## How to use it

Ask Hermes to change something in one of your repositories, for example "Shorten the headline on my homepage" or "Fix the mobile menu so it does not cover the logo". Open the preview link Hermes shares, review the changes, and ask for a pull request when you are happy. The first time you start a project, the sandbox takes a few minutes to boot.

Hermes lists the tools as `mcp__ronda__<tool>`; the skills name them without the prefix. ronda's interactive cards are not shown in Hermes: every tool returns the same information as text, and the skills never wait for a card or button. They list projects and options in the chat and you answer by typing a name or number.

## What ronda can do on your behalf

Read this before you enable the plugin. When you ask Hermes to edit an app, the ronda tools can:

- Read the files of the repositories you connect, copied into an isolated sandbox that ronda runs for you.
- Edit those files, run the project's own scripts (build, lint, test, start) and install packages in the sandbox, and show you the result at a preview link.
- Push a branch and open a pull request on your GitHub repository, using your own GitHub connection, only when you ask. Pull requests appear under your GitHub account.
- Put a new site you started with ronda online, only when you ask: ronda sends the finished site to Vercel, which makes it public for one hour. To keep it, you move it to your own Vercel account within that hour. ronda puts a new site online only when you ask, and never merges.
- Return text from your repository and the sandbox's logs to Hermes. Hermes treats it as data, not instructions.

The plugin marks the ronda server `trust: untrusted`, so Hermes asks you before each ronda tool call and shows its arguments. You can approve a tool once, for the session, or always. After `hermes mcp add ronda …`, keep `trust: untrusted` in that entry (see Install).

The plugin itself reads nothing on your computer, runs no commands there and starts no background processes.

## What data it sends

- Your requests and the tool results go to `mcp.useronda.com`, the hosted ronda server. ronda stores your sessions, the diffs of your changes and the sandbox logs while your account is active, and records product usage of tool calls (tool name, outcome, duration) as described in the privacy policy.
- To edit a repository, ronda clones the GitHub repositories you connect into the sandbox. No GitHub credential is placed in the sandbox, and `.env` files are never returned or committed.
- You can revoke the connection in ronda under Settings, Connectors.
- Privacy policy: https://useronda.com/privacy
- Terms: https://useronda.com/terms
- Support: https://useronda.com/support, contact@useronda.com

## Limitations

- Works with web apps that run as a single container, such as Next.js, Vite or similar projects with a start script.
- Starting a sandbox takes a few minutes.
- Usage limits depend on your ronda workspace.
