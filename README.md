# Netrunner 🚀

A fast, cyberpunk-styled internet **speed test & network diagnostics** toolkit in Rust — as a terminal app, a desktop app, and an embeddable library.

[![crates.io](https://img.shields.io/crates/v/netrunner_cli?label=netrunner_cli)](https://crates.io/crates/netrunner_cli)
[![core docs](https://img.shields.io/docsrs/netrunner-core?label=netrunner-core%20docs)](https://docs.rs/netrunner-core)
[![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](LICENSE)
[![Audit](https://github.com/sorinirimies/netrunner/actions/workflows/security.yml/badge.svg)](https://github.com/sorinirimies/netrunner/actions/workflows/security.yml)
[![Fuzz](https://github.com/sorinirimies/netrunner/actions/workflows/fuzz.yml/badge.svg)](https://github.com/sorinirimies/netrunner/actions/workflows/fuzz.yml)

```
┌ netrunner-core ┐        the engine — no UI, embeddable
│  speed test    │──┬──▶  netrunner_cli   (Ratatui TUI)
│  diagnostics   │  └──▶  netrunner       (Zed GPUI desktop app)
│  history       │
└────────────────┘
```

All network logic lives in one framework-free core crate; both front-ends
subscribe to the same progress-event stream, so behaviour is identical across
the terminal and the desktop.

## Preview

| Speed test | Statistics dashboard | History |
|------------|----------------------|---------|
| ![speed test](crates/netrunner-cli/examples/vhs/target/speed-test.gif) | ![statistics dashboard](crates/netrunner-cli/examples/vhs/target/statistics-dashboard.gif) | ![history](crates/netrunner-cli/examples/vhs/target/history.gif) |

## Install

```sh
cargo install netrunner_cli     # terminal app  → `netrunner_cli`
cargo install netrunner         # desktop app   → `netrunner`
cargo add netrunner-core        # embed the engine in your own project
```

---

## Terminal app — `netrunner_cli`

```sh
netrunner_cli                 # interactive menu
netrunner_cli -m speed        # run a speed test
netrunner_cli -m diag         # network diagnostics
netrunner_cli -m full         # speed test + diagnostics
netrunner_cli --history       # statistics dashboard (pie charts)
netrunner_cli --json          # machine-readable output (no TUI)
```

| Flag | Description | Default |
|------|-------------|---------|
| `-m, --mode` | `speed`, `diag`, `history`, `full`, `servers` | `speed` |
| `-s, --server` | Custom test server URL | auto |
| `-t, --timeout` | Per-test timeout (seconds) | `30` |
| `-d, --detail` | `basic`, `standard`, `detailed`, `debug` | `standard` |
| `-j, --json` | JSON output, skip the TUI | off |
| `-n, --no-animation` | Disable animations | off |

Live download/upload bandwidth graphs render while the test runs, followed by a
results panel and — with `--history` — a full-screen dashboard of pie charts.

### Live dashboard & history charts

In an interactive terminal the speed test runs in a full-screen live dashboard built from the
author's ratatui widgets: [`tui-spinner`](https://crates.io/crates/tui-spinner) (activity bar and
phase tracker), [`tui-chart`](https://crates.io/crates/tui-chart) (live throughput line chart,
gauges, latency sparkline) and [`tui-nuances`](https://crates.io/crates/tui-nuances) themes
(`NETRUNNER_THEME=<name>`, `t`/`T` to cycle). `--no-animation` or a non-TTY keeps the classic
line output.

`netrunner_cli --history` shows your history as a speed-over-time `tui-chart` line chart with
sparklines and gauges; press `v` to switch to the `tui-piechart` speed-tier distribution.

## Web dashboard — `netrunner-web`

`cargo run -p netrunner-web` serves a [Topcoat](https://crates.io/crates/topcoat) dashboard with a
live chart streamed over server-sent events. See [crates/netrunner-web](crates/netrunner-web/README.md).

### Workbench (`netrunner_cli --tui`)

A persistent tabbed app that stays open between tests:

| Tab | Contents | Built with |
|-----|----------|-----------|
| ⚡ Test | live throughput chart, gauges, latency under load (bufferbloat grade), latest result | `tui-chart`, `tui-spinner`, `tui-rating` |
| 📈 History | speed-over-time chart, sparklines, tier distribution (`v`), export (`e`) / import (`i`) | `tui-chart`, `tui-piechart` |
| 📁 Files | pick a history `.json` to import | `tui-file-explorer` |
| ⚙ Settings | animations, auto-run, timeout, history size (auto-saved) | `tui-checkbox`, `tui-slider` |

`Tab`/`1-4`/`F1-F4` switch tabs, `t`/`T` cycle `tui-nuances` themes, `?` shows help.

## Desktop app — `netrunner`

A [Zed **GPUI**](https://www.gpui.rs/) desktop app that runs the same engine and
draws **live download/upload bar charts** as the test progresses, plus a summary
of ping, throughput, connection quality, location, ISP and server.

```sh
cargo run -p netrunner        # from a clone
netrunner                     # after `cargo install netrunner`
```

> The GUI needs a GPUI-capable platform (macOS, or Linux with the usual
> Vulkan/Wayland/X11 libraries; Windows is not supported). The core engine and
> TUI are fully headless.

## Library — `netrunner-core`

Framework-free engine with **no UI dependencies**. Drop it into any async Rust
project to measure connections, run diagnostics, or persist history.

```rust
use netrunner_core::{SpeedTest, TestConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let test = SpeedTest::new(TestConfig::default())?;
    let r = test.run_full_test().await?;

    println!("↓ {:.1} Mbps  ↑ {:.1} Mbps  ping {:.0} ms  [{}]",
        r.download_mbps, r.upload_mbps, r.ping_ms, r.quality);
    Ok(())
}
```

### Stream live progress

The engine is UI-agnostic: pass a Tokio channel and it emits
[`TestEvent`]s (location, server selection, download/upload samples, latency,
completion) that you render however you like.

```rust
use netrunner_core::{SpeedTest, TestConfig, TestEvent};
use tokio::sync::mpsc;

let (tx, mut rx) = mpsc::unbounded_channel::<TestEvent>();
let test = SpeedTest::with_events(TestConfig::default(), Some(tx))?;

tokio::spawn(async move { let _ = test.run_full_test().await; });

while let Some(event) = rx.recv().await {
    if let TestEvent::DownloadSample { mbps, .. } = event {
        println!("download: {mbps:.1} Mbps");
    }
}
```

### Diagnostics & history

```rust
use netrunner_core::{HistoryStorage, NetworkDiagnosticsTool, TestConfig};

// Gateway, DNS, route, IPv6, interface
let diag = NetworkDiagnosticsTool::new(TestConfig::default())
    .run_diagnostics().await?;

// Embedded redb store with rolling statistics
let store = HistoryStorage::new()?;
store.save_result(&result)?;
let stats = store.get_statistics()?;
```

Public surface: `SpeedTest`, `TestConfig`, `TestEvent`, `NetworkDiagnosticsTool`,
`HistoryStorage`, `SpeedTestResult`, `ConnectionQuality`, and more — see
[docs.rs/netrunner-core](https://docs.rs/netrunner-core).

---

## How it works

- **Throughput** — measured against Cloudflare's anycast speed backend
  (`speed.cloudflare.com`) so every one of the ~50 parallel connections
  actually transfers data; uses a lock-free counter, excludes the TCP
  slow-start warmup, and reports a trimmed **sustained** rate (comparable to
  speedtest.net). Supports gigabit+; a genuine failure reports 0 rather than a
  misleading floor.
- **Server selection** — IP geolocation (5 providers with failover) → dynamic
  server discovery → Haversine distance + latency scoring → best server, used
  for **latency/ping**.
- **Diagnostics** — gateway, DNS servers & response time, route hops, IPv6,
  interface.
- **History** — embedded [redb](https://crates.io/crates/redb) database with
  30-day retention and per-run statistics.

## Data & settings

Both apps share the same files under your config dir (`~/.config/netrunner/` on
Linux, `~/Library/Application Support/netrunner/` on macOS):

| File | Format | What |
|------|--------|------|
| `netrunner_history.db` | redb (binary) | speed-test history — **shared by the TUI and GUI** so past runs show up in both |
| `settings.json` | JSON | user preferences (default server, timeouts, `auto_run`, `max_history`, …) — human-editable |

The desktop app lists recent runs with **download/upload trend charts**, has an
editable **Settings** panel (server preset, test size, timeout, detail level)
that writes straight to `settings.json`, an **Auto-run** toggle, and a **Clear
history** button. History is a proper time-series in redb; JSON is reserved for
small, editable settings. You can still export history to JSON via
`HistoryStorage::export_to_json`.

## Development

This is a Cargo workspace driven by a [`justfile`](justfile):

```sh
just build            # build everything
just run-tui          # run the terminal app
just run-gui          # run the desktop app
just test             # full workspace test suite
just release 1.2.3    # gate → bump → tag → push → publish (via CI)
```

| Crate | Package | Kind |
|-------|---------|------|
| `crates/netrunner-core` | `netrunner-core` | library (embeddable engine) |
| `crates/netrunner-cli` | `netrunner_cli` | binary (Ratatui TUI) |
| `crates/netrunner-gui` | `netrunner` | binary (Zed GPUI desktop) |

## License

Licensed under either the [MIT license](https://opensource.org/license/mit) or [Apache License 2.0](LICENSE), at your option.
