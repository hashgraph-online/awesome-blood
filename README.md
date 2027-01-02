<p align="center">
  <br>
  <img width="92" src="https://awesome.re/badge.svg" alt="Awesome">
  <br>
</p>

<h1 align="center">Awesome Blood</h1>

<p align="center">A curated list of guides, packages, tools, and examples for the Blood programming language.</p>

<p align="center">
  <a href="https://hol.org/blood-lang?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=blood&amp;utm_content=banner">
    <img src="assets/awesome-blood-hol.png" alt="Awesome Blood by HOL" width="960">
  </a>
</p>

<p align="center">
  <a href="#contributing"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0"></a>
  <a href="https://hol.org/blood-lang?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=blood&amp;utm_content=badge"><img src="https://img.shields.io/badge/Browse-Registry-green" alt="Browse the HOL Blood registry"></a>
  <a href="https://github.com/hashgraph-online/awesome-blood/actions/workflows/catalog-quality.yml"><img src="https://github.com/hashgraph-online/awesome-blood/actions/workflows/catalog-quality.yml/badge.svg?branch=main" alt="Catalog quality status"></a>
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Canonical-anomalyco%2Fblood-dc1f3a" alt="Canonical Blood repository"></a>
  <a href="https://github.com/sponsors/hashgraph-online"><img src="https://img.shields.io/badge/Sponsor%20HOL-GitHub%20Sponsors-ea4aaa" alt="Sponsor HOL on GitHub"></a>
</p>

<p align="center">
  Blood is a systems programming language that compiles to native code and WebAssembly, with compile-time ownership checks, typed effects, structured concurrency, incremental tooling, and a batteries-included first-party package ecosystem.
</p>

<p align="center">
  <a href="https://hol.org/blood-lang?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=blood&amp;utm_content=search"><strong>Search the registry on HOL</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/hashgraph-online/blood-scanner"><strong>Scan a Blood project</strong></a>
  &nbsp;·&nbsp;
  <a href="#contributing">Add a resource</a>
  &nbsp;·&nbsp;
  <a href="https://hol.org/guard/blood?claim=&amp;utm_source=github&amp;utm_medium=readme&amp;utm_campaign=blood&amp;utm_content=claim_quick_link">Claim your listing</a>
</p>

> [!WARNING]
> **Blood is early pre-alpha and will change a lot, with no backward compatibility before 1.0.** The ownership checker has known gaps. The cryptography and TLS are unaudited. **Do not use them in production.** Review the upstream security policy and release notes before experimenting.

| Choosing a package? | Maintaining one? |
| --- | --- |
| [Browse the HOL Blood registry](#registry--catalog-data). Select **Scanned**, filter by platform, bookmark a shortlist, then open a project to read reviews or ask a question. | [Run Blood Scanner locally](https://github.com/hashgraph-online/blood-scanner#install) or [add it to pull requests](https://github.com/hashgraph-online/blood-scanner#github-action). Check dependency pins, shell commands and native code before you merge. |

<div align="center">

<!-- hol-sponsors:start -->
### Sponsors

#### Platinum sponsors

<p align="center">
<a href="https://ansinfo.ai/"><img src="assets/ans-sponsor-platinum.svg" alt="ANS" width="240" height="96" /></a>&nbsp;&nbsp;&nbsp;<a href="https://www.godaddy.com/"><img src="assets/godaddy-sponsor-platinum.svg" alt="GoDaddy" width="240" height="96" /></a>
</p>
<!-- hol-sponsors:end -->

<p align="center">
<a href="https://hol.org/ans/kickoff?from=awesome-blood&amp;at=readme"><img src="assets/ans-community-kickoff.png" alt="ANS Community Kickoff, a free online event on January 13, 2027, 12–2 PM ET. RSVP on Luma." width="720"></a><br>
<sub>Hosted by the Agent Name Service (ANS) Technical Steering Committee and HOL.</sub>
</p>

<sub>Thank you to our sponsors for supporting this list. Some sponsor links are referral links.<br>Sponsorship does not add a project to the list, change its position or affect its scan score.</sub>

<a href="https://hol.org/advertise"><img src="https://img.shields.io/badge/Become_a_sponsor-hol.org%2Fadvertise-1e3970?style=flat" alt="Become a sponsor" height="22"></a>

</div>

## Contents

- [Start Here](#start-here)
- [Official](#official)
- [Documentation](#documentation)
- [Compiler & Toolchain](#compiler--toolchain)
- [Standard Library & Packages](#standard-library--packages)
- [Editor & IDE](#editor--ide)
- [Command-Line Tools](#command-line-tools)
- [Examples & Demos](#examples--demos)
- [Benchmarks & Verification](#benchmarks--verification)
- [Community](#community)
- [Articles & Media](#articles--media)
- [Registry & Catalog Data](#registry--catalog-data)
- [Claim Your Listing](#claim-your-listing)
- [Scans and Scores](#scans-and-scores)
- [Contributing](#contributing)
- [Support This List](#support-this-list)
- [License](#license)

---

## Start Here

| If you want to | Go to |
| --- | --- |
| Get an overview and install Blood | [Official](#official) |
| Learn syntax, ownership, and effects | [Documentation](#documentation) |
| Read or run working programs | [Examples & Demos](#examples--demos) |
| See what a source scan covers | [Walk through a scan report](#scans-and-scores) |
| Find a library for your project | [Standard Library & Packages](#standard-library--packages) |
| Set up your editor | [Editor & IDE](#editor--ide) |
| Give a coding agent the official Blood instructions | [Compiler & Toolchain](#compiler--toolchain) |
| Check performance claims and their limits | [Benchmarks & Verification](#benchmarks--verification) |
| Ask a question or report a bug | [Community](#community) |

### What this list covers

This catalog covers only Anomaly's Blood at [`anomalyco/blood`](https://github.com/anomalyco/blood) and [`blood-lang.org`](https://blood-lang.org/). It does not cover unrelated projects named Blood, including the separate `jkindrix/blood` research compiler.

The ecosystem is new, so this list intentionally starts small and authoritative. Entries favor canonical documentation, verified public project resources, and clearly labeled independent coverage over exhaustive deep links or speculative ecosystem padding.

## Official

- [Blood GitHub Repository](https://github.com/anomalyco/blood) - Canonical source for the self-hosting compiler, standard library, first-party packages, examples, and command-line tools.
- [Blood Security Policy](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) - Official vulnerability-reporting process and candid boundaries for memory safety, cryptography, TLS, and pre-alpha gaps.
- [Blood v0.0.20 Release](https://github.com/anomalyco/blood/releases/tag/v0.0.20) - Latest pre-alpha patch release notes with supported platforms, checksums, cryptography caveats, and upgrade notes.
- [Blood Website](https://blood-lang.org/) - Official overview with installation, a feature tour, interactive examples, benchmark highlights, and community links.

## Documentation

- [Blood Guides](https://github.com/anomalyco/blood/blob/dev/docs/guide/README.md) - Index of the offline `blood guide` reference cards covering syntax, ownership, effects, packages, testing, UI, performance, FFI, and style.
- [Bloodhound](https://github.com/dylang/bloodhound) - Syntax highlighting and code explanations for Blood files on GitHub.
- [Build Targets](https://github.com/anomalyco/blood/blob/dev/docs/targets.md) - Supported compilation targets, output kinds, platform prerequisites, and experimental target status.
- [Effects Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/effects.md) - How `needs`, `fails`, `provide`, services, and layers make side effects explicit and tests deterministic.
- [Ownership Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/ownership.md) - Blood's lifetime-free ownership model, borrowing modes, linear types, views, and cloning rules.
- [Packages Guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md) - How manifests, workspaces, dependencies, capabilities, and the first-party package inventory fit together.
- [The Blood Programming Language Guide](https://github.com/MLgentDev/blood-guide) - Community-maintained web edition of the `blood guide` reference with full-text search, linked chapters, and syntax highlighting.

## Compiler & Toolchain

- [Blood Anything](https://github.com/lw-xiong/blood-anything) - CLI that moves code from any language into Blood and verifies each port against the original with replay tests and a gate.
- [Blood Coding-Agent Skill](https://github.com/anomalyco/blood/blob/dev/skills/blood/SKILL.md) - Official agent instructions and checked examples for writing, testing, and shipping Blood code.
- [Blood Repro](https://blood-repro.fly.dev/) - Hosted multi-version Blood compiler workbench and CLI that runs code across releases (`v0.0.21` to `v0.0.29`), cross-checks `api-diff.txt`, delta-shrinks failures, and generates GitHub issue permalinks.
- [Blood Runes](https://github.com/aewing/blood-runes) - Port of the Svelte 5 compiler to Blood, with a type checker and a language server for Svelte, tested against the original compiler's output (pre-1.0, built with Blood `0.0.26`).
- [blood-embedded](https://github.com/Saie12/blood-embedded) - Bare-metal ARM Cortex-M4F toolkit, HAL, peripheral register map, host simulator, and STM32 NUCLEO-F446RE examples for unmodified Blood 0.0.27 using LLVM IR retargeting (MIT, pre-alpha).
- [blood-esp](https://github.com/nskier/blood-esp) - Bare-metal ESP32-C6 (RV32IMAC) toolchain, peripheral access crate, HAL, Wi-Fi/TCP stack, and hardware benchmarks for stock Blood without ESP-IDF or FreeRTOS.
- [blood-preflight](https://github.com/lestercrafton/blood-preflight) - Cross-version Blood (`0.0.21` to `0.0.25`) compatibility checker, normalized JSON diagnostic adapter, `package.blood` capability auditor, and cross-language parse-error fix-hint engine (pre-alpha, tested on Blood `0.0.21`).
- [blood-transfuse](https://github.com/jramirez-codes/blood-transfuse) - Upgrades your Blood project when a new compiler version ships, and tests it before and after.
- [BloodKit — JavaScript & Wasm Release Toolkit](https://github.com/z99wE/BloodKit) - Packages Blood code as WebAssembly npm modules with JavaScript/TypeScript bindings, ABI compatibility checks, Vite integration, and CI release validation.
- [Bloodpack](https://github.com/ananjaemin/bloodpack) - Standalone React Native bundler written in pure Blood.
- [Bloodproof](https://github.com/LfJohnVo/bloodproof) - Four agent skills for Blood that cover HTTP and SQL services, effects, verification and upgrades, with example packages that CI checks on a pinned release.
- [BloodSugar](https://github.com/z99wE/BloodSugar) - Release tooling for Blood programs: one git tag cross-builds macOS, Linux and Windows and publishes to npm, Homebrew, Scoop and checksum-verified one-line installers.
- [bloodsurge](https://github.com/Ancorro/bloodsurge) - Self-hosted, agent-first tensor and numerical compute compiler written in Blood that lowers tensor graphs into CUDA/PTX GPU and zero-heap SIMD CPU kernels.
- [Compiler Source](https://github.com/anomalyco/blood/blob/dev/compiler/README.md) - Self-hosting Blood compiler implementation with a pipeline map covering parsing, checking, ownership, code generation, linking, diagnostics, linting, and LSP.
- [errpath](https://github.com/jagreehal/errpath-blood) - CLI that draws the error paths of Blood functions as statecharts, one chart per function, and traces an error through calls to where it starts.
- [flakecraft](https://github.com/jnjolstad/flakecraft) - Nix flake and CLI that provide a pinned Blood compiler with Clang and wasm-ld through nix develop or nix run.
- [Freshblood](https://github.com/Thorx373/freshblood) - GitHub Action that updates a Blood project to each new release with `blood rewrite`, runs its checks and tests, and opens a pull request reporting the result.
- [lookback](https://github.com/dass-blood/lookback) - Executed compiler bug and advisory database across Blood releases (0.0.19 to 0.0.26) with upgrade diffing, CLI, and GitHub Action.
- [run-blood](https://github.com/jakiestfu/run-blood) - Compiles Blood to WebAssembly in the browser from HTML script tags or ahead of time with Node and Vite.
- [setup-blood](https://github.com/jnjolstad/setup-blood) - GitHub Action and CLI that install a checksum-verified Blood compiler from a project pin and generate a CI matrix.
- [skillmatch](https://github.com/jnjolstad/skillmatch) - CLI that synchronizes a project's coding-agent skill with its pinned Blood compiler and fails checks when the copy is stale.
- [stopframe](https://github.com/dass-blood/stopframe) - GDB-backed debugger CLI, MCP server, and pretty-printers for Blood 0.0.25 trap post-mortems, backtraces, and decoded local values on Linux.
- [vite-plugin-blood](https://github.com/blazee5/vite-plugin-blood) - Vite plugin that imports `.blood` files from TypeScript, compiling them to WebAssembly and generating type declarations.

## Standard Library & Packages
- [3Bloodicom](https://github.com/threebdev/3Bloodicom) - DICOM library and viewer for X-ray, CT and MRI in the browser, as one 680 KB script with no dependencies and every codec inside, not for diagnosis.
- [accento](https://github.com/tedin7/accento) - Pure-Blood Unicode canonical decomposition (NFD) and accent-insensitive text-folding library with zero dependencies.
- [Affinity](https://github.com/phren0logy/blood-affinity) - Experimental CPU library for tokenizing text, reading SafeTensors weights and computing token embeddings.
- [aho_corasick](https://github.com/fateastolfo/aho_corasick) - A pure, zero-capability Aho-Corasick multi-pattern string matcher and deterministic secret scrubber for Blood that searches and redacts many secrets in a single linear pass.
- [aiconnect.blood](https://github.com/calionauta/aiconnect.blood) - Typed AI SDK for Blood connecting services to six LLM providers, with streaming and tool loops.
- [amqp.blood](https://github.com/infinitytmbots/amqp.blood) - RabbitMQ and AMQP 0-9-1 client library for Blood language.
- [aorte](https://github.com/elcoosp/aorte) - CLI experience layer for Blood with man pages, completions, config provenance, and a zero-allocation argv scanner.
- [aortix](https://github.com/pichxyaponn/aortix) - Zero-dependency HTTP/1.1 web framework for Blood (0.0.26) with AOT static dispatch, bounded chunked decoding, gzip compression, OpenAPI 3.1 + Scalar UI, and 422 schema validation.
- [argine](https://github.com/tedin7/argine) - Pre-alpha pure-Blood ALTCHA-compatible SHA-256 proof-of-work challenge generator, solver, and verifier with a WebAssembly target.
- [Artery](https://github.com/DavideCarvalho/artery) - Batteries-included framework for Blood, with controllers, an ORM, an HTTP server and auth.
- [Avidity](https://github.com/phren0logy/blood-avidity) - Passage ranking library with lexical search and MaxSim reranking over supplied token embeddings.
- [bacnet.blood](https://github.com/Wobi848/bacnet.blood) - Pre-alpha BACnet/IP client library written in pure Blood that finds building automation devices, reads and writes values, and reads alarms, trend logs and schedules, tested against simulators only.
- [batatui](https://github.com/orhun/batatui) - Terminal UI library for Blood, ported from Ratatui.
- [bkdl](https://github.com/nekaro-org/bkdl) - Zero-dependency KDL 2.0 parser, printer and format-preserving editor for Blood.
- [BLADE](https://github.com/ryuzcorp/blade) - Experimental, unaudited Blood runtime for Durable Objects that runs JavaScript with Bless, intended only for trusted code on private systems.
- [bladmin](https://github.com/adam-dziuk/bladmin) - Experimental library that generates admin panels with lists, search, filters and forms from Blood structs.
- [Blood Engine](https://github.com/4cecoder/bloodengine) - Early-stage 3D game engine written in Blood for Apple silicon Macs, with rollback netcode, physics, cloth, crowds of animated people and a walkable seaside Rio town.
- [Blood Native](https://github.com/erkamyaman/blood-native) - Early-alpha library for iOS and Android apps in Blood, drawn with native views through React Native's Fabric renderer and run with Expo.
- [Blood Oath (auth library)](https://github.com/baronunread/blood-oath) - Pre-alpha authentication library for Blood with e-mail and password, passkeys, two-factor, GitHub sign-in, sessions, organizations and API keys on SQLite or PostgreSQL, built on Blood's unaudited cryptography and TLS.
- [Blood TA](https://github.com/xsa-dev/blood-ta) - Technical analysis library written in Blood that computes selected indicators such as EMA, RSI, and ATR from streaming or historical market data.
- [blood-a2a](https://github.com/mehdifanai/blood-a2a) - Pre-alpha Agent2Agent SDK with agent card validation and task state tracking.
- [blood-acp](https://github.com/mehdifanai/blood-acp) - Pre-alpha Agent Client Protocol SDK for Blood with session replay, NDJSON framing and a WebAssembly build.
- [blood-agent-suite](https://github.com/mehdifanai/blood-agent-suite) - Pre-alpha libraries for agent protocols, state machines and message routing.
- [blood-bag](https://github.com/jramirez-codes/blood-bag) - Embeds a folder of files in a Blood program as generated source, with compression, HTTP serving and a CI check that the code is current (pre-alpha, built with Blood `0.0.28`).
- [blood-bank](https://github.com/JustAGuy3103/blood-bank) - Reads CAMT, MT940 and MT942 bank statements into one model and writes CSV.
- [blood-biosignals](https://github.com/mehdifanai/blood-biosignals) - Pre-alpha libraries for processing synthetic and public biosignals for research, outside clinical use.
- [blood-clinical-neuro](https://github.com/mehdifanai/blood-clinical-neuro) - Pre-alpha libraries for synthetic neuroimaging, HL7v2 redaction, tremor PSD, calibration, PK/PD and sequence QC examples for educational, nonclinical use.
- [blood-codemode](https://github.com/magimetal/blood-codemode) - Runs JavaScript in a child process with the PsychoScript engine and answers its calls to named Blood functions in the parent, with time, heap and message limits.
- [blood-codex](https://github.com/magimetal/blood-codex) - Experimental library for Apple silicon Macs that signs in with a ChatGPT subscription, lists models and streams Codex replies, with an unaudited OpenSSL integration.
- [blood-contacts](https://github.com/JustAGuy3103/blood-contacts) - Reads vCard 2.1, 3.0 and 4.0 address books, joins duplicate contacts and writes vCard, CSV or JSON.
- [blood-dev-engines](https://github.com/mehdifanai/blood-dev-engines) - Pre-alpha libraries for graph layout, dependency resolution and development tools.
- [blood-diameter](https://github.com/hyavari/blood-diameter) - Diameter (RFC 6733) message decoder, encoder and builder for Blood with `caps: []`, lookup by AVP name, and a reproducible benchmark against the Node and Go libraries.
- [blood-docx](https://github.com/aloki-alok/blood-docx) - Converts Word, Excel and PowerPoint files to Markdown and HTML, as packages for Python, Node.js and the browser and as a command-line program.
- [blood-dotenv](https://github.com/sujitkr268/blood-dotenv) - Minimal .env file parser library and CLI for Blood 0.0.30.
- [blood-dsa](https://github.com/SAQUIBSTUDY/blood-dsa) - Zero-dependency, property-tested data structures and algorithms library for pre-alpha Blood (`v0.0.30`).
- [blood-edf](https://github.com/mehdifanai/blood-edf) - Pre-alpha parser for EDF and BDF biosignal files with spectral analysis for nonclinical use.
- [blood-edict](https://github.com/ahmethacibalgil/blood-edict) - Pre-alpha authorization library for Blood with default-deny role and attribute rules, HTTP and MCP adapters, and policy checks built on `pkg/verify`.
- [blood-einvoice](https://github.com/JustAGuy3103/blood-einvoice) - Reads UBL and CII electronic invoices and checks 46 rules of EN 16931 and XRechnung.
- [blood-fhir](https://github.com/mehdifanai/blood-fhir) - Experimental FHIR R4 validation and de-identification tools for synthetic fixtures only.
- [blood-formal-specs](https://github.com/mehdifanai/blood-formal-specs) - Pre-alpha libraries for stratified Datalog, Petri nets, JMESPath, OpenFeature, CVSS v3.1/v4.0 scoring and defensive OSCAL compliance auditing.
- [blood-gamepad](https://github.com/JustAGuy3103/blood-gamepad) - Reads buttons, sticks and triggers of game controllers on Linux and controls vibration, without C code.
- [blood-gpio](https://github.com/JustAGuy3103/blood-gpio) - Switches, reads and watches GPIO lines on Raspberry Pi and other Linux boards through the kernel's current interface, without C code.
- [blood-gtk](https://github.com/nskier/blood-gtk) - GTK4 and Libadwaita bindings, pure-Blood GIR/.ui code generator, and Elm-style declarative UI library for Blood.
- [blood-i18n](https://github.com/FernandoX7/blood-i18n) - Pure-Blood internationalization library (`caps: []`, zero FFI) for plurals, exact currencies, dates, units, RTL, Unicode MessageFormat 2.0, and structured HTML rendering across native and 0-import WebAssembly.
- [blood-i2c](https://github.com/JustAGuy3103/blood-i2c) - Talks to I2C chips on Raspberry Pi and other Linux boards, with drivers for BME280 sensors and SSD1306 displays.
- [blood-infer](https://github.com/faisalhacks/blood-infer) - Pre-alpha pure-Blood CPU LLM inference core with Q8_0 and Q4_0 `std.simd` kernels, RMSNorm, RoPE, SwiGLU, attention, and greedy decoding.
- [blood-input](https://github.com/devyo1/blood-input) - Keyboard, mouse, global hotkey, clipboard, window and screenshot library for Windows and Linux (X11), with fakes for tests.
- [blood-instructor](https://github.com/Zul-Qarnain/blood-instructor) - Structured extraction library for Blood agents that validates OpenAI-compatible model JSON replies against a schema and retries with the exact validation errors.
- [blood-iot](https://github.com/faisalhacks/blood-iot) - Pre-alpha pure-Blood MQTT v3.1.1 and Modbus TCP/RTU codecs with owning and zero-copy decoders, fuzz tests, and a verified QoS 1 state machine.
- [blood-knuckle](https://github.com/JustAGuy3103/blood-knuckle) - Controls the mouse, keyboard and screen of Linux desktops with X11, inspired by PyAutoGUI.
- [blood-libraries](https://github.com/DaGruMan/blood-libraries) - Pre-alpha Blood packages for searching notes, rolling dice, recognizing names, saving drafts, generating people and maps, and running tabletop games.
- [blood-lsp](https://github.com/mehdifanai/blood-lsp) - Pre-alpha Language Server Protocol library with message framing and UTF-16 document synchronization.
- [blood-mail](https://github.com/simciudev/blood-mail) - Email library for Blood with an SMTP client, 11 provider APIs, HTML templates, and an in-memory test outbox.
- [blood-map](https://github.com/chungjung-d/blood-map) - MapLibre-compatible map renderer written from scratch, with labels, 3D buildings, terrain and a globe, drawn on the CPU (pre-alpha).
- [blood-mcp-http](https://github.com/lestercrafton/blood-mcp-http) - Zero-capability MCP Streamable HTTP (2025-03-26 to 2026-07-28, stateful & stateless server/discover) engine, linear SessionLease/ResponsePermit core, Draft 2020-12 schema subset (389/389), and loopback bridge in Blood (v0.2.0, pre-alpha on 0.0.21, no TLS).
- [blood-menubar](https://github.com/lucilu1320/blood-menubar) - Package for making menu bar and tray apps for Mac, Windows and Linux, with menus, notifications and windows, written only in Blood.
- [blood-meter](https://github.com/lestercrafton/blood-meter) - Overflow-safe micro-USD/token budget ledger (linear `BudgetTicket`), idempotent-safe retry and circuit-breaker classifier, and JSON Schema Draft 2020-12 validator subset in Blood (pre-alpha, tested on Blood `0.0.21`).
- [blood-milenage](https://github.com/hyavari/blood-milenage) - MILENAGE (3GPP TS 35.206) and the LTE K_ASME derivation for Blood, checked against the 3GPP test sets, with a lab mock HSS for Diameter S6a and a benchmark against C and Go.
- [blood-mssql](https://github.com/culpritsql/blood-mssql) - SQL Server driver written in pure Blood with a TDS 8.0 codec, streaming queries and bulk copy.
- [blood-onnx](https://github.com/psyb0t/blood-onnx) - ONNX Runtime bindings for Blood that build ONNX models from graph, tensor and operator types and run them on CPU or CUDA from the library or a CLI.
- [blood-osm](https://github.com/JustAGuy3103/blood-osm) - Finds things in OpenStreetMap .osm.pbf files by their tags and writes GeoJSON or CSV.
- [blood-policy](https://github.com/mehdifanai/blood-policy) - Pre-alpha policy evaluator for agent tools with Cedar-inspired rules and a WebAssembly demo.
- [blood-pptx](https://github.com/madebyaris/blood-pptx) - Library and CLI to create, read, edit, and preview PowerPoint files in native Blood.
- [blood-pqc](https://github.com/psyb0t/blood-pqc) - ML-KEM key encapsulation and ML-DSA signatures for Blood through OpenSSL 3.5, covering all three NIST parameter sets, with interoperability tests and no independent audit.
- [blood-print](https://github.com/JustAGuy3103/blood-print) - Prints on network printers through IPP, shows their state and follows jobs, without a driver.
- [blood-proctail](https://github.com/magimetal/blood-proctail) - Runs a command and keeps a bounded tail of its output, with the exit status, discarded byte count, timeout and cancellation.
- [blood-robotics](https://github.com/faisalhacks/blood-robotics) - Pre-alpha pure-Blood robotics control library with PID, 2D differential-drive kinematics, formal E-stop and watchdog proofs (`pkg/verify`), and effect-isolated HIL simulation.
- [blood-s1ap](https://github.com/hyavari/blood-s1ap) - S1AP (3GPP TS 36.413) decoder and encoder for Blood using aligned PER, with `caps: []` and tables generated from the 3GPP ASN.1.
- [blood-science-kit](https://github.com/mehdifanai/blood-science-kit) - Pre-alpha libraries for scientific data and telemetry with educational, nonclinical examples.
- [blood-scoped-fs](https://github.com/CoreyRo/blood-scoped-fs) - Blood library that lets a host grant a component a byte-limited read of one file or access to a selected storage slot.
- [blood-scrub](https://github.com/lestercrafton/blood-scrub) - Pre-alpha Blood `0.0.25` tool that redacts secrets and personal data, strips invisible Unicode controls and flags known prompt injection patterns in agent payloads.
- [blood-sepa](https://github.com/JustAGuy3103/blood-sepa) - Writes SEPA credit transfers and direct debits as pain.001 and pain.008 files and checks IBANs and other fields.
- [blood-skillmd](https://github.com/magimetal/blood-skillmd) - Reads agent skills from `SKILL.md` text or directories and returns each name, description and source path without running any instructions.
- [blood-solana](https://github.com/emberet/blood-solana) - Experimental, unaudited Solana library for addresses, legacy, v0 and v1 transactions, token accounts, JSON-RPC and live streams, with no signing or keys.
- [blood-spark](https://github.com/com-vitthalmirji/blood-spark) - Pure Blood client for Apache Spark Connect with DataFrame queries and typed Arrow results.
- [blood-supercluster](https://github.com/y0u-0/blood-supercluster) - Map point clustering for browsers and Node: Mapbox's supercluster with its loading rewritten in Blood, as WebAssembly or a native library.
- [blood-vad](https://github.com/y0u-0/blood-vad) - Voice activity detection for browsers and servers: Silero VAD in Blood, as WebAssembly or a native library.
- [blood-wayland](https://github.com/Levi1Queda/blood-wayland) - Wayland library and XML protocol scanner written in Blood, for native Linux windows and Wayland servers.
- [blood-web-md](https://github.com/raquezha/blood-web-md) - Experimental Markdown-to-HTML library for Blood-web, adding footnotes and native multi-language code highlighting.
- [blood_faker](https://github.com/Punit-Choudhary/blood_faker) - Synthetic test data library for Blood with seeded, repeatable generators for people, addresses, companies, internet names, text, and money that also work in property tests.
- [blood_iconify](https://github.com/vinny/blood-iconify) - Pure Blood port of Iconify: IconifyJSON parsing, alias resolution, transforms, SVG rendering, and offline caching.
- [Bloodbank](https://github.com/danielgtmn/bloodbank) - Experimental distributed document database written in Blood, modelled after Azure Cosmos DB, with Raft replication and an automatic index on every field.
- [Bloodcord](https://github.com/Logan9312/Bloodcord) - A Discord library for Blood.
- [BloodFrame](https://github.com/dataprofessor/bloodframe) - Dataframe library for reading CSV files, joining tables and summarizing groups in Blood.
- [BloodLearn](https://github.com/dataprofessor/bloodlearn) - Machine learning library for training and evaluating regression and classification models in Blood.
- [Bloodline](https://github.com/anything-that-has-blood/bloodline) - Pre-alpha web framework for Blood where layers wrap request handlers, with packages for sessions, login, databases and background jobs, and tests that call the app without a server.
- [bloodmq](https://github.com/t-tiger/bloodmq) - Job queue for Blood on Redis or Valkey that shares queues with BullMQ v6, with a dashboard and an in-memory store for tests.
- [Bloodory](https://github.com/Mahdikalantari555/Bloodory) - Local-first, Blood-native memory engine for AI agents with explicit scope authorization, immutable version history, provenance, and deterministic JSON export.
- [BloodPlot](https://github.com/dataprofessor/bloodplot) - Charting library for Blood that exports SVG charts and interactive, self-contained HTML files.
- [BloodTorch](https://github.com/tribaxat/blood-torch) - Train small GPTs in Blood on CPU or CUDA, with no Python or PyTorch.
- [BloodTorch (Mahdikalantari555)](https://github.com/Mahdikalantari555/BloodTorch) - Small CPU tensor runtime with arena-tape autograd, attention and minGRU fused ops, and a tiny single binary.
- [bloody-agents](https://github.com/hlix-ai/bloody-agents) - Blood-native framework for durable agents, workflows, and graphs that runs the same code natively and on Cloudflare Workers, Vercel, Netlify, and Deno.
- [bloody-impersonate](https://github.com/moxw/bloody-impersonate) - Experimental HTTP client library in pure Blood that reproduces browser TLS and HTTP/2 fingerprints, built on unaudited cryptography.
- [bloody-metal](https://github.com/poise52/bloody-metal) - Native Metal 4 (`MTL4*`) bindings for pre-alpha Blood `0.0.25` on Apple Silicon with linear GPU handles, mesh shaders, acceleration structures, timestamp counters, and an optional AppKit window layer.
- [bloodywasm](https://github.com/ilyasakin/bloodywasm) - Blood WebAssembly 1.0 and WASI Preview 1 runtime with native CLI, C ABI, zero-import Wasm-in-Wasm build, and npm, PyPI, NuGet, and Homebrew packages.
- [bloort](https://github.com/leomariga/bloort) - Simple yes/no and pick-from-a-list prompts for command-line programs, in pure Blood.
- [Blust](https://github.com/amragaey/blust) - Pre-alpha Express-style web framework for Blood with optional middleware packages and OpenAPI docs.
- [blxl](https://github.com/Kyza/blxl) - JPEG XL codec in Blood, with decoder, encoder, command-line tools and a WebAssembly converter.
- [bson.blood](https://github.com/infinitytmbots/bson.blood) - Pure-Blood BSON encoder, decoder, and MongoDB Extended JSON library.
- [bsoup](https://github.com/dallas-ng/bsoup) - Port of Python's Beautiful Soup that parses, searches, edits and prints HTML and XML.
- [bussola](https://github.com/tedin7/bussola) - Pure-Blood RFC 1035 DNS wire codec, RFC 8484 DoH query builder, and SPF, DMARC, and DKIM diagnostic library with a WebAssembly target.
- [calco](https://github.com/tedin7/calco) - Pure-Blood technical and legacy format toolkit for DXF, STL, Wavefront OBJ, dBASE DBF, and RTF with a separate WebAssembly wrapper.
- [Capillary](https://github.com/Mahdikalantari555/capillary) - Geospatial infrastructure library for raster and vector Earth-observation data, with its own GeoTIFF reader and writer, spectral indices with explicit validity, zonal statistics, and a Python wrapper, with no GDAL, PROJ, or GEOS dependency.
- [capnp-blood](https://github.com/Hebilicious/capnp-blood) - Pure-Blood Cap'n Proto wire format, framing, and Level 1 RPC runtime.
- [capsula](https://github.com/tedin7/capsula) - Pre-alpha Linux mount-namespace, capability-drop, and clean `execve` enclosure bindings for Blood using a C shim and an injectable fake backend for offline tests.
- [carapace](https://github.com/tedin7/carapace) - Pure-Blood Android APK, Binary XML (AXML), and DEX header static inspector with `caps: []` and zero FFI.
- [ceralacca](https://github.com/tedin7/ceralacca) - Pure-Blood ASN.1 DER/BER parser, Base64/PEM codec, CMS/PKCS#7 (`.p7m`) unwrapper, and X.509 v3 inspector for structural parsing only, without signature verification or revocation checks.
- [cicatrix](https://github.com/elcoosp/cicatrix) - Incremental computation engine for Blood: memoized queries with dependency scars, red-green validation, early cutoff, durable CIC1 caches and an explainable trace.
- [Circulation](https://github.com/phren0logy/blood-circulation) - Local-first replication library for synchronizing append-only lists between peers without a central server.
- [clot](https://github.com/elcoosp/clot) - Native Blood ORM with typed queries, relations, versioned migrations, and a CLI on top of spatter and sql.
- [coag](https://github.com/elcoosp/coag) - Campaign engine for Blood's property-testing and fuzzing stack with a persistent minimised corpus, parallel coverage-guided campaigns, and replayable `bt1_` witnesses.
- [corrente](https://github.com/tedin7/corrente) - Pure-Blood Miniflux v1 REST API client built on Blood's `http.Client` service seam.
- [Czernina](https://github.com/immannino/czernina) - DuckDB adapter for the Blood `sql` package, using a C shim over `libduckdb`.
- [dag.blood](https://github.com/calionauta/dag.blood) - Durable DAG and cyclic-graph workflow engine and agent governance runtime for Blood, backed by SQLite with an embedded Datastar v1 dashboard.
- [datastar.blood](https://github.com/calionauta/datastar.blood) - Zero-dependency Datastar v1 SDK for Blood with an embedded v1.0.5 client bundle, typed attribute builders, and a built-in linter.
- [dateutil](https://github.com/dazaun/dateutil-blood) - Pre-alpha library that reads written dates in many forms, reads ISO 8601, and does calendar arithmetic, compared with the Python package it ports.
- [DexPaprika SDK](https://github.com/coinpaprika/dexpaprika-sdk-blood) - Pre-alpha client for the DexPaprika API with typed DEX pools, tokens, candles, indicators and live prices across 30+ chains.
- [discord.blood](https://github.com/infinitytmbots/discord.blood) - Modular Discord API v10 bot library for Blood with typed events, slash commands, sharding, Opus/DAVE voice, Redis scaling, and offline testing for Blood language.
- [discord_rpc](https://github.com/mrunup/discord_rpc) - Discord RPC (Discord Rich Presence) client written in Blood.
- [ebook](https://github.com/rezhajulio/blood-ebook) - EPUB and CBZ parsing, search and CFI library for Blood.
- [evm](https://github.com/AlifRetro19/blood-evm) - Read-only EVM JSON-RPC client for block number, native balance, and ERC-20 balanceOf over HTTP with exact U256 decimal output and no signing or keys.
- [FeatBit Blood Server SDK](https://github.com/featbit/blood-autopilot) - Server-side SDK for evaluating feature flags locally and rolling out changes to a percentage of tenants.
- [ferrocal-blood](https://github.com/AzrielTheHellrazor/ferrocal-blood) - Zero-dependency CALPHAD computational thermodynamics, Scheil solidification, ESPEI Bayesian calibration, and KWN precipitation/diffusion suite in pure Blood (0.0.26).
- [Fibrin](https://github.com/Desarius-Games/Fibrin) - Blood library for UDP transport in real-time multiplayer games, with per-message delivery modes, eight independent flows per peer and a C ABI.
- [Fibrine](https://github.com/elcoosp/fibrine) - CRDT library for Blood (LWW/MV registers, add-wins OR-Set, PN-counter, RGA text, collaborative documents, Merkle range sync) whose merge laws are proven in-language with pkg/verify.
- [First-Party Packages](https://github.com/anomalyco/blood/blob/dev/pkg/README.md) - Inventory of official packages for UI, databases, networking, data formats, compression, media, math, testing, and systems integration.
- [Fletch](https://github.com/jonathanperis/fletch) - Native 2D/3D game and graphics engine written in Blood.
- [glotte](https://github.com/elcoosp/glotte) - CLDR internationalization for Blood: MessageFormat 2, UCA collation and zero runtime parsing.
- [Gnats](https://github.com/bkroeze/blood-gnats) - NATS client and cli written in pure blood, covering most of golang client, with full performance diagnostics of blood vs go clients in many scenarios.
- [graphql-blood](https://github.com/bl42/graphql-blood) - Experimental GraphQL server library for Blood with typed resolvers, DataLoader batching, and HTTP routing.
- [HemaWire](https://github.com/whoisclebs/hemawire) - Decode JSON and TOON into the same Blood model, preserve 64-bit integer IDs and report errors by field path.
- [Heme](https://github.com/carlosxfelipe/heme) - FastAPI-inspired HTTP API framework for Blood with compile-time OpenAPI 3.1 schemas and Scalar docs.
- [hemocharts](https://github.com/fcaravaca/hemocharts) - Data visualization library for Blood with 35 chart types and a zero-dependency core.
- [hemocyte](https://github.com/Fred-grais/hemocyte) - Background job library for Blood that keeps jobs in the application's own PostgreSQL or SQLite database, with retries, delays, and transactional enqueueing.
- [holidays](https://github.com/dazaun/holidays-blood) - Pre-alpha library that calculates the public holidays and working days of 36 countries and their regions, compared line by line with the Python package it ports.
- [html-sanitizer.blood](https://github.com/distortriver/html-sanitizer.blood) - Allowlist HTML sanitizer for untrusted input, tested against known XSS payloads and not independently audited.
- [humanize.blood](https://github.com/infinitytmbots/humanize.blood) - Formats and parses human-readable numbers, byte sizes, durations, and relative times in Blood.
- [jsonschema-blood](https://github.com/Hebilicious/jsonschema-blood) - JSON Schema Draft 2020-12 validator written in Blood with arbitrary-precision decimals, multi-document registries, format assertions, and ECMA-262 regular expressions.
- [Kardio](https://github.com/dzmitrys-dev/kardio) - Pre-alpha web framework for Blood with an HTTP server, app scaffolding, code generators and contract checks that suggest patches.
- [lastra](https://github.com/tedin7/lastra) - Pure-Blood DICOM Part 10 reader, window/level RGBA8 renderer, and PHI anonymizer with a WebAssembly target, not for clinical diagnosis.
- [libphonenumber.blood](https://github.com/distortriver/libphonenumber.blood) - Port of Google's libphonenumber for parsing, validating, and formatting phone numbers.
- [libretto](https://github.com/tedin7/libretto) - Pure-Blood EPUB 2.0 and 3.0 builder, inspector, and Markdown-to-EPUB converter.
- [linq](https://github.com/dzmitrys-dev/linq-blood-lang) - LINQ-style query library for Blood, with a typed SQL builder for SQLite and PostgreSQL.
- [liquid](https://github.com/sebastienros/bouze/blob/main/pkg/liquid/README.md) - Zero-dependency Liquid template engine in pure Blood with no host capabilities (`caps: []`), configurable parser and runtime options, host hooks, and Golden Liquid compliance tests.
- [live.blood](https://github.com/calionauta/live.blood) - Typed live state codec and SSE transport for Blood servers and zero-import ui.web Wasm clients, with Native and Datastar wire formats.
- [magi-tokenizer](https://github.com/magimetal/magi-tokenizer) - Offline BPE tokenizer for Blood and Rust with bundled vocabularies for six OpenAI encodings, including o200k_base and cl100k_base.
- [Markula](https://github.com/magimetal/markula) - Extracts Markdown and article metadata from HTML, as a Blood library, command-line tool and MCP server (alpha).
- [Matron](https://github.com/devgyurak/matron) - Pre-alpha admin package for Blood apps that turns structs deriving `sql.Table` into server-rendered screens to list, search, create, edit and delete rows in SQLite or PostgreSQL, with app-supplied identity and permissions.
- [mongo.blood](https://github.com/infinitytmbots/mongo.blood) - Pure-Blood MongoDB client with pooling, replica set failover & transactions for Blood language.
- [monocle](https://github.com/tedin7/monocle) - Pure-Blood client library for Left to Solve, LTS Wiki, and the Medicine Rare-Diseases knowledge graph with `caps: []`.
- [monolito](https://github.com/tedin7/monolito) - Pure-Blood MongoDB client and BSON 1.1 library with SCRAM authentication and no TLS, built on Blood's unaudited cryptography for private networks only.
- [mqtt.blood](https://github.com/infinitytmbots/mqtt.blood) - MQTT 5 and 3.1.1 client library for Blood language.
- [netexpress](https://github.com/tedin7/netexpress) - Pure-Blood streaming NeTEx public-transport timetable reader and GTFS writer library and CLI with `caps: []` and zero FFI.
- [nldate](https://github.com/JellyPork/blood-nldate) - Experimental library that finds dates, times and ranges in English and Spanish text.
- [Notation Durable](https://github.com/notationlabs/durable) - Durable workflow execution backed by bsqlite.
- [Octet](https://github.com/SilentBless/octet) - Generates a zero-copy reader and a writer that fills in lengths and checksums from one binary layout.
- [opendrive_xml](https://github.com/Ftoy99/opendrive_xml) - Work with ASAM OpenDRIVE maps: read .xodr, follow its roads, and build lanes with links, road edges, signs, lights and parking places.
- [osm_xml](https://github.com/Ftoy99/osm_xml) - Work with OpenStreetMap data: read .osm and .osm.pbf, find places, measure areas, plan routes, and get roads with lanes, speeds and signs.
- [Oxy](https://github.com/mysbryce/oxy) - Lightweight, cross-platform desktop application framework built with Blood.
- [parity](https://github.com/tedin7/parity) - Pure-Blood component-by-component UI visual and design-token parity audit library.
- [partial_json](https://github.com/satyakwok/partial_json) - Experimental library that reads JSON while it is still arriving, one chunk at a time.
- [passaporto](https://github.com/tedin7/passaporto) - Pre-alpha pure-Blood Google OAuth 2.0 Authorization Code and PKCE (S256) library with signed session cookies and JSON parsing, built on unaudited cryptography.
- [payforge](https://github.com/jnjolstad/payforge) - Stripe client for Blood that creates Checkout Sessions and Payment Links, manages products and prices, and verifies webhook signatures.
- [pellicola](https://github.com/tedin7/pellicola) - Pure-Blood EXIF, IPTC, and XMP metadata reader and lossless stripper for JPEG, PNG, and WebP with a WebAssembly target.
- [pgcblock](https://github.com/tedin7/pgcblock) - Pure-Blood columnar micro-block codec (BCBLK2) for PostgreSQL `STORAGE EXTERNAL` slicing and 128-bit additive BLAKE3 multiset hashing.
- [Phonehome](https://github.com/ebastos/phonehome) - Four independent VoIP packages for parsing SIP messages, extracting PCMU destinations from SDP, framing RTP packets, and converting G.711 audio samples.
- [phonema](https://github.com/tedin7/phonema) - Pure-Blood Whisper GGML speech-to-text inference engine and mixed-precision Q4_0 model compressor with zero FFI and zero host I/O.
- [phonema-mic](https://github.com/tedin7/phonema-mic) - Pure-Blood glue package connecting the `mic` microphone package and `phonema` Whisper speech-to-text engine.
- [pinch](https://github.com/tedin7/pinch) - Pure-Blood certified rational interval arithmetic, polynomial, and claim-verification library built on Blood's `rational` package.
- [Plasma](https://github.com/hlix-ai/plasma) - FastAPI-inspired web framework written natively in Blood.
- [Plasmaflow](https://github.com/ctrlaltship/plasmaflow) - Blood SDK and runtime for durable workflows with typed steps, approval waits and replay from SQLite or PostgreSQL.
- [procnet](https://github.com/ebastos/blood-procnet) - Process and TCP socket introspection for macOS (libproc) and Linux (/proc), in the spirit of gopsutil.
- [progress_bar](https://github.com/satyakwok/progress_bar) - Experimental library for progress bars and spinners in the terminal.
- [redfacet](https://github.com/leomariga/redfacet) - 3D processing library for point clouds and triangle meshes, with registration, segmentation, surface reconstruction and an OpenGL viewer.
- [rego.blood](https://github.com/moonrockz/rego.blood) - Native Blood library, CLI, and OPA Wasm ABI 1.3 compiler for evaluating a subset of OPA Rego v1 policies with no package dependencies or host capabilities.
- [Rubrica](https://github.com/caionunespn/rubrica) - Early component catalog for Blood Native apps, with stories written in Blood that open in the browser and in Expo Go, and an accessibility test of each one.
- [Rubro](https://github.com/caionunespn/rubro) - Early alpha UI components for Blood Native and blood-web apps, copied into the app as source files by a command.
- [SANG](https://github.com/96Ems/SANG) - Game engine library for 2.5D and 3D games written in Blood, with deterministic fixed-timestep simulation, glTF loading and GPU rendering.
- [Sanguicord](https://github.com/orkuhh/sanguicord) - Modular Discord API v10 library for Blood with typed events, native transport, and interactive offline docs.
- [Scarlet](https://github.com/harvatechs/scarlet) - Web framework for Blood with server-rendered HTML, typed file-based routing, and opt-in WebAssembly islands.
- [Sera](https://github.com/m-srk/sera) - Serialization library that reads and writes one Blood type as JSON, TOML, YAML, MessagePack or CBOR.
- [serotype](https://github.com/dass-blood/serotype) - Experimental, unaudited OpenID Connect library for Blood, with Relying Party and OpenID Provider support, JOSE, JWT, JWE, and FAPI 2.0.
- [SerumUI](https://github.com/rishabhx29/serumui) - Copy-paste UI component library and registry for the Blood programming language.
- [setaccio-html](https://github.com/tedin7/setaccio-html) - Pure-Blood deterministic HTML-to-Markdown, main-content, table, and metadata extractor with `caps: []` and zero dependencies.
- [sigillo](https://github.com/tedin7/sigillo) - Pre-alpha Linux Landlock LSM (ABI v1-v6) self-sandboxing bindings for Blood using a C shim and an injectable fake backend for tests.
- [sillaba](https://github.com/tedin7/sillaba) - Pure-Blood SentencePiece Unigram tokenizer for XLM-RoBERTa, multilingual E5, and BGE-M3 models with `caps: []` and Blood's `proto` package.
- [simpulse](https://github.com/gernot-ohner/simpulse) - Discrete-event simulation library with the resource types, events and interrupts of SimPy in SimPy's order of events, plus random-number streams, replications and confidence intervals.
- [socketio](https://github.com/JellyPork/blood-socketio) - Experimental Socket.IO server and client for Blood, tested against the official JavaScript packages.
- [soglia](https://github.com/tedin7/soglia) - Pure-Blood zero-I/O speech segment gate, pre-roll PCM ring buffer, and fuzzy Italian and English wake-word matcher.
- [sonora](https://github.com/tedin7/sonora) - Pure-Blood zero-I/O Gemini Live API wire codec, Hibernate/Resume state machine, and budget meter.
- [Spatter](https://github.com/rvcas/spatter) - A Drizzle-like type-safe SQL query builder for Blood.
- [squillo](https://github.com/tedin7/squillo) - Pre-alpha pure-Blood Web Push library implementing RFC 8291 (`aes128gcm`) and RFC 8292 (VAPID), built on Blood's unaudited cryptography and TLS.
- [stagehand](https://github.com/dass-blood/stagehand) - Headless semantic UI automation library and replay CLI for Blood 0.0.25 `pkg/ui` applications through the accessibility tree.
- [stain](https://github.com/escherize/stain) - Pure-Blood zero-dependency, zero-I/O server-side syntax highlighter supporting 50+ languages with CSS-class HTML output.
- [Standard Library](https://github.com/anomalyco/blood/blob/dev/std/README.md) - Core standard library source and layout for collections, text, math, compression, host services, concurrency, runtime, and testing.
- [stdnum](https://github.com/commondevelopernp/blood-stdnum) - Native Blood port of python-stdnum for parsing, validating and formatting standard numbers and codes.
- [striscia](https://github.com/tedin7/striscia) - Pure-Blood EAN-13, EAN-8, UPC-A, Code 128, and GS1-128 barcode encoder with SVG and bitmap output and a WebAssembly target.
- [Synapse](https://github.com/Desarius-Games/Synapse) - Transformer engine written in Blood and CUDA with checkpoint restart, LoRA and QLoRA training, and text generation.
- [telegram-bot.blood](https://github.com/distortriver/telegram-bot.blood) - Telegram Bot API client generated from the official API description, on Blood's unaudited TLS.
- [tensorblood](https://github.com/KhalidAlnujaidi/tensorblood) - Pre-alpha deep learning library written in Blood (v0.1.0) with CPU-only VAE and MHA kernels, a zero-FFI pure core, and an opt-in Accelerate adapter.
- [ThreeBlood](https://github.com/ThreeNativeHQ/threeblood) - Early port of the Three.js r188 API to Blood on WebGPU, for browser WebAssembly and native Linux apps.
- [Thrombin](https://github.com/elcoosp/thrombin) - Error-handling library for Blood with derive-generated diagnostics, an erased report type, and terminal, JSON and CI renderers.
- [Tigerblood](https://github.com/bkroeze/tigerblood) - A reinterpretation of tigerstyle by tigerbeetle, for blood-lang, including a DST simulation tool in pure blood with no dependencies.
- [tofu](https://github.com/immannino/tofu) - Database-agnostic SQL schema migration library, CLI runner, offline linter, and zero-FS Blood embedder (goose blood tofu).
- [Tokiobleeds](https://github.com/yuriharrison/Tokiobleeds) - Blood library for nonblocking TCP connections, per-connection deadlines and bounded parallel jobs.
- [torchio](https://github.com/tedin7/torchio) - Pure-Blood PDF 1.7 writer, lossless MediaBox cropper, metadata stripper, and ToUnicode CMap decoder with a separate WebAssembly wrapper.
- [trabecule](https://github.com/elcoosp/trabecule) - Reference approximate-nearest-neighbour index library for Blood: HNSW, IVF, product quantization, OPQ and snapshot storage.
- [tratto](https://github.com/tedin7/tratto) - Pure-Blood raster-to-SVG and ASCII DXF contour vectorizer with median-cut quantization, RDP simplification, cubic Bezier smoothing, and a WebAssembly target.
- [typeo](https://github.com/usman1100/typeo) - Typed MongoDB object-document mapper for Blood that checks fields, value types and IDs in queries at compile time, for test data only while Blood and its TLS are pre-production.
- [UI Package](https://github.com/anomalyco/blood/blob/dev/pkg/ui/README.md) - Native GPU UI library with layout, text, controls, accessibility, animation, desktop, mobile, and browser hosts.
- [valet](https://github.com/tedin7/valet) - Pure-Blood state machine library for Google Colab GPU allocation and orphan reconciliation with `caps: []`.
- [Vasweft](https://github.com/nshkrdotcom/vasweft) - Experimental native Blood building blocks for distributed runtimes, with bounded framing, Erlang distribution interoperability, and simulated networking tests.
- [Vein (HTTP framework)](https://github.com/psnwd/vein) - HTTP framework for Blood with typed routing, middleware, streaming, SSE and WebSockets.
- [VeinDB](https://github.com/bubbis-poncho/veindb) - An embedded multi-model database written in Blood with SQL, Cypher, full-text search, and vector indexing.
- [veintap](https://github.com/Traves-Theberge/veintap) - Early development tool that lets you pick an element a Blood app draws and copies the file, line and function that drew it, ready to paste into a coding agent.
- [Vespera Game Engine](https://github.com/sijanstu/vespera-engine) - A dual-core game engine for Blood: deterministic simulation compiled to WebAssembly with a WebGL2 renderer.
- [vetro](https://github.com/tedin7/vetro) - Pure-Blood server-rendered web design system with light/dark themes, escaped HTML helpers, and GuideSpec HTML and JSON-LD rendering.
- [workers-blood](https://github.com/slovakian/workers-blood) - Cloudflare Workers SDK, WIT RPC code generator, and Wasm build CLI rewritten from workers-rs in Blood.

## Editor & IDE

- [Editor Support](https://github.com/anomalyco/blood/blob/dev/editors/README.md) - Official index of Blood syntax grammars and editor integrations for TextMate-compatible editors, Zed, Neovim, and Tree-sitter.
- [ij-blood](https://github.com/jonnyzzz/ij-blood) - Blood language support for IntelliJ IDEA, Android Studio and other IntelliJ-based IDEs, with highlighting, completion, rename and compiler errors.
- [Lancet](https://github.com/blazee5/lancet) - Code editor for macOS on Apple Silicon written in Blood, with a piece-table buffer for very large files, multiple cursors, and support for VS Code themes and keybindings (first version).
- [Serum IDE](https://github.com/CoreyRo/Serum) - Native code editor written in Blood for Windows and Linux with a project explorer, syntax highlighting, and a three-way merge editor.
- [Sinus](https://github.com/CoreyRo/Sinus) - Desktop workspace written in Blood for coordinating local coding agents, reviewing Git changes, and editing files on Windows and Linux.
- [Tree-sitter Grammar Mirror](https://github.com/anomalyco/tree-sitter-blood) - Generated parser mirror used by editor integrations that need a directly compilable Tree-sitter grammar.

- [Vein (code editor)](https://github.com/karamage/vein) - Native macOS AI code editor for the Blood programming language, written in Blood, with compiler-checked agent edits.
- [vein.code](https://github.com/californiaAlmonds/vein-code) - Lightweight agentic IDE being built in Blood (v0.1 in development; native ui, approval-first agent).

## Command-Line Tools

- [agent-diff](https://github.com/ChargingTrex/agent-diff) - Pure-Blood zero-FFI structural and line diff checker, error spotter, root-cause tracer, and Git worktree conflict detector for coding agents.
- [Aorta](https://github.com/CoreyRo/Aorta) - AI coding harness written in Blood for Windows x64 that proposes edits using local Blood documentation, compiler diagnostics and test results.
- [astringent](https://github.com/JoanDuarte/astringent) - Shortens LLM prompts locally on Apple Silicon Macs by running Microsoft's LLMLingua-2 model on the CPU.
- [bawk](https://github.com/anomalyco/blood/blob/dev/apps/bawk2/README.md) - POSIX awk interpreter written in Blood, with source, build steps, and tests.
- [bctx](https://github.com/saadel/bctx) - Local codebase context engine for AI coding agents, written in Blood.
- [bdu](https://github.com/anomalyco/blood/blob/dev/apps/bdu/README.md) - Interactive and scriptable disk-usage analyzer with install options, a flag reference, and ncdu import and export.
- [bdupes](https://github.com/gonzalogjuka/bdupes) - Read-only finder of files with the same content on Windows, with a ready-made executable and build steps.
- [begone](https://github.com/adam-dziuk/begone) - Finds local servers left running on development ports and offers to stop them, for macOS and Linux.
- [bfd](https://github.com/anomalyco/blood/blob/dev/apps/bfd/README.md) - fd-compatible file finder with build steps, a flag reference, and documented differences from fd.
- [bfetch](https://github.com/adam-dziuk/bfetch) - System information tool for macOS and Linux, inspired by fastfetch.
- [bfff](https://github.com/ManzoliW/bfff) - Fuzzy file finder and plain-text grep for Linux, a port of the search core of fff, with documented scope limits and a verification script that compares its output with the original.
- [bffmpeg](https://github.com/ChargingTrex/bffmpeg) - Pure-Blood zero-FFI media CLI and library for WAV/PCM audio, ISO BMFF/MP4 probing and PCM muxing, and image filtering.
- [bgit](https://github.com/AzrielTheHellrazor/bgit) - Minimal 3-panel Git TUI written in Blood using pkg/tui, with status, commits, colorized diffs, staging, and a commit modal.
- [bgrep](https://github.com/anomalyco/blood/blob/dev/apps/bgrep/README.md) - ripgrep-compatible code searcher with install options, a flag reference, and documented limits.
- [bgzip](https://github.com/ChargingTrex/bgzip) - Pure-Blood zero-FFI RFC 1952 gzip and RFC 1951 DEFLATE/INFLATE library and drop-in CLI with GNU gzip interoperability.
- [bigjson](https://github.com/blazee5/bigjson) - Terminal JSON viewer for files larger than memory, with a foldable tree, text search, and path copying, tested on macOS.
- [biopsy](https://github.com/AhmetSIRIM/biopsy) - Inspector for Android APK files with the commands and output of Google's apkanalyzer.
- [bjq](https://github.com/anomalyco/blood/blob/dev/apps/bjq/README.md) - jq-compatible JSON processor with documented limits, differences from jq, and conformance and benchmark commands.
- [bldstat](https://github.com/joeneldeasis/bldstat) - Early-stage system monitor for Linux and macOS written in Blood, with a live terminal screen and reports in the style of df, free, iostat, mpstat, pidstat, sar and vnstat.
- [bleedability](https://github.com/v2nt/bleedability) - Extracts the main article from an HTML page as Markdown, text, HTML or JSON, ported from Mozilla Readability.
- [blood-dav](https://github.com/blood-labs/blood-dav) - Experimental WebDAV server written in Blood for testing sync clients with files on disk or in memory.
- [blood-gateway](https://github.com/lestercrafton/blood-gateway) - Zero-dependency AI agent MCP guardrail gateway that composes 9 zero-capability Blood WebAssembly engines (including blood-sizer) as a stdio/HTTP proxy, CLI, and 7-tool read-only MCP server.
- [blood-mutate](https://github.com/DreamwareDevelopment/blood-mutate) - Pure-Blood mutation testing CLI and confined 4-tool stdio MCP server for Blood 0.0.28 and AI coding agents, with scratch-copy isolation, VM-first execution, git diff PR gates, and SARIF 2.1.0 output.
- [Blood-Read](https://github.com/iam-saiteja/Blood-Read) - Zero-dependency document-to-Markdown and JSON AST parser for PDF, DOCX, XLSX, PPTX, EPUB, HTML, CSV, and TSV with native CLI, zero-import WebAssembly, and MCP server targets.
- [blood-route](https://github.com/lestercrafton/blood-route) - Offline Blood CLI that checks whether an agent can reuse a reviewed intent label or needs more evidence, a model or human review.
- [blood-scanner](https://github.com/hashgraph-online/blood-scanner) - Static security scanner and trust-scoring CLI for Blood projects, written in Blood itself.
- [blood-search](https://github.com/lkukec22/blood-search) - A fast web search tool for developers and AI agents written in Blood, usable as a CLI, an MCP server or a SearXNG-compatible HTTP server, with no API keys.
- [blood-sizer](https://github.com/lestercrafton/blood-sizer) - Deterministic GPU throughput, VRAM, and batch completion-cost workload sizer in Blood with native CLI and zero-capability WebAssembly targets.
- [blood-spider](https://github.com/mstuart/blood-spider) - Extract typed data, catch selector drift and resume web crawls with a Blood library and CLI.
- [blood-traces](https://github.com/AgnostAI/blood-traces) - OpenTelemetry trace server and CLI written in Blood that stores agent spans in a single SQLite file and answers questions about them through SQL, a web UI, or an MCP server.
- [BloodBridge](https://github.com/WumboLabs/bloodbridge) - Blood-written CLI generating C shims and Python/Go bindings for trusted Blood compiler-generated headers and native libraries.
- [bloodcrawler](https://github.com/DreamwareDevelopment/bloodcrawler) - Headless site crawler, 58-rule SEO, GEO, security, performance and CWV auditor, link-graph triage engine, and 12-tool stdio MCP server written in Blood.
- [BloodDesk](https://github.com/Dafenxz0/blooddesk) - Lightweight remote desktop host, relay server, and CLI written in Blood with C11 platform layers for Windows and Linux, an embedded browser viewer, a pure-Java Android client, and optional WebRTC streaming.
- [bloodfetch](https://github.com/mortezaom/bloodfetch) - System information tool for Windows, macOS, and Linux that prints OS, hardware, and disk details beside the system's logo, with install scripts and build steps.
- [bloodkit](https://github.com/ilyasakin/bloodkit) - Virtual Bash shell and in-memory VFS in pure Blood with a native CLI, C ABI, zero-import WebAssembly build, and npm, PyPI, NuGet, and Homebrew packages.
- [bloodmotion](https://github.com/bikinmotion/bloodmotion) - Renders HyperFrames-style HTML, CSS, SVG, canvas and GSAP pages to MP4, WebM, MOV or GIF without a browser, using its own HTML and CSS engine written in Blood.
- [bloodpdf](https://github.com/ilyasakin/bloodpdf) - Pure-Blood HTML5 and CSS3 Paged Media to PDF 1.7 engine with TrueType UTF-8 subsetting, inline SVG, native CLI, zero-import WebAssembly build, and npm, PyPI, NuGet, and Homebrew packages.
- [Bloodpipe](https://github.com/haemodynamics/bloodpipe) - Pre-release offline CLI written in Blood that reads Apache Spark event logs and reports where a run spent its time, with findings tied to Spark's recorded counters.
- [bloodr](https://github.com/oneforall001/bloodr) - Terminal multiplexer written in Blood with detachable sessions, tabs, splits, mouse selection, themes and a socket API.
- [bloodreq](https://github.com/sn41lz/bloodreq) - Native HTTP/REST/GraphQL client, .http and Postman v2.1 collection runner, concurrent load tester, and embedded local Web UI written in Blood.
- [bloodscent](https://github.com/sergeakeen/bloodscent) - Offline full-text search for PDF, Office, email and text files with its own index, as a command line for Linux and Windows, a Windows app, and an MCP server, built from source.
- [bloodsend](https://github.com/AzrielTheHellrazor/bloodsend) - LocalSend v2.1 compatible LAN file transfer engine, CLI, 3-panel TUI, and Android app written in Blood with sendfile streaming, parallel transfers, partial-file resume, and BLAKE3 verification.
- [BloodShell](https://github.com/0x7C2f/bloodshell) - Terminal emulator for Wayland on Linux written in Blood with GPU rendering through wgpu-native.
- [bloodtape](https://github.com/karamage/bloodtape) - Terminal recorder for macOS and Linux, written in Blood, that turns VHS-compatible `.tape` scripts into GIFs and checks in CI that the recorded screens still match the program's output.
- [BloodTest](https://github.com/Lior-Altarescu/bloodtest) - Native Blood CLI for replaying AI responses, comparing prompts, and checking regressions in CI.
- [BloodVessel](https://github.com/z99wE/BloodVessel) - Experimental container tool written in Blood that checks OCI image digests and sizes, stores blobs by content and assembles root filesystems without a daemon.
- [Bloody](https://github.com/Fred-grais/bloody) - Interactive console for Blood projects that compiles and runs each typed line with the project's own code in reach.
- [bloodyframes](https://github.com/tuancookiez-hub/bloodyframes) - Makes videos from code, with a preview, an editor in the browser, and MP4 export, written in Blood.
- [BloodyMary](https://github.com/seed-blocks/BloodyMary) - Pre-release character animation and rigging engine for AI agents written in Blood that turns a JSON scene with characters, type and sound into a video and reports faults in the movement.
- [bloodywasm-optimizer](https://github.com/ilyasakin/bloodywasm-optimizer) - Pure-Blood WebAssembly binary optimizer with a wasm-opt-compatible native CLI, self-hosting zero-import WebAssembly build, and npm, PyPI, NuGet, and Homebrew packages.
- [bloopsub](https://github.com/fathiraz/bloopsub) - A lightweight in-memory Google Cloud Pub/Sub emulator written in Blood supporting gRPC and REST for local development and tests.
- [bnuc](https://github.com/sumant1122/bnuc) - Minimalist zero-daemon Linux micro-VM container engine for Apple Silicon macOS built on Virtualization.framework, running isolated Alpine Linux sandboxes for AI agents with optional virtio-fs mounts, NAT networking, and interactive TTY shells.
- [boapi](https://github.com/immannino/boapi) - Spec-first OpenAPI 3.0 and 3.1 to Blood generator producing JSON models, `@derive(http.Api)` servers, typed SDK clients, and breaking-change diffs.
- [boldjoh](https://github.com/yedoma-labs/boldjoh) - Pre-alpha command-line tool that tracks expiry dates for signing certificates, provisioning profiles, domains and custom deadlines.
- [bouze](https://github.com/sebastienros/bouze) - Parallel static site generator written in pure Blood with YAML workflows, Liquid templates, Markdown diagrams and MathML, MiniSearch indexing, link checks, and a built-in HTTP server.
- [bpcap](https://github.com/sn41lz/bpcap) - Zero-dependency `.pcap` and `.pcapng` streaming network packet analyzer, automated triage CLI, and MCP server written in Blood.
- [bpdf](https://github.com/sn41lz/bpdf) - Zero-dependency PDF-to-Markdown, plain-text, metadata, full-text search CLI and MCP server written in Blood.
- [bport](https://github.com/gonzalogjuka/bport) - Shows which program is using a port on Windows and closes it after asking, with a ready-made executable and build steps.
- [broute](https://github.com/vilmerfrost/broute) - A multi-provider model router written in Blood that picks a model, account and effort for a task and watches for spin loops.
- [bshrink](https://github.com/gonzalogjuka/bshrink) - Makes a folder of JPEG photos take less space on Windows without changing the originals, with a ready-made executable and build steps.
- [bspell](https://github.com/JeraldPascual/bspell) - Code-aware spell checker written in Blood with camelCase and snake_case identifier splitting, suggestion ranking, and custom dictionaries.
- [bsqlc](https://github.com/immannino/bsqlc) - Deterministic SQL-to-Blood code generator and static query vet tool for PostgreSQL, MySQL, and SQLite schemas.
- [btree](https://github.com/ishaan-jindal/btree) - A tree(1) rewrite in pure Blood.
- [bwatch](https://github.com/AzrielTheHellrazor/bwatch) - Cross-platform file watcher and command runner written in Blood on top of pkg/watch, with extension filtering, debounce, and gitignore support.
- [bwho](https://github.com/gonzalogjuka/bwho) - Shows which program is using a file or folder on Windows and closes it after asking, with a ready-made executable and build steps.
- [Cadaver](https://github.com/Archee-Studio/cadaver) - Headless CAD CLI for agents that reads, edits, converts and renders DWG and DXF files.
- [ccsync](https://github.com/aoprisan/ccsync/tree/main/blood) - Claude Code sync and backup CLI written in Blood, with git sync, encrypted archives, profiles, and a TUI.
- [Coldblood](https://github.com/0motionguy/coldblood) - Turns web pages, PDFs and Office files into Markdown and crawls websites; its engines are Blood, built to WebAssembly.
- [Cyclops](https://github.com/jimnguyendev/cyclops) - Headless browser for AI agents that runs and verifies action plans, with layout and painting in Blood and JavaScript execution in V8.
- [ferrorod](https://github.com/heywindy/ferrorod) - Spark Connect server that runs PySpark tests without a JVM, for macOS and Linux.
- [Fibril](https://github.com/phren0logy/blood-fibril) - Local tag catalogue and search tool for organizing files, links and drafts across applications.
- [garrote](https://github.com/hu553in/garrote) - Blood command-line tool that stops processes by name, port or process ID with configurable signal escalation.
- [harun](https://github.com/ahmethacibalgil/harun) - Replays requests copied from browser DevTools as cURL with the TLS, HTTP/2 and HTTP/3 fingerprint of that browser, for macOS and Linux.
- [hematoma](https://github.com/AhmetSIRIM/hematoma) - Finds memory leaks in Android heap dumps.
- [hemodiff](https://github.com/nateships/hemodiff) - Diff tool with a CLI and a GUI for macOS and Linux that compares text, folders, images, PDFs and SQLite files.
- [hemogram](https://github.com/lucianfialho/hemogram) - Draws a subset of Mermaid-syntax flowcharts as SVG, from the command line or as WebAssembly in the browser.
- [Hemory](https://github.com/mfarache/hemory) - Shared memory for AI agents: one native binary that is a command-line tool, an MCP server, and a daemon that keeps memories in RAM over an append-only on-disk log.
- [Hemostat](https://github.com/MO22BARY/hemostat) - Record and replay proxy for HTTP, PostgreSQL and Redis that reports differences between builds and reduces failing recordings to a minimal sequence of requests.
- [hookvein](https://github.com/doable-team/hookvein) - Development-only webhook relay that stores requests in local SQLite for replay and uses unaudited TLS.
- [Iceblood](https://github.com/nicosuave/iceblood) - Analytical SQL query engine for Apache Iceberg tables on object storage, written in Blood.
- [liquid-blood](https://github.com/Abaans/liquid-blood) - Native liquid glass renderer for macOS and Linux, written in Blood, that bends and lights what is behind a shape, with a command line tool and an MCP server.
- [llms-lint](https://github.com/xsa-dev/llms-lint) - Offline CLI written in Blood that checks documentation for stale paths, flags and symbols, detects repeated paragraphs and estimates token usage.
- [Marrow](https://github.com/phren0logy/blood-marrow) - Keyboard-first Linux scratchpad for capturing text, resuming edits and saving drafts to a local inbox.
- [Model Router for Blood](https://github.com/Vyeche/ModelRouter/tree/main/blood) - Experimental Blood MCP server that lets an AI app send text jobs to ModelRouter's queue for local models, without a way to send them to the cloud.
- [Mumbles Ask](https://github.com/Vyeche/Mumbles/tree/main/agents/blood) - Experimental command-line tool and MCP server that lets AI agents ask a person one short question, answered by voice on Linux with Mumbles and a Ulanzi Vibe Key.
- [ninelives-away](https://github.com/Vyeche/NineLives/blob/main/tools/away/README.md) - Read-only report of which kitty terminal tabs finished, failed, or waited for you while you were away, with build steps and tests.
- [pagola](https://github.com/maulanashalihin/pagola-pdf) - Native Blood CLI that renders HTML templates filled with JSON data into print-ready PDFs through blood-browser, with 14 templates and design playbooks.
- [pdfblood](https://github.com/ohernandezdev/pdfblood) - Reads, edits and fills PDFs from the command line or Python: Markdown with tables, CSV and JSON, merge, split, rotate, images and forms.
- [Plasmin](https://github.com/ebastos/plasmin) - BitTorrent client with a CLI, background daemon, browser UI, Mainline DHT, and a qBittorrent-compatible Web API v2, written in Blood.
- [runut](https://github.com/satyakwok/runut) - Finds failed requests in JSON and logfmt logs and groups them by the first problem seen.
- [sift](https://github.com/JeraldPascual/sift) - Fuzzy finder for piped stdin and directory listings written in Blood, with ranked scoring, non-interactive filtering, and prebuilt Windows releases.
- [sippiir](https://github.com/yedoma-labs/sippiir) - Pre-alpha disk usage tool that lists development caches and can move selected build artifacts to the trash.
- [switcher](https://github.com/theoryzhenkov/repo.switcher) - Keyboard-driven floating switcher for Zellij sessions, windows, projects, and apps on macOS, built on Ghostty and AeroSpace.
- [Switchyard](https://github.com/aadct/switchyard) - Loopback TCP/HTTP chaos proxy written in Blood 0.0.25 with a live railway-interlocking web panel (pre-alpha, local-dev only, no TLS).
- [tahlil](https://github.com/AhmetSIRIM/tahlil) - Checks the Blood version and the locked packages of a project against advisories published on GitHub, and shows what the packages may do.
- [tasmota-cli](https://github.com/yedoma-labs/tasmota-cli) - Pre-alpha command-line tool for Tasmota devices that can change calibration settings and install firmware, with a dry-run option to preview changes.
- [Terminal Launcher MCP](https://github.com/Vyeche/TerminalLauncher/tree/main/tools/tl-mcp) - Experimental Blood MCP server that lists saved terminal sessions and opens them by name, which runs their configured commands and returns the launcher's own messages, not terminal output.
- [tfscan-blood](https://github.com/shramanb113/tfscan-blood) - Checkov-compatible scanner that runs 375 AWS Terraform checks, written in Blood.
- [tourniquet](https://github.com/Andrea-Cavallo/tourniquet) - Local code index for JavaScript and TypeScript repositories that finds definitions, callers and the impact of a change, usable as a CLI or an MCP server for coding agents.
- [Unbleed](https://github.com/pranavappecharla/unbleed) - Runs a command or coding agent, lists the files it changed, and undoes those changes while keeping later edits, for Linux and Apple silicon Macs.
- [Urubu](https://github.com/ebastos/urubu) - Finds dead code, duplication, and complex functions in Blood projects and compares changes against a Git revision.
- [veinsearch](https://github.com/manav4u/veinsearch) - Blood CLI and MCP server for searching local documentation and collecting cited results from web searches.
- [WikiD](https://github.com/t0dorakis/wikid) - Command-line tool for searching and linting repository Markdown decisions, experiments, and runbooks for coding agents.
- [zoxblood](https://github.com/isturiz/zoxblood) - Port of zoxide, the cd command that learns which directories you use, written in Blood and sharing zoxide's database.

## Examples & Demos

- [Accord](https://github.com/sergiobuilds/accord) - Pre-alpha self-hosted planner, multi-agent project ledger, and team Markdown wiki with a Blood v0.0.30 PostgreSQL 16 and 9-tool Streamable HTTP MCP backend (using crypto.awslc FFI and reverse-proxy TLS) and a React 19 web UI.
- [AI_ANT](https://github.com/gitchrisqueen/ai-ant) - Ant colony simulation first written in Java in 2009, rewritten in Blood and compiled to WebAssembly to run in the browser.
- [BiopsyDB](https://github.com/alibakhtiari/biopsydb) - Native GPU SQLite and PostgreSQL desktop client written in Blood using ui, ui.app, and first-party sql packages, with keyset pagination, a 2D ER schema canvas, CSV/JSON/SQL export, and compiler-enforced Safe Mode.
- [Bleedr](https://github.com/Dukko/bleedr) - Bleedr — Tinder-swipe RSS reader built in Blood Native for Miniflux, Karakeep, and an AI-agent reading taste MCP server.
- [Blood By Example](https://bloodbyexample.com/) - Blood by Example is a hands-on tutorial for the Blood programming language, using annotated example programs.
- [Blood Paint](https://github.com/RebSheb/blood-paint) - Retro and modern pixel paint app written in pure Blood and compiled to a zero-import WebAssembly binary with layers, brush styles, shapes, filters, and dual UI skins.
- [BLOOD Screeners](https://github.com/xsa-dev/blood-screeners-pages) - Browser demo using Blood compiled to WebAssembly to calculate cross-exchange bid/ask spreads and track signal thresholds.
- [Blood Tank](https://github.com/CyrisXD/blood-tank) - Tilt-controlled fluid simulation for homebrew-enabled PS5 consoles, with physics, software rendering and sound written in Blood and a small C layer for the console's screen, controller and speakers.
- [blood-doom](https://github.com/greysquirr3l/blood-doom) - Doom engine written in Blood that reads a retail Doom II IWAD and plays it in the terminal, rendering the map through its BSP tree and running the original monsters, weapons and sounds.
- [blood-erp](https://github.com/JellyPork/blood-erp) - Experimental ERP on PostgreSQL with accounting, stock, sales, purchases and browser pages, which other repositories can extend with modules.
- [blood-showcase](https://github.com/faisalhacks/blood-showcase) - Interactive browser showcase mirroring `blood-robotics`, `blood-iot`, and `blood-infer` algorithms alongside reproducible benchmark charts.
- [blood_pact](https://github.com/KerbonautKole/blood-pact) - Beginner exercises in bit conversion and simple ciphers for pre-alpha Blood, unsuitable for protecting sensitive data.
- [BloodBar](https://github.com/byshamlu/BloodBar) - macOS menu bar monitor written in Blood for CPU, memory, disk, network and battery, with CPU use drawn as dripping blood.
- [blooddoom](https://github.com/ilyasakin/blooddoom) - DOOM .wad engine written in pure Blood targeting native ANSI terminals and zero-import WebAssembly.
- [Blooddraw](https://github.com/anything-that-has-blood/blooddraw) - Whiteboard for hand-drawn diagrams that people and AI agents edit together, with a server, command-line tool and WebAssembly drawing code written in Blood.
- [Bloodify](https://github.com/caionunespn/bloodify) - Music app written in Blood with Blood Native, next to the same app in React Native and measurements of both on one Android phone.
- [Bloodline (Git client)](https://github.com/islamumarov/Bloodline) - Early-stage desktop Git client for macOS on Apple Silicon written in Blood, with a commit graph, search, and unified and side-by-side diffs.
- [Bloodmark](https://github.com/adetxt/bloodmark) - A native macOS notes app written in Blood that works on plain Markdown folders, with links, search, a graph, canvases, tables, maps and PDF export.
- [BloodMesh](https://github.com/saahiyo/BloodMesh) - Reconstructs photos one shape at a time in the browser using a Blood search engine compiled to WebAssembly.
- [Bloodopolis](https://github.com/SuarezPM/bloodopolis) - Port of the Micropolis city simulation to Blood and WebAssembly that runs 1,000 cities at once in a browser tab.
- [bloodquake](https://github.com/ilyasakin/bloodquake) - Quake 1 BSP29 and MDL software renderer and engine written in pure Blood targeting native ANSI terminals and zero-import WebAssembly.
- [BloodQuake (WinQuake/GLQuake port)](https://github.com/MikeCase/BloodQuake) - Single-player Quake 1 port written in Blood, with the engine transliterated from WinQuake and GLQuake, a QuakeC VM, server physics and a renderer that aims for GLQuake parity, reading your own Quake data.
- [bloodrhymes](https://github.com/missionctrlbiz/bloodrhymes) - Lyric studio demonstrating Blood phonetic analysis in WebAssembly and a native Windows library, with optional external language models.
- [Bloodstream Tower Defense](https://github.com/rickthegreatest/bloodstream) - Tower defense game for macOS set inside a human body, with its renderer, lettering and synthesised sound written in Blood.
- [BloodTray](https://github.com/PranshuBasak/BloodTray) - Windows tray utility written in Blood with tools for images, video, audio, text, screen capture and files.
- [BloodTV](https://github.com/isbkch/bloodtv) - IPTV player for macOS and Android TV powered by a shared Blood core, with M3U and Xtream Codes playlists and a TV guide.
- [BloodyNotch](https://github.com/kpostaagasi/bloodynotch) - macOS notch app written in Blood with an Objective-C bridge for music, calendar, files and volume that also puts windows away and brings them back at a chosen time.
- [Cuelight](https://github.com/Chinteyley/Cuelight) - Film studio for macOS written in Blood with an Objective-C and Metal host, where each film is a Blood program that the cue command draws, lights and scores.
- [Drip](https://github.com/kriai/drip) - Push-to-talk dictation for macOS that types what you say at the cursor, with speech recognition on the Mac itself.
- [EasyRacer Examples](https://github.com/anomalyco/blood/tree/dev/examples/easyracer) - Fifteen structured-concurrency scenarios implemented with Blood tasks, cancellation, and HTTP.
- [Everyday API Benchmark Apps](https://github.com/anomalyco/blood/blob/dev/bench/everyday/README.md) - Three offline-tested applications demonstrating ETL, a Todo backend, and webhook ingress with SQLite and HTTP.
- [Examples Index](https://github.com/anomalyco/blood/blob/dev/examples/README.md) - Curated index of starter programs, standalone examples, and benchmark applications with build instructions.
- [First Blood](https://github.com/hummusonrails/first-blood) - Interactive Arbitrum Sepolia feed-timing demo using the same Blood WebAssembly event matcher on both feeds, with replayable timings and a TypeScript benchmark.
- [fondasi-blood-cf](https://github.com/maulanashalihin/fondasi-blood-cf) - Fullstack Blood app (auth, todos/notes, JSON API) compiled to WebAssembly and deployed on Cloudflare Workers with a Durable Object for DO SQLite storage.
- [GPUVista](https://github.com/madewithblood/gpuvista-oss) - Self-hostable GPU cloud price and availability tracker written in Blood, with a web dashboard, read-only API, and PostgreSQL history.
- [Hematome](https://github.com/alibakhtiari/hematome) - Local-first native GPU Markdown knowledge base and wiki-link note editor written in Blood for macOS and Linux, with split GFM preview, backlinks, full-text and tag search, and 2D radial and force-directed graph views.
- [Hemoglobird](https://github.com/NikanZeyaei/hemoglobird) - One-tap arcade game written in Blood for the web, Linux, Windows, Android and iOS, with one fixed-step simulation shared by every platform.
- [hemoglyph](https://github.com/Abaans/hemoglyph) - Free, open source icon maker for humans and AI agents, written in Blood.
- [Hyssop](https://github.com/nathanhoulamy/hyssop) - PDF reader for macOS with Vim motions, highlights and notes, written in Blood with a small Objective-C layer.
- [Keshi](https://github.com/cloudyonthemic/keshi) - Push-to-talk dictation app for macOS written in Blood with a small Swift layer, using Apple's on-device speech recognition and language model.
- [KindleDrop](https://github.com/shekarsiri/kindledrop) - macOS app written in Blood with a C and Objective-C layer that browses, sends, converts, sorts and cleans up books on a Kindle Scribe connected by USB.
- [llama.blood](https://github.com/Heman10x-NGU/llama.blood) - Native Apple Silicon LLM inference engine in Blood and Apple Metal for running up to 16 local agents on one shared prompt.
- [Muoi](https://github.com/louishuyng/muoi) - Open-source keyboard launcher for macOS written in Blood, a small Raycast alternative for apps, files, clipboard, notes and extensions.
- [OmniaUI Blood Starter Kit](https://github.com/Birdycom/omniaui-blood-starter-kit) - Experimental starter kit for server-rendered web apps in Blood, with HTML templates, UI components, inline SVG icons and a contact form.
- [onegig](https://github.com/eladser/onegig) - Browser viewer for JSON files of 1 GB and more, with a size map, tables and full-file search, whose file reader is written in Blood and compiled to WebAssembly.
- [OpenShelf](https://github.com/Marusame00/OpenShelf) - Self-hosted media server rewritten entirely in Blood, serving files byte-for-byte over HTTP with Range seeking, per-folder sort memory, a web UI and DLNA discovery.
- [sanguineus](https://github.com/greysquirr3l/sanguineus) - Microsoft Teams client written in Blood, ported from the Rust project boomslang, shipping a command-line program for chats and messages and a native window drawn on the GPU.
- [SpatterShot](https://github.com/ahmethacibalgil/spattershot) - Screenshot tool for macOS, Windows and Linux that finds sensitive text with on-device OCR and redacts it, written mostly in Blood with native platform bridges.
- [Starter Examples](https://github.com/anomalyco/blood/tree/dev/skills/blood/examples) - Checked small programs covering output, CLI parsing, I/O, maps, sorting, typed failures, derives, structs, and generics.
- [SutureGit](https://github.com/alibakhtiari/suturegit) - Native GPU Git desktop client written in Blood using git, ui, and ui.app, with line and hunk staging, side-by-side diffs, a 2D commit graph, interactive rebase, and a 3-way conflict resolver.
- [tinyflow](https://github.com/JeraldPascual/tinyflow) - Offline push-to-talk dictation app for Windows 11 written in Blood with TinyASR C FFI, a layered Win32 floating waveform HUD, live tray model switching, and custom vocabulary biasing.
- [Vein](https://github.com/goamaan/Vein) - Native macOS file manager written in Blood with split panes, visual disk usage maps and undo history that survives a restart.
- [Vein for Windows](https://github.com/TryWorld2026/vein) - Windows disk-space visualizer and cleanup tool written in Blood, ported from Leech.
- [Vesper](https://github.com/sefiratech/Vesper) - Browser-based ceremonial ritual sandbox with a sequence engine written in Blood and compiled to WebAssembly.
- [Zipper B](https://github.com/maulanashalihin/zipperb) - Preview-first macOS archive utility written in Blood, with native ZIP/TAR/GZ support, bsdtar fallback for RAR/7Z, and a headless CLI companion.

## Benchmarks & Verification

- [Bloath](https://github.com/komplexkonjugat/bloath) - Formal contract and equivalence verifier for Blood with a 620-line pure-Blood proof kernel, proof-directed optimization, pure-Blood machine-code validation for WebAssembly and Linux x86-64, and independent Lean 4 soundness proofs.
- [Blood Benchmarks](https://github.com/anomalyco/blood-benchmarks) - Standalone reproducible benchmark repository comparing Blood with Rust, C, C++, Go, Zig, and Rattle, including losses and noise disclosures.
- [Blood ML Lab](https://github.com/AmiraliFirouzi/BLOOD-ML-LAB) - Implements machine learning algorithms from scratch in pure Blood, with tests, plots, and reproducible benchmarks against C, Python, and NumPy.
- [blood-ai-bench](https://github.com/Mohammed-Darrige/blood-ai-bench) - Parity-verified Blood 0.0.26 versus Rust (`x86-64-v3`) and Python (NumPy, HuggingFace `tokenizers`) benchmark on hybrid search (BM25 + 384d cosine + RRF) and byte-level BPE, with P-core pinning, incremental check timings, and freestanding WASM size measurements.
- [blood-cassette](https://github.com/lestercrafton/blood-cassette) - Deterministic AI agent eval, linear-type cassette replay, RFC 8785 JCS canonicalization, and 5-class fault-injection harness in Blood (v0.2.0, pre-alpha, tested on Blood `0.0.21`).
- [blood-lab](https://github.com/csa7mdm/blood-lab) - Port of a 900-line Rust command-line scheduler to Blood 0.0.26 on Windows, with 1,524 output comparisons, benchmarks including losses to Rust, and a 40-bug mutation test of the original's test suite.
- [blood-vectors](https://github.com/monerostar/blood-vectors) - Versioned corpus of small Blood programs with mechanically generated expected tree-sitter parse trees and captured blood 0.0.26 check and lint outcomes.
- [BloodBench](https://github.com/fulcrumstudios/bloodbench) - Multi-model coding benchmark and Blood-versus-Rust comparison suite measuring release-pinned `SKILL.md` lift, compiler-feedback self-repair, and heuristic failure traps (pre-alpha, tested on Blood `v0.0.29`).
- [BloodTrade](https://github.com/xsa-dev/bloodtrade) - Spot trading backtester written in Blood with a reproducible offline comparison against Freqtrade across 100,000 parameter settings.
- [bloodyorange](https://github.com/BuildersArk/bloodyorange) - Command-line tool that races your own Blood program against its Rust, Python or Node.js version in an offline Docker container, requires byte-identical output, and reports time, memory, binary size and WebAssembly size.
- [CAAC](https://github.com/lazy9sascha/contract-as-a-code) - CLI that locks the `requires`, `ensures`, types and helper functions in Blood code after the owner accepts them, and blocks a change to them; written in Rust (experimental, tested on Blood `0.0.28`).
- [crap4blood](https://github.com/tomiwu/crap4blood) - CRAP score tool that combines `blood map` cyclomatic complexity with LCOV line coverage for each function of a Blood project (pre-alpha, tested on Blood `0.0.25`).
- [fast-anything-blood](https://github.com/ChargingTrex/fast-anything-blood) - Agent skill and interleaved benchmarking harness for profiling Blood workloads and porting CPU-bound hotspots to verified Blood cdylib or wasm32 modules (Blood 0.0.26, pre-alpha).
- [palimpsest](https://github.com/sn41lz/palimpsest) - Benchmark for continual learning in Blood that compares verification methods for integer neural network updates.
- [QR2953](https://github.com/aadct/qr2953) - Reproducible freestanding WebAssembly size and speed benchmark comparing Blood 0.0.25, Rust, and Zig against the 2,953-byte QR v40-L limit.
- [Sanguine-TL](https://github.com/ANRGUSC/sanguine-tl) - Research model checker written in Blood with exact state exploration, safety and reachability, LTL with fairness, CTL and CTL*, and replayable witnesses (pre-alpha, tested on Blood 0.0.28).
- [Verification Library](https://github.com/anomalyco/blood/blob/dev/pkg/verify/README.md) - Pure Blood property-based, differential, simulation, model-checking, conformance, refinement, liveness, and concurrency exploration engines.
- [WebAssembly Benchmarks](https://github.com/anomalyco/blood/blob/dev/bench/wasm/README.md) - Six-workload Blood-versus-Rust freestanding wasm comparison with parity checks, anti-cheat gates, and size accounting.

## Community

- [GitHub Issues](https://github.com/anomalyco/blood/issues) - Official issue tracker for bug reports and ideas; upstream currently does not accept outside pull requests.
- [Hacker News Launch Discussion](https://news.ycombinator.com/item?id=51013015) - Public community discussion of the first public pre-alpha release, including questions and criticism.
- [Official Discord](https://discord.gg/blood-lang) - Official Discord invite linked from the Blood website for community discussion.

## Articles & Media

- [Ratcast Interview](https://ratcast.fm/episodes/kit-langton) - Kit Langton discusses Blood's design, agent-assisted development workflow, and content-addressed compiler ideas.
- [Sulat Hands-On Report](https://news.sulat.com/2026/12/11/blood-language/) - Independent hands-on report covering bgrep behavior, output parity, and early tool performance.
- [TechMeasured Blood 0.0.19 Overview](https://techmeasured.com/repos/anomaly-blood-language-0-0-19-compiler-source-pre-alpha-what-it-does-limits) - Independent sourced overview of the first public pre-alpha release, performance claims, provenance caveats, and stated limits.
- [This Week in Blood](https://blood.njolstad.no) - Independent weekly roundup of Blood releases, breaking changes, community projects and code examples.
- [Ziverge Agentic Languages Analysis](https://ziverge.com/blog/does-your-coding-agent-need-its-own-programming-language/) - Independent analysis of Blood and other agent-oriented languages, written before the compiler source release and useful for design context rather than current API details.

Independent articles are context, not canonical documentation. Prefer the official guides, release notes, and security policy for current language behavior.

## Registry & Catalog Data

Search the registry by task, compare scan results and save projects. Sign in to upvote a project, post a review or join its discussion.

| Where | What it is for |
| --- | --- |
| [HOL Blood registry](https://hol.org/blood-lang?utm_source=github&utm_medium=readme&utm_campaign=blood&utm_content=catalog_data) | Search and filter Blood resources in the browser. |
| This README | The human-readable source catalog. Edit entries here. |
| [`blood.json`](blood.json) | The generated machine-readable index for registry and automation consumers. |
| [`blood-resource.json` manifest](docs/resource-manifest.md) | Reusable metadata that resource authors can publish in their own repositories. |

A new entry shows up in the HOL registry within a few minutes of its merge. A listing in either place is not a security audit or an endorsement of production readiness.

## Claim Your Listing

If you maintain a listed project, you can claim its page on HOL. It is free.

1. Open the [claim page](https://hol.org/guard/blood?claim=&utm_source=github&utm_medium=readme&utm_campaign=blood&utm_content=claim_section) and enter your repository.
2. Sign in with GitHub so HOL can check your access. Admins and maintainers are verified at once. People with write access or merged pull requests go to a manual review.
3. Manage it from [your Blood projects](https://hol.org/guard/blood?utm_source=github&utm_medium=readme&utm_campaign=blood&utm_content=claim_section): add images and editors, launch it, write a post and see visitor numbers.

You can claim while the pull request that adds your project is still open. The claim becomes active when it is merged, and a comment then links to the claim page.

A claim shows who maintains the project. It is not a review of the code, and an unclaimed listing is never marked down. Do not add claims to `blood-resource.json` or `blood.json`.

## Scans and Scores

HOL runs [Blood Scanner](https://github.com/hashgraph-online/blood-scanner) nightly on the GitHub projects in this list. It reads the source without running the project.

**Reading a report.** In the [HOL Blood registry](#registry--catalog-data), select **Scanned**, choose a project from this list and follow its score to the full report. Check the commit against the version you plan to use. Read the findings and what the code can reach, then compare earlier scans to see what changed.

The score from 0 to 100 describes one scan. Even a perfect score cannot establish that a project is safe. The star rating comes from reader reviews and does not affect the scan.

**Add the badge.** The trust page of your project has a badge ready to copy. It follows the newest scan and looks like this, where `YOUR-LISTING` is the last part of your listing's address:

```markdown
[![HOL Blood scan](https://img.shields.io/endpoint?url=https%3A%2F%2Fhol.org%2Fapi%2Fregistry%2Fbadges%2Fblood%2FYOUR-LISTING)](https://hol.org/registry/blood-lang/YOUR-LISTING/trust)
```

**Scan your own pull requests.** Copy the [workflow template](https://github.com/hashgraph-online/blood-scanner/blob/main/docs/templates/blood-scan.yml) to `.github/workflows/blood-scan.yml` in your repository. It needs no secret and only read access. It is optional for a listing.

The [scanner guide](SCANNER_GUIDE.md) explains the score, how to run the same scan on your computer and how to fix common findings.

## Contributing

Contributions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before opening a pull request. In short:

1. Add one line to the right section of this README, in alphabetical order: `- [Name](https://address) - One factual sentence.`
2. Open a pull request that changes only `README.md`. The checks run there and say what to fix.
3. Star this repository and [blood-scanner](https://github.com/hashgraph-online/blood-scanner), which checks each listed project. Every pull request author must do this before merge.

Working with a coding agent? Point it at the [`list-my-project` skill](.agents/skills/list-my-project/SKILL.md).

Authors with a public `blood-resource.json` manifest can link it in the pull request as additional machine-readable metadata.

The trusted automation publishes both the catalog contribution gate and the repository star requirement on the pull request head without executing pull-request code.

## Support This List

HOL maintains this list, its automation and the nightly scans. You can support that work with a monthly donation through [GitHub Sponsors](https://github.com/sponsors/hashgraph-online). Companies can also [become a sponsor](https://hol.org/advertise).

A donation does not add a project to the list, change its position or affect its scan score.

## License

This list and its validation automation are available under the [Apache License 2.0](LICENSE), matching the licensing pattern used by the sibling Awesome catalog infrastructure.

Blood itself is a separate project with its own license and terms. Linked resources remain the property of their respective owners. The Blood logo in `assets/blood.svg` and the droplet mark in `assets/awesome-blood-hol.png` come from the MIT-licensed [`anomalyco/blood`](https://github.com/anomalyco/blood) repository.
