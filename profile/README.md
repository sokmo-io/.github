<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sokmo-io/.github/main/profile/sokmo-logo-white.svg">
    <img src="https://raw.githubusercontent.com/sokmo-io/.github/main/profile/sokmo-logo.svg" alt="Sokmo" width="211" height="48">
  </picture>
</p>

**An open-source, self-hosted server panel for Laravel apps.**

Sokmo deploys your apps to your own servers, checks each release once it is live, and rolls back by itself when the check fails.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sokmo-io/sokmo/main/docs/images/overview-dark.png">
  <img src="https://raw.githubusercontent.com/sokmo-io/sokmo/main/docs/images/overview-light.png" alt="The Sokmo overview: site health, deploys, servers and the diary" width="820">
</picture>

- **Built for Laravel.** Laravel for Rust and Laravel for Go today, Laravel PHP next.
- **Your own servers, no Docker.** A DigitalOcean droplet, a Hetzner or AWS server, or any Ubuntu 24.04 or 26.04 LTS VPS, set up with Caddy, systemd and PostgreSQL.
- **Deploys that check themselves.** Push to GitHub, the build ships, `/up` is checked, and a failing release is rolled back on its own.
- **Ready for agents.** Claude Code, Codex and Claude connect over MCP with a browser sign-in, then deploy, read logs and check queues. Every call is in the audit log.

| | |
|---|---|
| [**sokmo**](https://github.com/sokmo-io/sokmo) | The panel, the deploy engine, the MCP server and the server agent |
| [**apt**](https://github.com/sokmo-io/apt) | The signed package repository behind [apt.sokmo.io](https://apt.sokmo.io) |
| [Roadmap](https://github.com/sokmo-io/sokmo/blob/main/docs/roadmap.md) | What ships in v0.1, v0.2 and v0.3 |
| [Contributing](https://github.com/sokmo-io/.github/blob/main/CONTRIBUTING.md) | How to set up, test and send a change |
| [Security](https://github.com/sokmo-io/sokmo/security/policy) | Report a vulnerability privately |

Sokmo is in active development and not ready for production yet; the first public release is v0.2. Website: [sokmo.io](https://sokmo.io).

*Sokmo* means "always" in the Kelantan dialect of Malay, as in *always up*.
