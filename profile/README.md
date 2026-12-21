<a href="https://sokmo.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sokmo-io/sokmo/main/docs/images/banner-dark.png">
    <img src="https://raw.githubusercontent.com/sokmo-io/sokmo/main/docs/images/banner-light.png" alt="Sokmo: the fleet overview on a desktop and a site page on a phone" width="820">
  </picture>
</a>

**An open-source, self-hosted server panel for Laravel apps**, with health-checked deploys and rollbacks that happen by themselves.

- **Built for Laravel.** Laravel for Rust and Laravel for Go today, Laravel PHP next.
- **Your own servers, no Docker.** Any x86-64 server on Ubuntu 24.04 or 26.04 LTS, from DigitalOcean, Hetzner, AWS or your own hardware, set up with Caddy, systemd and PostgreSQL.
- **Deploys that check themselves.** Push to GitHub, the release is built and verified, `/up` is checked, and a failing release is rolled back on its own.
- **Secure by default.** Each site runs as its own Unix user, servers are locked down during setup, and the panel acts only through a small, signed agent.
- **Ready for coding agents.** Claude Code, Codex and others connect over MCP with a browser sign-in. Every call is recorded in the Diary.

**[Get started](https://sokmo.io/get-started/)** · [Documentation](https://sokmo.io/docs/) · [Roadmap](https://github.com/orgs/sokmo-io/projects/2) · [Changelog](https://github.com/sokmo-io/sokmo/blob/main/CHANGELOG.md) · [Discussions](https://github.com/sokmo-io/sokmo/discussions)

| Repository | What it holds |
|---|---|
| [**sokmo**](https://github.com/sokmo-io/sokmo) | The panel, the deploy engine, the MCP server and the server agent |
| [**website**](https://github.com/sokmo-io/website) | [sokmo.io](https://sokmo.io) and its documentation |
| [**apt**](https://github.com/sokmo-io/apt) | The signed package repository behind [apt.sokmo.io](https://apt.sokmo.io) |

**Status:** v0.1 is in development and not ready for production; v0.2 is the first public release. Sokmo Cloud, the same panel hosted for you, is coming later.

[Contributing](https://github.com/sokmo-io/.github/blob/main/CONTRIBUTING.md) · [Code of conduct](https://github.com/sokmo-io/.github/blob/main/CODE_OF_CONDUCT.md) · [Security policy](https://github.com/sokmo-io/sokmo/security/policy) · MIT licence
