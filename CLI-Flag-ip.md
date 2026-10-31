# `--ip <address>`

**Status:** ✅ Implemented (#91)

IP address the server listens on. Server mode only.

## Usage

```bash
transf-orm --serveur --ip 0.0.0.0     # every IPv4 interface (e.g. inside Docker)
transf-orm --serveur --ip ::1         # IPv6 loopback
```

## Behavior

- Default: `127.0.0.1`, so the server is only reachable from the local machine. Use
  `0.0.0.0` (or `::`) to accept connections from the network.
- Accepts an IPv4 or IPv6 address, not a hostname: an invalid value prints an error and
  exits with status **2**.
- Requires [`--serveur`](CLI-Flag-serveur): `transf-orm --ip 127.0.0.1` prints an error and
  exits with status **2**.

## Implementation

- `ServerArgs::ip` (`IpAddr`) in `crates/server/src/lib.rs`, copied into
  `ServerConfig::ip`.
- Tests: `invalid_ip_exits_with_2`, `serveur_host_prints_public_url`,
  `conflicting_modes_exit_with_2` in `crates/transf-orm/tests/dispatch.rs`.

---

← [CLI](CLI#global-flags)
