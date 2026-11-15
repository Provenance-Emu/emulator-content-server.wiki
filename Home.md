Emulation Server shares a library of games, saves, screenshots, artwork, and system files with Provenance, iCube, iFly, and other clients. Use the web interface or desktop app to manage a library. Use the REST API to connect another client. Manic EMU can browse and download games over the LAN through the optional RomM gateway.

## Get started

1. Choose the desktop app, standalone server, or Docker installation. [Nightly builds and installers](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/nightly-builds.md) · [Source and Docker setup](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/install.md)
2. Open `/ui/` on your server. A default local install uses [http://127.0.0.1:8473/ui/](http://127.0.0.1:8473/ui/). Complete the one-time owner setup, create a library, then scan an existing server folder or upload files from your device. [Library browser guide](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/library-browser.md)
3. Connect an emulator app to the same server origin. Use the server's `/docs/` for interactive REST requests or open the public API reference to explore operations and examples. [API reference](https://github.com/Provenance-Emu/emulator-content-server/wiki/API-Reference) · [REST examples](https://github.com/Provenance-Emu/emulator-content-server/wiki/REST-Examples)

## Manage a server

| Task | Guide |
| --- | --- |
| Pair an emulator app with a PIN or QR | [Device pairing](Device-Pairing) |
| Browse shared games in Manic EMU | [Manic EMU setup](Manic-EMU) |
| Use the desktop app | [Desktop installation](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/desktop-install.md) |
| Reach the server on another network | [VPN and HTTPS setup](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/remote-access.md) |
| Back up or move your library | [Backup and restore](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/backup-restore.md) |
| Browse files from Finder or another WebDAV client | [Read-only WebDAV](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/webdav.md) |
| Play supported games in your browser | [Browser player setup](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/web-emulation-plugins.md) |
| Review metadata and cleanup suggestions | [Library cleanup](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/ai-cleanup.md) · [MCP investigator](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/mcp-investigator.md) |

Include your server build, platform, steps to reproduce, and any request ID when reporting a problem. Keep tokens, private library files, and the database out of reports. [GitHub issues](https://github.com/Provenance-Emu/emulator-content-server/issues)
