> **Moved.** This is now [`client/`](https://github.com/Noctorium/noctorium-frontends/tree/main/client) in [noctorium-frontends](https://github.com/Noctorium/noctorium-frontends), with its history. This repository is archived; its builds are in [noctorium-frontend-builds](https://github.com/Noctorium/noctorium-frontend-builds/releases).

# noctorium-client

Noctorium's wire for the Rust front-ends (Noctorium Rust, GTK, Tauri, Overlay): the connection to the player page's
`/api/live` on this computer, its parts as types, and the state they make. The contract is Noctorium-Base's
[`web/WIRE.md`](https://github.com/Noctorium/Noctorium-Base/blob/main/web/WIRE.md).

```toml
noctorium-client = { git = "https://github.com/Noctorium/noctorium-client" }
```
