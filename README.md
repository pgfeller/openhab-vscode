# openHAB for Visual Studio Code

[![GitHub Actions CI](https://github.com/openhab/openhab-vscode/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/openhab/openhab-vscode/actions/workflows/ci.yml)

The openHAB extension helps you edit openHAB configuration in Visual Studio Code. It supports the textual configuration file types `.items`, `.rules`, `.script`, `.sitemap`, `.things`, and `.persist`, and connects to an openHAB instance for live information and previews.

Install **openHAB** from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=openhab.openhab).

## Features

- Syntax highlighting, snippets, completions, and diagnostics for openHAB configuration files.
- Local language-server support, plus an optional connection to the language server on your openHAB server.
- Items and Things views backed by the openHAB REST API, including item states, Thing status, channels, and linked items.
- Create Items from Thing channels, create a rule or insert an Item into a sitemap from the Items view, and copy item or Thing details from the views.
- Item-state hovers and readable `Thread::sleep()` durations in the editor.
- Open the Basic UI sitemap preview, launch the openHAB console, and search the openHAB Community from VS Code.
- An openHAB file icon theme and snippets for common configuration patterns.

The REST-backed Items and Things views and related live completions and hovers can be disabled with `openhab.useRestApi`. Local language-server features do not require a REST connection.

## In action

Browse Things and channels, including their online status:

![Things Explorer showing Things, channels, and online status](docs/images/openhab-things.gif)

Insert an Item into a sitemap from the Items view:

![Inserting Items into a sitemap from the Items view](docs/images/openhab-sitemap-insert.gif)

Edit sitemap configuration and preview it in Basic UI:

![Editing sitemap configuration in the openHAB editor](docs/images/openhab-sitemap.gif)

## Configure a connection

Set the connection details in VS Code user or workspace settings. Use a URL with `https://` when your openHAB server uses TLS; otherwise the extension uses HTTP. Set the port to match your server.

```json
{
    "openhab.connection.host": "openhabian.local",
    "openhab.connection.port": 8080,
    "openhab.languageserver.remoteEnabled": false
}
```

For an authenticated REST API, configure `openhab.connection.authToken` with an openHAB API token. Basic authentication is also available through `openhab.connection.basicAuth.username` and `openhab.connection.basicAuth.password`. Do not put credentials or API tokens in shared or version-controlled settings files.

| Setting                                                                           | Purpose                                                                                                                       |
| --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `openhab.connection.host`                                                         | Host name, IP address, or URL of the openHAB server.                                                                          |
| `openhab.connection.port`                                                         | Port used to reach the openHAB server.                                                                                        |
| `openhab.connection.authToken`                                                    | API token for REST API authentication.                                                                                        |
| `openhab.connection.basicAuth.username` / `openhab.connection.basicAuth.password` | Optional Basic Authentication credentials.                                                                                    |
| `openhab.useRestApi`                                                              | Enables REST-backed Items and Things views and live Item features; enabled by default.                                        |
| `openhab.languageserver.remoteEnabled`                                            | Connects to the remote openHAB language server; enabled by default. Set to `false` to use local language-server support only. |
| `openhab.languageserver.remotePort`                                               | Port for the remote language server; defaults to `5007`.                                                                      |
| `openhab.itemCasing`                                                              | Naming style for generated Items: `camel` or `snake` (default `camel`).                                                       |
| `openhab.consoleCommand`                                                          | Command used by **Open openHAB console**. It requires `ssh` and an externally accessible openHAB console.                     |

See the [usage and configuration guide](docs/USAGE.md) for authentication, remote connections, language-server settings, and preview details.

## Development

Use Node.js 20 or later (the repository pins 20.12.0 with Volta). Install dependencies, compile, and run tests from the repository root:

```sh
npm install
npm run compile
npm test
```

Run `npm run lint` for linting. Press `F5` in the repository's VS Code workspace to launch the extension in an Extension Development Host. See [CONTRIBUTING.md](CONTRIBUTING.md) for contributor setup and [docs/release-workflow.md](docs/release-workflow.md) for maintainer release procedures.

## More information

- [openHAB documentation](https://www.openhab.org/docs/)
- [openHAB Community](https://community.openhab.org/)
- [Report an issue or request a feature](https://github.com/openhab/openhab-vscode/issues)
- [Changelog](CHANGELOG.md)
