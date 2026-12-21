# Design notes

Why crew-watch is built the way it is. Nothing here is needed to *use* the tool
— see the [README](../README.md) for that.

crew-watch is a companion to
[firstmate](https://github.com/kunchenguid/firstmate) (upstream): the `TASK` and
`STATE` columns are read from a firstmate home. Those file formats are an
external contract owned by firstmate, which is why every read of them is
optional and best-effort — see [Robustness rules](#robustness-rules).

## Pure logic, separated from I/O and from rendering

Every non-trivial decision lives in a pure function with fixture-driven tests;
`src/ui.rs` is a thin mapper from those results to ratatui widgets, and the only
I/O is a single `/proc` pass plus a handful of small best-effort file reads.

| Module | Responsibility |
|--------|----------------|
| `src/fleet.rs` | the library entry point: `Sampler` runs one refresh (fleet reload, snapshot, sessions, resolution) and returns a serializable `FleetSample` |
| `src/procfs.rs` | pure `/proc` parsers + `collect()`, which reads `/proc` exactly once per tick |
| `src/detect.rs` | the `AGENT_KINDS` detection table, candidate extraction, and subtree aggregation into sessions |
| `src/meta.rs` | firstmate `state/*.meta` record parsing |
| `src/titles.rs` | task titles from `data/backlog.md` and `data/<task>/brief.md`, and the backlog's entries (markers, note, `estimate=<N>m`) |
| `src/taskinfo.rs` | the layered `TASK` resolution |
| `src/activity.rs` | `STATE` classification from the status verb and the turn record, and the whole status log (verb, stamp, decision key, text per line) |
| `src/gate.rs` | firstmate `state/<stem>.gate-pass` local-gate marker parsing |
| `src/ledger.rs` | firstmate's fleet activity ledger, read incrementally as it grows |
| `src/prpoll.rs` | firstmate `state/<stem>.pr-poll` merge-poll sidecar parsing |
| `src/model.rs` | `--model` extraction from argv |
| `src/project.rs` | git-repository project name from a working directory |
| `src/quota.rs` | quota report parsing and the background poller |
| `src/openrouter.rs` | the OpenRouter reader (`openrouter` feature): HTTPS client, the management key's four requests and the harness key's one, bucket sums, and the merged quota fetch |
| `src/harness_key.rs` | where each detected harness keeps its OpenRouter key, read-only (`openrouter` feature) |
| `src/quota_row.rs` | the pure quota-row builder |
| `src/quota_dialog.rs` | provider-selection dialog as a state machine over key codes |
| `src/about.rs` | about overlay: key semantics, wrapped content and centered geometry |
| `src/config.rs` | the `key=value` config file |
| `src/agent_cols.rs` | agent-table column geometry and per-value fitting |
| `src/format_util.rs` | human-readable formatting, bars, reset labels |
| `src/app.rs` | the TUI's state: a `Sampler` plus quota and overlay state |
| `src/ui.rs` | rendering |

Every module in the table is part of the `crew_watch` library except the
terminal ones — `quota_row`, `quota_dialog`, `about`, `agent_cols`, `app` and
`ui` — which live in the binary behind the default `tui` feature. The library answers "what is running and what is it doing" and
keeps the small text-fitting helpers its modules own (STATE glyphs, bars,
task-line fitting); widgets, layout and terminal I/O are the binary's.

Several of these modules carry a header comment stating a contract that is easy
to break from the outside; `src/agent_cols.rs` and `src/quota_row.rs` in
particular are worth reading before touching layout.

## Resource cost

`/proc` is read exactly once per refresh: one directory scan, a `stat`,
`cmdline` and `cwd` read per pid, and the system files (`/proc/stat`,
`/proc/meminfo`, `/proc/loadavg`, `/proc/uptime`). The firstmate home — a
handful of small files — is re-read on the same tick.

That re-read is deliberate and load-bearing. Reading task records once at launch
would make a long-running `crew-watch` drift: tasks started later would never
get a title, and a worker directory recycled into a new task would keep showing
the previous occupant's label. Re-reading every tick costs a few small file
reads and keeps the table honest.

The quota fetch is the one thing that is *not* on the tick path. It shells out
to another tool that takes the better part of a second even when cached, and can
stall on the network, so it runs on a background thread at its own cadence with
a 10s kill-timeout and hands results over a channel that the main loop drains
without blocking. Every failure leg reduces to "no fresh quota data", never to a
stalled or dead monitor.

The OpenRouter reader runs on the same thread, side by side with quota-axi and
under the same 10s bound: a management key costs four requests per fetch, a
harness's key one, no key none. The four run in sequence, each with a share of
the bound held back for it (`/key` 3s, `/keys` 2s, `/credits` 2s, the spend
query 3s; unused time passes on to the later ones), so one stalled request
costs its own part of the line and not the parts after it.

## OpenRouter

**HTTP client.** ureq with rustls and ring, behind the `openrouter` feature, so
a library user who builds without default features compiles no HTTP or TLS
code. ring's C code is why the default-feature darwin checks run on the macOS
CI job rather than as a cross-check from Linux. The agent is built for one
purpose: `https` only, one fixed host, redirects off, proxies from the
environment off, a size cap on every body, and status codes treated as data.

**Spend per model is summed here.** `POST /analytics/query` is asked for minute
buckets (`1h`) or hour buckets (`1d`, `1w`) over the window ending at the
fetch, and crew-watch adds the buckets up per model. A single total per model
would be a smaller answer, but bucketed data is the documented path to data
finer than a day; how a bucket-less total treats a range starting mid-day is
not documented. A range starting mid-bucket may count that bucket whole, so the
far edge is off by at most one bucket. A truncated answer is marked partial.

**The harness key lookup** (`src/harness_key.rs`) has one row per runtime of the
detection table, enforced by a test, so adding a runtime forces the question of
where its key lives. Its rules are in the module header: a key is used only
where its harness would send it to OpenRouter (the base-URL rule), commands are
never run, environment references are followed only as a whole value, and
files are read fresh and capped. The key reaches only the reader, inside the
redacting `OpenRouterKey`; callers get a `LookupOutcome` naming the harness and
the kind of source.

**Which harness.** In the TUI, the harness of the session whose working
directory is the firstmate home (the longest-running of several), recomputed
after every tick and read by the poller at each fetch. A library caller passes
the runtime id itself.

## Robustness rules

- A `/proc` entry that vanishes mid-read is skipped. Processes disappearing
  under the scan is the normal case, not an error.
- Every firstmate file is optional. Missing, unreadable or malformed input
  degrades exactly one signal (a title, a state glyph) and never fails a
  refresh.
- OpenRouter answers are read the same way: numbers may arrive as numeric
  strings, `null` is "none", and each part of a fetch fails alone (a refused
  analytics query still leaves the limit). A failure becomes a fixed phrase
  that names its kind (`timed out`, `no connection`, `OpenRouter error 503`; the
  list is in `src/openrouter.rs`'s header); no response body or transport error
  text is relayed, so nothing an answer echoes back can reach the screen.
- The quota payload is parsed schema-tolerantly: unknown fields are ignored,
  optional ones default, and an unrecognised schema version is not fatal. An
  additive upstream change keeps working; a genuinely broken payload reports the
  version it saw.
- Firstmate's turn record is only trusted when its generation token matches the
  armed generation. A stale incarnation classifies as *unknown*, never as idle —
  showing an agent as settled when it is mid-turn is the worse failure.

## Layout contracts

**Nothing wraps, nothing overflows, magnitudes are never truncated.** Numeric
cells are right-aligned, and ratatui truncates an over-width right-aligned line
from the *left* — which would silently drop the leading digits and turn
`1.4GiB` into something that reads as a much smaller number. Every numeric cell
is therefore pre-fitted to its column width by `src/agent_cols.rs`, shortening
by unit and precision (`848.6MiB` → `849MiB` → `849M`) instead of by
truncation.

**The task line shortens, the project prefix survives.** Under width pressure
the title is what gives; only when the column cannot hold the whole prefix does
the prefix itself ellipsize, from the right. The prefix is the project name, or
`project [yolo]` for a `yolo=on` task (`taskinfo::task_prefix`), so the marker
outlives the title but is cut before the project name.

**Quota rows share a grid.** Multiple provider rows use common column positions
so the bars stack. Alignment is the first fidelity dropped on a narrow terminal;
below that each row degrades through the same width ladder a single row uses,
and a lone provider is never padded for a column no other row needs. This
applies to the TUI only — `--once` output stays bar-free and unaligned so it
remains easy to script against.

**Window order is canonical, not source order.** Quota windows always render
`session`, then `week`, then the rest alphabetically by displayed label.
Classification is by the displayed label, so a new provider whose windows are
labelled the same way falls into order with no per-provider special-casing.

## The STATE glyphs

Every glyph must be a single scalar with East Asian Width = Wide and default
emoji presentation — no variation selector (U+FE0F), no ZWJ sequences. The
reason is that three layers disagree about the width of a VS16 sequence:
ratatui measures spans with a VS16-aware unicode-width, truncates through a
VS16-blind one, and the terminal advances by the base character's `wcwidth`. A
glyph like 🛠️ is measured as 2, 1, and 1-or-2 by those three, which shears the
whole column grid. A test pins the invariant, so a glyph that violates it fails
CI rather than the layout.

`--once` uses words instead of emoji for the same family of reasons: on a plain
stream, grep-ability beats glyphs, and a word column keeps character count equal
to display width.

## Scope

The collector is a compile-time dual backend behind one `Snapshot` contract:
on Linux, `procfs::collect` reads `/proc` directly with zero extra
dependencies; on macOS, `macos::backend::collect` fills the same `Snapshot`
from the `sysinfo` crate. Everything downstream — detection, aggregation,
state-file parsing, rendering — consumes only the `Snapshot` types and is
platform-agnostic; the Linux reader itself is untouched by the macOS path.

The one contract macOS cannot honor natively is cumulative per-core tick
counters: sysinfo exposes per-core *usage %* only. So the macOS backend
fabricates `/proc/stat`-shaped `CpuLine`s — a pure accumulator
(`macos::convert::CpuAccum`) integrates usage% × elapsed × hz per core
between ticks, and the usual Linux delta math downstream then reproduces
exactly what sysinfo sampled: per-core meters render the sampled usage, and
session CPU% keeps the one-core-= 100% convention on both platforms. CPU% on
the very first frame is 0 — there is no previous sample to diff against yet —
and becomes real from the second refresh onward.
