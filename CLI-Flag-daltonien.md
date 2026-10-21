# `--daltonien`

**Status:** 📋 Planned (#55) — accepted but has no effect yet

Use a colour-blind-friendly palette.

## Usage

```bash
transf-orm --daltonien <command> ...
```

## Behavior

The flag is parsed and stored in `GlobalConfig::daltonien` (`crates/core/src/config.rs`), but
neither mode reads it yet. Its behavior is implemented by #55, which will complete this page.

---

← [CLI](CLI#global-flags)
