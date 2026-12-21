<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/logo-mark-dark.svg">
    <img src="docs/assets/logo-mark.svg" width="144" height="144" alt="An owl watching from a browser window">
  </picture>
</p>

<h1 align="center">Browsitter</h1>

<p align="center"><strong>A babysitter for your browser.</strong></p>

<p align="center">
  <a href="https://browsitter.github.io/">Website</a> ·
  <a href="#how-it-will-work">How it will work</a> ·
  <a href="https://github.com/browsitter/browsitter/issues">Issues</a> ·
  <a href="https://github.com/browsitter/browsitter">Star this repo</a>
</p>

<p align="center">
  <a href="#license"><img alt="Apache-2.0 license" src="https://img.shields.io/badge/license-Apache--2.0-171717?style=for-the-badge&amp;labelColor=555555"></a>
  <a href="https://www.npmjs.com/package/browsitter"><img alt="npm version (placeholder)" src="https://img.shields.io/npm/v/browsitter?style=for-the-badge&amp;label=npm&amp;labelColor=555555&amp;color=171717"></a>
  <a href="https://pypi.org/project/browsitter/"><img alt="PyPI version (placeholder)" src="https://img.shields.io/pypi/v/browsitter?style=for-the-badge&amp;label=PyPI&amp;labelColor=555555&amp;color=171717"></a>
</p>

## Status

**Design stage, no code yet.** The name is reserved on GitHub, npm and PyPI. Both 0.0.1 packages are placeholders. There’s nothing to install.

Browsitter is a proposed local service for Claude Code, Codex and other MCP clients. It will give coding agents a dedicated Chrome profile on your computer. Windows will come first.

## Why

- Sharing your personal Chrome profile gives an agent access to every active session, including your bank account.
- Start with an empty headless profile and the agent has no signed-in sessions.
- Paste a password into a prompt and the secret enters the model’s context.

Browsitter will let agents reuse the sessions you choose without asking you to put passwords in prompts.

## How it will work

### 1. A separate Chrome profile

Browsitter will run Chrome with a persistent profile for agents. Your personal sessions will stay separate. Agents will connect over the Model Context Protocol (MCP) using standard input and output (`stdio`). A command-line interface (CLI) will also be available.

### 2. Sign-ins you approve

The agent will ask for a named credential like `work-email`. Browsitter will check the page domain against the credential. If the domain matches, Browsitter will ask you to approve with Windows Hello or a security key.

After approval, Chrome will fill the field from your existing password manager. The model will never receive the value. The Bitwarden Agent Access SDK is one possible integration.

### 3. Rules for each domain

You’ll be able to allow or block domains. You’ll also be able to limit each institution to one tab or require approval for every action on a site. Browsitter will enforce these rules outside the model. Every agent will follow the same rules.

### 4. A local audit log

You’ll be able to review what each agent did on each site. The log will stay on your computer.

## What it is not

Browsitter won’t bypass an AI provider’s safety rules. Those rules will still apply after you approve a sign-in.

Keeping a password private won’t hide the page. An agent may see account details or take actions in a signed-in session. Only grant access to sites you’re comfortable sharing.

Browsitter won’t store passwords in a new vault. The service will be free and local. It won’t require a Browsitter account or send telemetry.

## Contributing

[Open an issue](https://github.com/browsitter/browsitter/issues) to discuss the design. There’s no code to contribute to yet.

A useful example names the task, the sites the agent needs and the point where you’d want it to stop for approval. Leave out passwords and private account details.

## License

[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (Apache-2.0)

Copyright © 2026 Víctor Saldaña
