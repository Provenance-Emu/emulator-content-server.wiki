Manic EMU can browse and download games from Emulation Server through the optional RomM compatibility gateway on your local network.

1. Start the [RomM gateway](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/romm-gateway.md) alongside Emulation Server. The gateway defaults to port `8474`. Bind it to your server's private LAN address for phone and tablet access.
2. In Emulation Server, open **Settings → Access → Guest grants**. Create a read-only grant for the library you want to share and copy the token.
3. In Manic EMU, open **Import → RomM** and enter the full address, including the scheme and port. Manic's setup form expects a private IPv4 address such as `http://192.168.1.50:8474`.
4. Leave **Username** blank and paste the read token into **Password / API Key**. Connect, choose a platform, and select a game.

If Manic reports a connection error, check **Settings → Privacy & Security → Local Network** on the device. You can check reachability by opening the gateway's `/health` URL in Safari. The gateway supports browse, search, and downloads. Save sync is pending.
