Use the public reference to browse endpoints, schemas, and examples from `main`. On your installed server, open `/docs/` to send requests to that server. Its `/openapi.yaml` describes the installed build and is the right input when generating a compatible client.

| Reference | Where to open it |
| --- | --- |
| Public Swagger UI | [API reference from main](https://provenance-emu.com/emulator-content-server/) |
| Interactive Swagger UI | `/docs/` on your server, for example [http://127.0.0.1:8473/docs/](http://127.0.0.1:8473/docs/) |
| Installed OpenAPI contract | `/openapi.yaml` on your server, for example [http://127.0.0.1:8473/openapi.yaml](http://127.0.0.1:8473/openapi.yaml) |
| Development OpenAPI contract | [OpenAPI YAML on main](https://raw.githubusercontent.com/Provenance-Emu/emulator-content-server/main/packages/protocol/openapi/openapi.yaml) |

## Explore an installed server

In the web or desktop interface, open **Settings → Server status → API and documentation** for links to the connected server and this wiki.

1. Open `/docs/` on the server you want to use. Start with `GET /api/v1/capabilities` to see the protocol version and enabled features.
2. For operations that require sign-in, enter a valid token in **Authorize**. Use a credential with the access the operation needs. The installed Swagger UI keeps authorization in memory for the page session.
3. Expand an operation and select **Try it out**. Use IDs returned by your server. Use HTTPS for remote requests with credentials. [REST examples](https://github.com/Provenance-Emu/emulator-content-server/wiki/REST-Examples) · [Remote access](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/operations/remote-access.md)

## Find an operation

| If you need to… | Start with… |
| --- | --- |
| Discover a server | `GET /health`, `GET /api/v1/capabilities`, and `GET /api/v1/systems` |
| Sign in, share access, or pair a device | `/api/v1/auth`, `/api/v1/access`, `/api/v1/guest-grants`, `/api/v1/device-tokens`, and `/api/v1/device-pairing` |
| Approve a new device request and show its PIN or QR | `GET /api/v1/device-pairing/requests` and `POST /api/v1/device-pairing/requests/{id}/approve`. [Device pairing](Device-Pairing) |
| List visible libraries or browse a collection | `GET /api/v1/browse-libraries` and `GET /api/v1/browse` |
| Check game companions | `GET /api/v1/sources/{sourceId}/companions` and `GET /api/v1/items/{itemId}/companions` |
| Manage accounts, roles, or libraries | `/api/v1/users`, `/api/v1/libraries`, library members, and item access |
| Manage uploaded games and associated files | `/api/v1/items`, `/api/v1/uploads`, `/api/v1/files`, and `/api/v1/changes` |
| Register or maintain server folders | `/api/v1/roots`, `/api/v1/root-summaries`, `/api/v1/storage-locations`, and folder watch or organization policies |
| Check file and lookup progress | `GET /api/v1/library-jobs/overview`, then `GET /api/v1/library-jobs/{jobId}` |
| Improve a game lookup or organize existing files | `PUT /api/v1/sources/{sourceId}/matches/lookup-hints`, `/api/v1/matching/plugins`, and `/api/v1/sources` |
| Install a browser player or check server administration | `/api/v1/player`, `/api/v1/plugins`, `/api/v1/server/updates`, and `/api/v1/audit` |
| Set up cleanup hosts, review runs, or issue scoped credentials | `/api/v1/workflow-hosts`, `/api/v1/workflow-runs`, and `/api/v1/investigators` |
| Run a scoped investigation | `/api/v1/investigator/libraries`, `/api/v1/investigator/runs`, and `/api/v1/investigator/diagnostics` |
| Issue read-only WebDAV credentials | `/api/v1/webdav-credentials`. Use the separate [WebDAV guide](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/webdav.md) to mount `/dav/`. |

The Swagger operation list is the full reference. Some operations depend on server settings and caller permissions. For client generation, use the server origin as the base URL since generated paths already include `/api/v1`. [Client integration and SDKs](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/protocol/client-integration.md) · [Protocol versioning](https://github.com/Provenance-Emu/emulator-content-server/blob/main/docs/protocol/versioning.md)
