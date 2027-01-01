# NKS WebDev Console Plugins

[![CI](https://github.com/nks-hub/webdev-console-plugins/actions/workflows/ci.yml/badge.svg)](https://github.com/nks-hub/webdev-console-plugins/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/nks-hub/webdev-console-plugins?label=release)](https://github.com/nks-hub/webdev-console-plugins/releases)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4)](https://dotnet.microsoft.com/)
[![Plugins](https://img.shields.io/badge/plugins-16-blue)](#plugins)

> Official plugins for [NKS WebDev Console](https://github.com/nks-hub/webdev-console). Each plugin ships as an independently versioned `.zip` artifact published to GitHub Releases and indexed through [`wdc-catalog-api`](https://github.com/nks-hub/wdc-catalog-api) so the WDC daemon can install and upgrade plugins at runtime without re-installing the whole app.

**Writing a new plugin?** Start with **[`docs/PLUGIN-API.md`](./docs/PLUGIN-API.md)**: `IWdcPlugin` interface reference, SDK helpers, DI + cross-ALC pattern, and a `Hello, plugin!` walkthrough.

## Features

- 🧩 **16 plugins** - Apache, Nginx, Caddy, PHP, MySQL, MariaDB, PostgreSQL, Redis, Mailpit, SSL (mkcert), Composer, Cloudflare, Node, Hosts, NksDeploy, LocalRsync
- 🧱 **Isolated load contexts** - each plugin runs in its own `AssemblyLoadContext`, so plugins can depend on different DLL versions
- 🔌 **REST endpoints per plugin** - a plugin can expose `/api/plugin/<id>/*`, mounted by the daemon's reverse proxy with auth + logging
- 🎨 **UI contributions** - plugins register sidebar nav entries, dashboard cards, per-site tabs, and config editors via `PluginUiDefinition`
- 🔄 **Lifecycle hooks** - validate / start / stop / reload for long-running service processes (Apache, MySQL, …) with health telemetry
- 📝 **Scriban config generation** - per-site vhost, php.ini, fpm.conf and cloudflared config from templates
- 📡 **SSE event stream** - plugins emit metrics, logs and validation progress consumed by the Electron UI
- 🔍 **Dynamic discovery** - the daemon loads plugin DLLs from its runtime directory at startup
- 🏷️ **Per-plugin versioning** - every plugin has its own version in `plugin.json` and its own release tag, `<plugin id>-v<version>`

## Requirements

- .NET 9 SDK (for building)
- NKS WebDev Console daemon ≥ 0.2.0
- `NKS.WebDevConsole.Plugin.SDK` and `NKS.WebDevConsole.Core` NuGet packages from the [latest webdev-console release](https://github.com/nks-hub/webdev-console/releases/latest) (for building)

## Installation

The NKS WebDev Console installer already contains the plugins in this repository. Other plugins from the catalog are installed at runtime.

### Via the WDC Electron UI

Switch to **Advanced** mode and open **Plugins**. The **Installed** tab turns plugins on and off, the **Marketplace** tab installs a plugin that is not part of the app. Restart the daemon to load a newly installed plugin.

### Via the WDC CLI

```bash
wdc plugins          # loaded plugins with version and state
wdc plugins --json   # the same as raw JSON
```

The CLI only lists plugins. Install and enable them in the UI or through the REST API.

### Via the REST API

`$PORT` and `$TOKEN` come from the [daemon port file](https://github.com/nks-hub/webdev-console#rest-api--auth). The marketplace response has the `downloadUrl` and `sha256` that the install call needs:

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:$PORT/api/plugins/marketplace

curl -H "Authorization: Bearer $TOKEN" \
     -X POST http://localhost:$PORT/api/plugins/install \
     -H 'Content-Type: application/json' \
     -d '{"id": "<plugin id>", "downloadUrl": "<downloadUrl>", "sha256": "<sha256>"}'

# after a daemon restart
curl -H "Authorization: Bearer $TOKEN" \
     -X POST "http://localhost:$PORT/api/plugins/<plugin id>/enable"
```

## Plugins

| Plugin | Purpose | Status |
|---|---|---|
| `NKS.WebDevConsole.Plugin.Apache`     | Apache 2.4 httpd lifecycle + vhost generator | Stable |
| `NKS.WebDevConsole.Plugin.Caddy`      | Caddy 2 web server                           | Stable |
| `NKS.WebDevConsole.Plugin.Cloudflare` | Cloudflare Tunnel integration                | Stable |
| `NKS.WebDevConsole.Plugin.Composer`   | PHP Composer manager + per-site package UI   | Stable |
| `NKS.WebDevConsole.Plugin.Hosts`      | `/etc/hosts` editor with WDC-marked section  | Stable |
| `NKS.WebDevConsole.Plugin.LocalRsync` | Deploy backend publishing a site to a local target via rsync | - |
| `NKS.WebDevConsole.Plugin.Mailpit`    | Local SMTP → web inbox                       | Stable |
| `NKS.WebDevConsole.Plugin.MariaDB`    | MariaDB server lifecycle                     | Stable |
| `NKS.WebDevConsole.Plugin.MySQL`      | MySQL server lifecycle                       | Stable |
| `NKS.WebDevConsole.Plugin.Nginx`      | Nginx web server                             | Stable |
| `NKS.WebDevConsole.Plugin.NksDeploy`  | Zero-downtime deployment for Nette apps via the nksdeploy CLI | - |
| `NKS.WebDevConsole.Plugin.Node`       | Node.js process manager                      | Stable |
| `NKS.WebDevConsole.Plugin.PHP`        | PHP-FPM per-version manager                  | Stable |
| `NKS.WebDevConsole.Plugin.PostgreSQL` | PostgreSQL server lifecycle (initdb, pg_ctl, pg_isready) | - |
| `NKS.WebDevConsole.Plugin.Redis`      | Redis server lifecycle                       | Stable |
| `NKS.WebDevConsole.Plugin.SSL`        | mkcert-based local SSL certs                 | Stable |

Each plugin directory except `LocalRsync` and `NksDeploy` has its own `README.md` with plugin-specific manifest metadata, configuration paths, emitted events, and REST endpoints.

## Plugin model

A WDC plugin is a .NET 9 class library that implements `IWdcPlugin` (defined in `NKS.WebDevConsole.Plugin.SDK`). The daemon discovers plugin assemblies at start-up, loads each in its own `AssemblyLoadContext`, and lets the plugin register services, lifecycle handlers, REST endpoints, and UI contributions.

Plugins cannot:

- Touch the daemon's SQLite directly (must go through `IPluginContext`)
- Share state with other plugins outside the shared types declared in `PluginLoadContext.SharedAssemblies`
- Run arbitrary code at assembly load: `Initialize` is the earliest lifecycle hook and it runs inside the plugin ALC

## Security

Plugin DLLs ship unsigned. Verify them via SHA-256 on the catalog entry until codesigning lands. Report vulnerabilities privately per [`SECURITY.md`](./SECURITY.md).

## Development

### Building locally

```bash
git clone https://github.com/nks-hub/webdev-console-plugins.git
cd webdev-console-plugins

# SDK packages from the latest webdev-console release
gh release download --repo nks-hub/webdev-console --pattern '*.nupkg' --dir .local-nuget

dotnet build NKS.WebDevConsole.Plugin.Apache -c Release \
  --source "$PWD/.local-nuget" --source https://api.nuget.org/v3/index.json
```

There is no solution file, so build one plugin directory at a time. The `--source` options replace the GitHub Packages feed from `nuget.config`, which needs a token with the `read:packages` scope.

The built plugin is in `NKS.WebDevConsole.Plugin.<Name>/bin/Release/net9.0/`. To try it, copy that output together with `plugin.json` to `build/plugins/NKS.WebDevConsole.Plugin.<Name>/` in a [webdev-console](https://github.com/nks-hub/webdev-console) checkout and start the daemon there with `dotnet run --project src/daemon/NKS.WebDevConsole.Daemon`.

### Repository layout

```
.
├── Directory.Build.props        # shared .NET build props (nullable, warnings)
├── NKS.WebDevConsole.Plugin.*/  # one directory per plugin (16×)
│   ├── *.csproj                 # .NET 9 class library
│   ├── plugin.json              # manifest (id, name, version, ui, permissions)
│   └── README.md                # plugin-specific docs
├── docs/
│   ├── PLUGIN-API.md            # core IWdcPlugin + SDK reference
│   ├── WRITING-A-PLUGIN.md      # step-by-step walkthrough
│   └── MANIFEST.md              # plugin.json schema
└── .github/
    ├── workflows/
    │   ├── ci.yml               # build-on-push
    │   ├── auto-release.yml     # plugin.json version bump → release of that plugin
    │   └── release.yml          # tag v* → all plugins in one GitHub Release
    └── dependabot.yml           # weekly nuget + github-actions bumps
```

### Shipping a release

Raise `version` in the plugin's `plugin.json` and push to `main`. The `Auto-release on version bump` workflow builds that plugin, creates the tag `<plugin id>-v<version>` (for example `nks.wdc.apache-v1.0.23`) and attaches its `.zip`. `wdc-catalog-api` picks up the new release on its next GitHub-releases refresh and exposes the new version at `/api/v1/plugins/catalog` so running WDC instances can offer the update in-app.

### Versioning

- Plugins are versioned and released separately. A plugin without a version bump gets no new release.
- The version in the release tag comes from `plugin.json`. The workflow skips a version that already has a release.

## Contributing

Contributions are welcome! For major changes, please open an issue first. Keep `dotnet build` green and add/update the plugin `README.md` if behavior changes. See [`docs/PLUGIN-API.md`](./docs/PLUGIN-API.md) for the plugin interface and [`docs/WRITING-A-PLUGIN.md`](./docs/WRITING-A-PLUGIN.md) for a step-by-step walkthrough.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: description'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Support

- 📧 **Email:** dev@nks-hub.cz
- 🐛 **Bug reports:** [GitHub Issues](https://github.com/nks-hub/webdev-console-plugins/issues)
- 🔗 **Main project:** [nks-hub/webdev-console](https://github.com/nks-hub/webdev-console)

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/nks-hub">NKS Hub</a>
</p>
