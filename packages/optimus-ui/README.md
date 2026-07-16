[![npm version](https://badge.fury.io/js/primeng.svg)](https://badge.fury.io/js/primeng)
[![npm downloads](https://img.shields.io/npm/dm/primeng.svg)](https://www.npmjs.com/package/primeng)
[![Actions CI](https://github.com/primefaces/primeng/workflows/NodeJS%20CI/badge.svg)](https://github.com/primefaces/primeng/actions/workflows/node.js.yml)
[![Discord Chat](https://img.shields.io/discord/557940238991753223.svg?color=7289da&label=chat&logo=discord)](https://discord.gg/gzKFYnpmCY)
[![Discussions](https://img.shields.io/github/discussions-search?query=org%3Aprimefaces&logo=github&label=Prime%20Discussions&link=https%3A%2F%2Fgithub.com%2Forgs%2Fprimefaces%2Fdiscussions)](https://github.com/orgs/primefaces/discussions)

[![PrimeNG Hero](https://www.primefaces.org/static/social/primeng-preview.jpg)](https://primeng.org)

# PrimeNG Website

PrimeNG is a rich set of open source UI Components for Angular. Visit the [PrimeNG website](https://primeng.org/) for interactive demos, comprehensive documentation and additional resources.

## Migrating from PrimeNG

Optimus UI is API-compatible with PrimeNG v21. On a PrimeNG v21 workspace, run:

```bash
ng add @openng/optimus-ui
```

This replaces `primeng` and `@primeuix/*` dependencies with their `@openng` counterparts, rewrites
TypeScript imports (`primeng/button` → `@openng/optimus-ui/button`, `@primeuix/themes/aura` →
`@openng/optimus-ui-themes/aura`), and renames the config API (`providePrimeNG` → `provideOptimus`,
`PrimeNG` → `Optimus`, `PrimeNGConfigType` → `OptimusConfigType`). Anything it cannot migrate is
listed as a warning for manual review.

On a project without PrimeNG, `ng add` installs the library and wires
`provideOptimus({ theme: { preset: Aura } })` into your application config.

The migration can also be run directly:

```bash
ng generate @openng/optimus-ui:migrate-from-primeng            # options: --skip-install, --force
```

Projects on PrimeNG v20 or older: upgrade to PrimeNG v21 first, then migrate.
