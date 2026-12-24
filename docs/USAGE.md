---
layout: documentation
title: openHAB VSCode Extension
source: https://github.com/openhab/openhab-vscode/blob/master/docs/USAGE.md
description: 'The openHAB vscode extension provides useful features for configuration and maintenance of your openHAB environment.'
---

## Configuration

Add the extension settings to your VS Code user or workspace settings. For details on editing settings, see the [VS Code Settings documentation](https://code.visualstudio.com/docs/getstarted/settings).

### Connection settings

- `openhab.connection.host`: the openHAB server host name, IP address, or URL. Use `https://` in the URL when the server uses TLS; otherwise the extension uses HTTP.
- `openhab.connection.port`: the port used to reach the server.
- `openhab.connection.authToken`: an openHAB API token for REST API authentication.
- `openhab.connection.basicAuth.username` and `openhab.connection.basicAuth.password`: optional Basic Authentication credentials.

Do not place API tokens or passwords in shared or version-controlled settings files.

### Local connection example

```json
{
    "openhab.connection.host": "localhost",
    "openhab.connection.port": 8080
}
```

The host may also be an IP address or a DNS name, for example `openhabian.local`.

### REST API integration

The REST API connection is enabled by default. It provides the Items and Things views, Item completions, and live Item information on hover. To use the extension without these REST-backed features, set:

```json
{
    "openhab.useRestApi": false
}
```

### openHAB API token authentication

1. [Generate an API token for your user](https://www.openhab.org/docs/configuration/apitokens.html).
2. Set it as `openhab.connection.authToken` in your VS Code user settings.
3. Keep `openhab.connection.basicAuth.password` unset when using a token.
4. Reload the VS Code window if the connection does not refresh automatically.

### openHAB REST API and SSL Certificates

It generally is a good practise to secure connection to your openHAB using SSL/TLS.
A key part with SSL is checking the certificate for validity.
VSCode's underlying [ELECTRON](https://electronjs.org/) framework does validation and uses OS's underlying certificate trust infrastructure.
So if connecting to your openHAB instance works using your browser, in most cases REST API connection should work too.

In some cases you might get this error message:

![Error while connection to openHAB REST API. unable to verify the first certificate](images/openhab-error-rest-first-certificate.png)

This is because the certificate itself might be valid but isn't signed by a root authority.
It might have a certificate chain to root authority behind it which ELECTRON doesn't know of, so it rejects the certificate.
So you have to configure your server to hand out complete certificate chain so ELECTRON will accept it.

There are two ways to do this, explained in following chapters.
Restart your webserver and VSCode afterwards to apply these changes.

#### Getting Certificate Chain using Tools

If you have OpenSSL available (e.g. _Git Bash_ has it), you can do a

```bash
openssl s_client -connect openhabianpi.local:8443 -showcerts
```

to show certificate chain.
If you happen to have Firefox installed, you can use _Tools -> Page Info -> Security -> [View Certificate]_ to show certificate chain and about at middle of the page have a link **\*Download** PEM (chain)\* which includes coplete certificate chain.

Make sure that these certificates are correct ones (so you didn't fall for a man-in-the-middle) before setting the new certificate file on your webserver.

#### Setting up Certificate Chain Manually

Basically it's doing a

```bash
cat www.example.com.crt bundle.crt > www.example.com.chained.crt
```

and using `www.example.com.chained.crt` on your server as certificate.
Make sure to chain certificates in the correct order, starting from certificate for your domain up to the certificate for your root authority.

Details can be found in [nginx documentation »Configuring HTTPS servers« chapter »SSL certificate chains«](https://nginx.org/en/docs/http/configuring_https_servers.html#chains)

## Language server

The extension starts a local language server for openHAB files. It also connects to the language server on the configured openHAB server by default.

Set `openhab.languageserver.remoteEnabled` to `false` to disable the remote connection while keeping local language-server support. The remote connection uses `openhab.connection.host` and, by default, port `5007`; override the port with `openhab.languageserver.remotePort`:

```json
{
    "openhab.languageserver.remoteEnabled": false,
    "openhab.languageserver.remotePort": 5007
}
```

## Accessing remote openHAB

Remote services such as myopenHAB do not provide access to the configuration files on disk, which this extension needs for editing. If the remote REST API is reachable, the extension can still show Items and Things. The remote language server is not exposed through myopenHAB; local language-server support remains available.

The following configuration connects to the remote REST API:

```json
{
    "openhab.connection.host": "https://home.myopenhab.org",
    "openhab.connection.port": 443,
    "openhab.languageserver.remoteEnabled": false
}
```

If the remote REST API requires authentication, configure an API token or Basic Authentication in user settings. Keep credentials out of version-controlled workspace files.

## Sitemap preview with Basic UI

openHAB VS Code Extension allows you to preview the [sitemap structure](https://www.openhab.org/docs/configuration/sitemaps.html) in the [Basic UI](https://www.openhab.org/docs/configuration/ui/basic/) running on your openHAB server instance.

If you have a sitemap file active in your editor and open Basic UI (`Ctrl + Alt + O` or editor title icon), you'll land directly on the sitemap you're working on.

![Intelligent sitemap preview](images/openhab-sitemap.gif)

You need to have openHAB server running in order to preview changes.
The extension assumes that you access your openHAB config files from either:

Samba share (e.g. `\\OPENHABIANPI\openHAB-conf\`)
Local folder (e.g. `c:\openhab\configuration`)

## Quick openHAB console access

![Quick openHAB console access](images/openhab-console.gif)

Run **Open openHAB console** from the Command Palette. You need:

- `ssh` installed on your environment
- Console exposed to the external interface
- `openhab.connection.host` configured for the openHAB server
- `openhab.consoleCommand` configured for your console access (the default command uses SSH)

For example, set the command to attach to the console and follow logs:

```json
{
    "openhab.consoleCommand": "ssh openhab@%openhabhost% -p 8101 -t 'log:tail'"
}
```
