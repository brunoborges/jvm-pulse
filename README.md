# JVM Pulse

**Profile any Java project's garbage collection and flight-recorder telemetry —
right inside GitHub Copilot.**

JVM Pulse is a **canvas extension** for the
[GitHub Copilot app](https://docs.github.com/en/copilot/how-tos/github-copilot-app/working-with-canvas-extensions).
It can analyze GC logs and JFR recordings selected directly from disk, or run a
representative workload for the Java project in the current session. It analyzes
the results with Microsoft
[GCToolkit](https://github.com/microsoft/gctoolkit) and the JDK `jfr` CLI, and
visualizes everything — throughput, pauses, heap, allocations, hot methods — in
an interactive side panel. One click then asks Copilot to read the numbers and
recommend JVM tuning and code optimizations.

For new captures it is **Copilot-driven**: the extension doesn't hard-code how
to build or run your project. **New analysis → Profile this project** asks
Copilot to detect your build tool and JDK, launch a workload with the right
flags, and hand the artifacts back for analysis. It works with Maven, Gradle,
JMH, runnable jars, jbang scripts — any Java workload Copilot can start.

<details>
<summary><strong>📸 Preview the JVM Pulse dashboard</strong> — click to expand</summary>

![JVM Pulse dashboard](docs/dashboard.png)

</details>

## Requirements

The extension runs on your machine and shells out to:

- **A JDK 17+** on `PATH` (or via `JAVA_HOME`). The bundled jbang
  `GcLogAnalyzer.java` script is pinned to Java 17, and JVM Pulse drives jbang
  through that JDK when needed.
- **Use a JDK 21+ for full JFR analysis.** Top allocations, hot methods,
  exception sites, and the raw views report use `jfr view`, introduced in
  JDK 21. With a JDK 17–20 analysis tool, other JFR events are still extracted
  and the report explicitly warns that these views are unavailable.
- **The workload JVM can be older than the analysis JDK.** Standard JFR capture
  uses `-XX:StartFlightRecording` on JDK 11+. Analyzed GC logs can come from
  either unified logging (JDK 9+) or legacy JDK 8 GC log format. The portable
  CLI's automatic `run`/`attach` recipes require JDK 11+; capture legacy logs
  separately and use `ingest`.

For complete reports, point `JAVA_HOME` (or `PATH`) at a JDK 21+ when analyzing.
You can re-ingest an existing recording with the newer tool without rerunning
the workload. GC-only analysis still needs just JDK 17+.

The extension uses
**[jbang](https://www.jbang.dev/)** to run the bundled GCToolkit analyzer:

- If a native `jbang` is already installed (via `sdk install jbang`,
  `brew install jbang`, `curl -Ls https://sh.jbang.dev | bash`, …) it is used
  as-is.
- Otherwise, on first run the extension **lazily downloads a pinned jbang
  release into `~/.jvm-pulse` and drives it through your JDK** — no separate
  jbang install, and no `curl`/`unzip` needed (extraction uses the JDK's own
  `jar`). GCToolkit itself is then fetched once via the analyzer's inline
  `//DEPS`.

Tool paths are auto-resolved from `PATH`, `JAVA_HOME`, and common install
locations; inspect them with the `tool_status` canvas action.

## Install

JVM Pulse is a folder-based canvas extension for the GitHub Copilot app. Install
it either by cloning the repo into an extensions directory (below) or from the
Copilot app UI. Either way, reload your session afterwards and **JVM Pulse**
appears as an available canvas.

### Clone it (recommended)

From the root of your Java project:

```bash
git clone https://github.com/brunoborges/jvm-pulse.git .github/extensions/jvm-pulse
```

The extension loads automatically for GitHub Copilot app sessions in that repo. (You can
also add it as a git submodule, or just copy the files in.)

Cloning keeps you current: run `git pull` in the extension directory whenever you
want the latest release.

### From the Copilot app

Alternatively, install JVM Pulse straight from the UI:

1. In a session, open the right-side panel and click the **+** (add canvas
   extension) button, next to **Terminal**.

   ![Add canvas extension button](docs/install-1-add-button.png)

2. Choose **Import canvas from repo** (under *Discover more*).

   ![Import canvas from repo](docs/install-2-import-from-repo.png)

3. Paste this repository's URL: `https://github.com/brunoborges/jvm-pulse`
4. Pick an **install location**. We recommend **User scope (`~/.copilot`)** so the
   extension is available across all your projects. (Project scope drops it into
   `.github/`, and Session scope installs it for the current session only.)

   ![Install location](docs/install-3-location.png)

> **Keeping up to date:** this flow installs a *copy* of the `main` branch, so it
> won't pick up new releases automatically. To stay current instead, use the
> [clone method](#clone-it-recommended) above and `git pull` when you want updates.

## Use it as a portable CLI

Beyond the Copilot canvas, jvm-pulse's capture-and-analyze engine is also a
standalone CLI with zero Copilot dependency — usable from any coding agent,
or a bare CI step:

```bash
node bin/pulse.mjs run -- java -jar your-app.jar
```

prints a self-contained `report.html` you can open in a browser or attach
to a CI run. See `AGENTS.md` and `docs/agent-guide.md` for the full capture
recipes (attaching to an already-running JVM, containers, CI) and CLI
reference.

## Install the Claude Code plugin

Clone this repo into your Claude Code plugins directory (or add it via
Claude Code's `/plugin` marketplace flow, once published), and **JVM Pulse**
becomes available as a skill plus `/pulse:run`, `/pulse:attach`,
`/pulse:report`, `/pulse:compare`, `/pulse:sweep`, and `/pulse:analyze`
commands — thin wrappers over the same CLI described above.

## Usage

Open the **JVM Pulse** canvas and click **New analysis**:

- **Analyze files** selects a GC log, an optional JFR recording, and an optional
  source-code folder directly from disk. This works in Copilot sessions that are
  not attached to a repository. When source is provided, **Analyze with AI** can
  connect runtime symbols to concrete classes and methods.
- **Profile this project** asks Copilot to capture a fresh run from the
  repository attached to the current session.

```
[Run analysis] ──▶ Copilot builds + runs your workload with GC log + JFR
                                     │
                                     ▼
                   Copilot calls the jvm_pulse_ingest tool
                   with the gc.log / dump.jfr paths
                                     │
                                     ▼
       GCToolkit + jfr CLI analysis ──▶ canvas visualization
                                     │
                   [Analyze with AI] ──▶ Copilot reads the report
                                         and recommends tuning
```

You can also ask Copilot to call **`jvm_pulse_ingest`** with an existing
`gc.log`, `.jfr`, and optional source folder on disk.

> 📖 **See it end-to-end:** the [profiling walkthrough](docs/walkthrough.md)
> follows a real run — from **Run analysis** to a root-cause diagnosis, tuning
> recommendations, and a before/after **Compare** — with screenshots of each step.

### Actions & tools

- **`jvm_pulse_ingest`** *(agent tool)* — `{ gcLogPath, jfrPath?, sourcePath?, label?, command? }`.
  Analyzes a GC log + optional JFR recording and updates the canvas. Copilot
  calls this after running a workload, or you can point it at existing artifacts.
  Pass `command` with the exact launch command (including JVM flags) so the run's
  tuning is recorded and comparable.
- `run_analysis` *(canvas action)* — `{ hint?, jfrMaxSizeMb? }`. Injects the
  "build + run this project's workload with GC logging + JFR" request into the
  session; Copilot does the project-specific work.
- `analyze_with_copilot` *(canvas action)* — sends the latest report (with the
  full `report.json` + `jfr view` output attached) to Copilot for tuning advice.
- `load_results` — return the latest saved analysis without re-running.
- `tool_status` — resolved `jbang` / `jfr` paths.

## What it shows

- **Run history** — every ingested run is kept; pick any past run from the **Run**
  selector in the toolbar to view it again.
- **Compare** — toggle **Compare** and choose a baseline to see a metric-by-metric
  diff (throughput, pauses, allocation, heap, GC events) with colored deltas, plus
  a flag-level diff of the two runs' launch commands.
- **Command** — each run records the exact command and JVM flags used to launch
  the workload, shown in the report and diffed in Compare, so JVM tuning between
  runs is visible.
- **Verdict** — a plain-language GC health assessment with semantic status.
- **KPIs** — throughput %, p99 pause, allocation rate, peak heap, plus GC count,
  total/avg pause and runtime.
- **GC pause timeline** — every stop-the-world pause, colored by collection type.
- **Heap occupancy** — heap before/after each GC (GC log) and used/committed
  sampled by JFR.
- **GC cause breakdown** — collections per cause.
- **CPU load** — JVM user/system and machine-total utilization over the run.
- **Top allocations** — allocated volume by type (JFR object sampling).
- **Hot methods** — top self-time methods (JFR execution sampling), with your
  application code called out from JDK internals.
- **Lock contention** — threads blocked entering monitors, aggregated by lock
  class (JFR `jdk.JavaMonitorEnter`), so a hot lock stops hiding behind GC.
- **Safepoints** — time-to-safepoint synchronization latency (count, total, max,
  avg) that stop-the-world pauses attribute to neither GC nor your code.
- **Exceptions & errors** — throwables created during the run and the top throw
  sites, to catch exception storms.
- **Threads** — live thread population over the run (active vs. peak).
- **Slow I/O** — blocking socket/file operations over the JFR threshold, by
  endpoint/path, with bytes and count.
- **Environment** — JVM, collector, threads, workload label, GC log source.
- **`jfr view all-views`** — the raw JFR views report, inline.

## How the data is produced

1. **GC logging** — the workload JVM is launched with GC logging. Copilot picks
   the form that matches the detected JDK (unified `-Xlog:gc*:file=…` on JDK 9+,
   `-Xloggc` + `-XX:+PrintGCDetails` on JDK 8).
2. **Microsoft GCToolkit** — parses the GC log into per-collection events (pause,
   cause, heap before/after) and derives throughput, pause percentiles and
   allocation rate.
3. **JFR** — the JVM records a flight recording
   (`-XX:StartFlightRecording=maxsize=…M,filename=dump.jfr,settings=profile`).
   The `jfr` CLI extracts CPU load, heap samples, top allocations and hot methods
   (bounded server-side `jfr view` aggregations, safe for long recordings), plus
   lock contention, safepoints, exceptions/errors, thread population and slow
   socket/file I/O (aggregated from the corresponding events — all naturally
   bounded by the `profile` settings' thresholds), and a full `jfr view
   all-views` report.

## Layout

```
extension.json       declarative canvas + tool manifest for lazy extension discovery
extension.mjs        wiring: canvas, HTTP server, SSE, actions, jvm_pulse_ingest tool
lib/pipeline.mjs     analyzeArtifacts(): GC/JFR analysis of provided artifacts (shared by both)
lib/jbang.mjs        jbang bootstrap: use native jbang or lazily download via the JDK
lib/jfr.mjs          jfr CLI extraction + reduction to chart-ready data
lib/prompt.mjs       run prompt + AI-analysis prompt builders
tools/GcLogAnalyzer.java   jbang GCToolkit analyzer → JSON
web/                 self-contained visualization (hand-rolled SVG charts) - render.js's
                      pure functions are shared between the canvas and the CLI's static reports
runs/                per-run artifacts + latest.json (git-ignored)

# Portable CLI (see AGENTS.md / docs/agent-guide.md) - no Copilot dependency
bin/pulse.mjs         CLI entry point: ingest/run/attach/compare/sweep/analyze-prompt
lib/capture.mjs       capture primitives: inject-launch (JDK_JAVA_OPTIONS) + attach (jcmd)
lib/report-static.mjs renders report.json (or N of them) to a self-contained static HTML file
.claude-plugin/       Claude Code plugin manifest
skills/pulse/         Claude Code skill (auto-invoked when profiling/GC/JVM tuning comes up)
commands/             Claude Code slash commands (thin wrappers over bin/pulse.mjs)
.github/prompts/      GitHub Copilot prompt files (same commands, Copilot's format)
```

Each ingest copies the provided `gc.log`/`.jfr` into a fresh `runs/<timestamp>/`
directory so every run is self-contained and re-analyzable.

## License

[MIT](LICENSE) © Bruno Borges. Bundles no third-party code; GCToolkit is fetched
at runtime by jbang under its own license.
