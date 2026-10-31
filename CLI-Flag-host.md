# `--host <host>`

**Status:** ✅ Implemented (#91)

Public hostname of the server, when clients reach it through another name than its bind
address (e.g. behind a reverse proxy). Server mode only.

## Usage

```bash
transf-orm --serveur --ip 0.0.0.0 --port 8080 --host api.example.com
```

```
Listening on http://0.0.0.0:8080
Public URL: http://api.example.com:8080
```

## Behavior

- Optional, no default. Without it, only the `Listening on` line is printed.
- Only builds the public URL printed at startup: it does not change the address the server
  binds to (see [`--ip`](CLI-Flag-ip)), and requests are accepted whatever their `Host`
  header. Checking the `Host` header is left to the reverse proxy.
- Requires [`--serveur`](CLI-Flag-serveur): `transf-orm --host example.com` prints an error
  and exits with status **2**.

## Implementation

- `ServerArgs::host` (`Option<String>`) in `crates/server/src/lib.rs`, copied into
  `ServerConfig::host`; `run` prints the public URL once the port is bound.
- Tests: `serveur_host_prints_public_url`, `conflicting_modes_exit_with_2` in
  `crates/transf-orm/tests/dispatch.rs`.

---

← [CLI](CLI#global-flags)
