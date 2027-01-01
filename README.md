# Awesome Rust Tools

Harness the power of Rust. Those fast productivity tools based on Rust.

## Table of contents

- [Awesome Rust Tools](#awesome-rust-tools)
  - [Table of contents](#table-of-contents)
  - [Search](#search)
  - [FileSystem](#filesystem)
  - [File](#file)
  - [System Monitor](#system-monitor)
  - [Shell/Terminal](#shellterminal)
  - [Performance](#performance)
  - [Dev-Utilities](#dev-utilities)
  - [Editor](#editor)
  - [Others](#others)
  - [Security](#security)

## Search

- [fd](https://github.com/sharkdp/fd) — A simple, fast and user-friendly alternative to 'find'.
- [igrep](https://github.com/konradsz/igrep) — Interactive Grep. Runs grep (ripgrep's library) in the background, allows interactively pick its results and open selected match in text editor of choice (vim by default).
- [MeiliSearch](https://github.com/meilisearch/MeiliSearch) — Lightning Fast, Ultra Relevant, and Typo-Tolerant Search Engine.
- [PageVM](https://github.com/yichen11818/pagevm) — Zero-chunk, zero-vector FM-Index search engine and MCP server (~7.5 MiB binary) that compresses docs and repos to ~39–42% of raw size with microsecond exact/CJK queries, demand-paged `mmap` page tables, and lossless SHA-256 export.
- [qdrant-es-gateway](https://github.com/dstockton/qdrant-es-gateway) — Elasticsearch-compatible application search gateway backed by the Qdrant engine.
- [repgrep](https://github.com/acheronfail/repgrep) — An interactive replacer for ripgrep that makes it easy to find and replace across files on the command line.
- [ripgrep](https://github.com/BurntSushi/ripgrep) — A line-oriented search tool that recursively searches your current directory for a regex pattern.
- [television](https://github.com/alexpasmantier/television) — General purpose fuzzy finder TUI.
- [skim](https://github.com/lotabout/skim) — Fuzzy Finder in rust!
- [scout](https://github.com/jhbabon/scout) — Your friendly fuzzy finder.
- [Reflex](https://github.com/reflex-search/reflex) — Local-first, trigram-indexed full-text code search engine for large codebases. Sub-100ms queries, JSON output, and MCP server for AI agent workflows.
- [sweep-rs](https://github.com/aslpavel/sweep-rs) — Sweep is a tool for interactive search through a list of entries. It is inspired by fzf.
- [CrowVector](https://github.com/aaqilmohamedkt/crowvector) — HNSW vector search engine from scratch in pure Rust, zero dependencies, local-first.

## FileSystem

- [diskus](https://github.com/sharkdp/diskus) — A minimal, fast alternative to 'du -sh'.
- [broot](https://github.com/Canop/broot) — A new way to see and navigate directory trees.
- [cloud-image-inspector](https://github.com/virtainer/cloud-image-inspector) — Read files and OS facts from qcow2 and raw cloud images (ext4, XFS, btrfs) without booting or mounting them.
- [Cublet](https://github.com/Undertone0809/Cublet) — Open-source macOS disk space analyzer and developer cache cleaner (Rust target, Go build caches, APFS space breakdown) with a built-in local stdio MCP server.
- [dua-cli](https://github.com/Byron/dua-cli) — A tool to conveniently learn about the disk usage of directories, fast!
- [dust](https://github.com/bootandy/dust) — A more intuitive version of `du` in rust.
- [dutree](https://github.com/nachoparker/dutree) — A tool to analyze file system usage written in Rust.
- [eza](https://github.com/eza-community/eza) — A modern alternative to ls.
- [felix](https://github.com/kyoheiu/felix) – tui file manager with vim-like key mapping.
- [fselect](https://github.com/jhspetersson/fselect) — Find files with SQL-like queries.
- [httm](https://github.com/kimono-koans/httm) – Interactive, file-level Time Machine-like tool for ZFS/btrfs/nilfs2 (and even Time Machine and Restic backups!).
- [lscolors](https://github.com/sharkdp/lscolors) – A Rust library and tool to colorize paths using LS_COLORS.
- [lsd](https://github.com/Peltoche/lsd) — The next gen ls command.
- [rip](https://github.com/nivekuil/rip) — A safe and ergonomic alternative to rm.
- [spacedrive](https://github.com/spacedriveapp/spacedrive) — Spacedrive is an open source cross-platform file explorer, powered by a virtual distributed filesystem written in Rust.
- [trashy](https://github.com/oberblastmeister/trashy) — a cli system trash manager, alternative to rm and trash-cli.
- [yazi](https://github.com/sxyazi/yazi) — 💥 Blazing fast terminal file manager written in Rust, based on async I/O.
- [zoxide](https://github.com/ajeetdsouza/zoxide) — A smarter cd command. Supports all major shells.

## File

- [bat](https://github.com/sharkdp/bat)— A `cat(1)` clone with wings.
- [BoltTorrent](https://github.com/Piwqust/BoltTorrent) — Desktop BitTorrent client for Windows and macOS with an engine based on rqbit, a GPUI window and a qBittorrent-compatible Web API.
- [csvlens](https://github.com/YS-L/csvlens) — Command line csv viewer.
- [Glim](https://github.com/NeoPanic/Glim) — macOS file viewer built with Rust and GPUI Kit for Markdown, PDFs, images, JSON, CSV and source code in one workspace.
- [hck](https://github.com/sstadick/hck) — A sharp cut(1) clone.
- [hex](https://github.com/sitkevij/hex) — 🔮 Futuristic take on hexdump, made in Rust.
- [hexyl](https://github.com/sharkdp/hexyl) — A command-line hex viewer.
- [intermodal](https://github.com/casey/intermodal) — Intermodal is a user-friendly and featureful command-line BitTorrent metainfo utility. The binary is called imdl and runs on Linux, Windows, and macOS.
- [lemmeknow](https://github.com/swanandx/lemmeknow) — The fastest way to identify anything!
- [Lighter](https://github.com/416rehman/Lighter) — Offline desktop, OS right-click menu, CLI, and self-hosted web UI file compressor and converter across 136 formats with sandboxed worker processes.
- [Oculante](https://github.com/woelper/oculante) — A fast and simple image viewer / editor for many operating systems. 
- [ouch](https://github.com/ouch-org/ouch) — Painless compression and decompression in the terminal.
- [PlutarchPages](https://github.com/yungSNAT/PlutarchPages) — Offline PDF reader, editor, OCR and redaction toolkit (desktop, CLI, web and opt-in MCP) with a redaction audit for text left behind.
- [runiq](https://github.com/whitfin/runiq) — An efficient way to filter duplicate lines from input, à la uniq.
- [ruplacer](https://github.com/your-tools/ruplacer) — Find and replace text in source files.
- [TelescopeView](https://github.com/bani4kaskashka/TelescopeView) — The fastest gallery viewer: pictures, videos, comics, manga and webtoons, preloaded so flipping never flickers.
- [termscp](https://github.com/veeso/termscp) – 🖥 A feature rich terminal UI file transfer and explorer with support for SCP/SFTP/FTP/S3/SMB.
- [xcp](https://github.com/tarka/xcp) — An extended `cp`.
- [xplr](https://github.com/sayanarijit/xplr) — A hackable, minimal, fast TUI file explorer.

## System Monitor

- [bandwhich](https://github.com/imsnif/bandwhich) — Terminal bandwidth utilization tool.
- [below](https://github.com/facebookincubator/below) — A time traveling resource monitor for modern Linux systems.
- [bottom](https://github.com/ClementTsang/bottom) — A customizable cross-platform graphical process/system monitor for the terminal.
- [bpftop](https://github.com/Netflix/bpftop) – bpftop provides a dynamic real-time view of running eBPF programs.
- [diskonaut](https://github.com/imsnif/diskonaut) — Terminal disk space navigator 🔭 .
- [featherbar](https://github.com/nim444/featherbar) — A featherweight macOS menu-bar system monitor showing CPU, RAM, power, and temperature.
- [lazyslurm](https://github.com/hill/lazyslurm) - A lazygit-style terminal UI for Slurm. Monitor jobs, tail logs, and inspect nodes and partitions.
- [netscanner](https://github.com/Chleba/netscanner) - All-in-one Network scanner.
- [macchina](https://github.com/Macchina-CLI/macchina) — A system information frontend with an emphasis on performance.
- [macmon](https://github.com/vladkens/macmon) - Sudoless performance / power monitoring for Apple Silicon processors.
- [pik](https://github.com/jacek-kurlit/pik) – Process Interactive Kill.
- [procs](https://github.com/dalance/procs) — **procs** is a replacement for `ps` written in [Rust](https://www.rust-lang.org/).
- [prt](https://github.com/rekurt/prt) — A terminal UI for inspecting network connections, identifying port conflicts, and exploring the processes that own them on macOS and Linux.
- [rsftch](https://github.com/charklie/rsftch) — Lightning fast hardware fetch written in rust.
- [rustnet](https://github.com/domcyrus/rustnet) - A cross-platform Terminal UI for real-time network monitoring with process identification and deep packet inspection.
- [RustScan](https://github.com/RustScan/RustScan) — 🤖 The Modern Port Scanner 🤖 .
- [sniffnet](https://github.com/GyulyVGC/sniffnet) — Cross-platform application to monitor your network traffic with ease.
- [trippy](https://github.com/fujiapple852/trippy) — A network diagnostic tool.
- [Whilo Trace](https://github.com/Whilo-Labs/whilo-trace) - Desktop app and CLI that watch the network path to several hosts at once: per-hop packet loss and latency over time, the hop where the loss starts and a report for the ISP.
- [ytop(Archived)](https://github.com/cjbassi/ytop) - A TUI system monitor written in Rust.
- [Zenith](https://github.com/bvaisvil/zenith) — Sort of like top or htop but with zoom-able charts, network, and disk usage.
- [macdisp](https://github.com/noworrieseh/macdisp) – macOS command-line tool for changing the display.

## Shell/Terminal

- [alacritty](https://github.com/alacritty/alacritty) — A cross-platform, GPU-accelerated terminal emulator.
- [atuin](https://github.com/atuinsh/atuin) – ✨ Magical shell history.
- [ButtonsCLI Native](https://github.com/detroittommy879/buttonscli-native) — A native Rust terminal workspace with tiled panes, clickable command buttons, themes, and optional AI assistance.
- [cmdq](https://github.com/ParthJadhav/cmdq) — Queue, edit and reorder commands while another command runs in the same shell.
- [createnv](https://github.com/cuducos/createnv) - 🧞‍♀️Automagically creates .env files.
- [handlr-regex](https://github.com/Anomalocaridid/handlr-regex) — A fork of `handlr` an `xdg-utils` alternative.
- [just](https://github.com/casey/just) — 🤖 Just a command runner.
- [mprocs](https://github.com/pvolok/mprocs) — Run multiple commands in parallel.
- [Muxflow](https://github.com/gal064/muxflow) — A remote-first tmux IDE for coding agents, with agent notifications on desktop and phone, voice replies and multi-host SSH.
- [navi](https://github.com/denisidoro/navi) — An interactive cheatsheet tool for the command-line and application launchers.
- [nushell](https://github.com/nushell/nushell) — A modern shell written in Rust.
- [rargs](https://github.com/lotabout/rargs) – Rargs is kind of xargs + awk with pattern-matching support.
- [rio](https://github.com/raphamorim/rio) — A hardware-accelerated GPU terminal emulator focusing to run in desktops and browsers.
- [rust-parallel](https://github.com/aaronriekenberg/rust-parallel) — Fast command line app in rust/tokio to execute commands in parallel. Similar interface to GNU parallel or xargs.
- [sd](https://github.com/chmln/sd) — Intuitive find & replace CLI (sed alternative).
- [shrs](https://github.com/MrPicklePinosaur/shrs) – The rusty shell toolkit for hackers.
- [sparklebios](https://github.com/reactivepixels/sparklebios) - Draws a retro 1995 PC BIOS boot screen with real system facts and cached health checks on every new terminal tab.
- [splashboard](https://github.com/unhappychoice/splashboard) - A customizable terminal splash rendered on shell startup and on directory change, with per-directory dashboards.
- [starship](https://github.com/starship/starship) — ☄🌌️ The minimal, blazing-fast, and infinitely customizable prompt for any shell! [https://starship.rs](https://starship.rs/)
- [tty7](https://github.com/l0ng-ai/tty7) — A GPU-rendered, daemon-backed terminal in pure Rust; sessions survive quitting the app without tmux.
- [wezterm](https://github.com/wez/wezterm) — A GPU-accelerated cross-platform terminal emulator and multiplexer written by @wez and implemented in Rust.
- [zellij](https://github.com/zellij-org/zellij) — A terminal workspace with batteries included.

## Performance

- [cargo-flamegraph](https://github.com/ferrous-systems/cargo-flamegraph) — Easy flamegraphs for Rust projects and everything else, without Perl or pipes <3.
- [hotpath-rs](https://github.com/hotpath-rs/hotpath) — A simple Rust profiler that shows exactly why your code is slow. Find CPU, memory, async, SQL, I/O and contention bottlenecks.
- [hyperfine](https://github.com/sharkdp/hyperfine) — A command-line benchmarking tool.
- [inferno](https://github.com/jonhoo/inferno) — A Rust port of FlameGraph. 18x~20x faster than [flamegraph.pl](https://github.com/brendangregg/FlameGraph/blob/master/flamegraph.pl).
- [py-spy](https://github.com/benfred/py-spy) — Sampling profiler for Python programs.

## Dev-Utilities
- [BigSister](https://github.com/yungSNAT/BigSister) — Offline token spend, cache bust and transcript forensics CLI for AI coding agents.
- [bytehound](https://github.com/koute/memory-profiler) — A memory profiler for Linux.
- [CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) - A Rust and Rune client for managing OpenCode sessions across Git worktrees and reviewing changes from a desktop or paired phone.
- [computer-use-mini](https://github.com/joenayer/computer-use-mini) — Single-binary safe Rust MCP server (`cargo install mini-mcpd`) for cross-platform desktop accessibility control, signed-in Chrome automation, shell/PTY, and filesystem tools.
- [dbdiff](https://github.com/rekurt/dbdiff) — Compare PostgreSQL, MySQL/MariaDB, and SQLite schemas, generate migration SQL for review, and detect schema drift in CI.
- [delta](https://github.com/dandavison/delta) — A syntax-highlighting pager for git, diff, and grep output.
- [difftastic](https://github.com/Wilfred/difftastic) — A structural diff that understands syntax 🟥🟩.
- [dnspeep](https://github.com/jvns/dnspeep) – spy on the DNS queries your computer is making.
- [dotter](https://github.com/SuperCuber/dotter) — A dotfile manager and templater written in rust 🦀.
- [dtool](https://github.com/guoxbin/dtool) — A command-line tool collection to assist development.
- [DurableStore](https://github.com/nazeeh111/DurableStore) - Zero-dependency Rust embedded byte store and JSON CLI with atomic batches, checksummed crash recovery, and read-only pre-recovery `peek`.
- [edky](https://github.com/artob/edky) - A command-line utility to convert Ed25519 public keys between various encoding formats (Base58, Base64, IPFS, iroh, libp2p, OpenSSH, etc).
- [eva](https://github.com/nerdypepper/eva) – A calculator REPL, similar to bc(1).
- [fnm](https://github.com/Schniz/fnm) — 🚀 Fast and simple Node.js version manager, built in Rust.
- [forge](https://github.com/antinomyhq/forge) — A terminal-based AI pair programmer for software development, providing intelligent code assistance and collaboration features.
- [Forge](https://github.com/NorviaLabs/forge) — Go from idea to verified code without leaving the terminal: an open-source AI coding agent unifying a code editor, shell, and durable session journal in one keyboard-driven TUI.
- [Forgetless](https://github.com/pzzaworks/forgetless) — Context management for LLMs: packs documents and chat history into a token budget with deduplication, local embeddings and optional local model scoring; crate and HTTP server.
- [octomind](https://github.com/muvon/octomind) — Session-based AI development assistant with MCP support, 7 LLM providers, and extensible architecture.
- [fw](https://github.com/brocode/fw) — Workspace productivity booster.
- [git-absorb](https://github.com/tummychow/git-absorb) — git commit --fixup, but automatic.
- [gitlogue](https://github.com/unhappychoice/gitlogue) - A cinematic Git commit history replay for the terminal.
- [gitoxide](https://github.com/Byron/gitoxide) — An idiomatic, lean, fast & safe pure Rust implementation of Git.
- [gitui](https://github.com/extrawurst/gitui) — Blazing fast terminal-ui for git written in rust.
- [Gitside](https://github.com/dev-bhaskar8/gitside) — Responsive, mouse-friendly Git source-control TUI for full terminals and narrow tmux panes.
- [gity](https://github.com/neul-labs/gity) — A cross-platform Rust daemon that accelerates Git on large repos via the fsmonitor protocol.
- [gpg-tui](https://github.com/orhun/gpg-tui) – Manage your GnuPG keys with ease! 🔐.
- [grex](https://github.com/pemistahl/grex) - A command-line tool and library for generating regular expressions from user-provided test cases.
- [hurl](https://github.com/Orange-OpenSource/hurl) — Hurl, run and test HTTP requests with plain text.
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) - Developer-alpha CLI for encrypted, append-only knowledge with search and scoped, expiring MCP grants.
- [intentdiff](https://github.com/harivilasp/intentdiff) — Structure-aware Git diff for code review; collapses formatting noise and highlights moved code, probable renames, import reorders, and meaningful edits.
- [jaq](https://github.com/01mf02/jaq) — A jq clone focussed on correctness, speed, and simplicity.
- [jj](https://github.com/martinvonz/jj) — A Git-compatible VCS that is both simple and powerful.
- [jless](https://github.com/PaulJuliusMartinez/jless) — jless is a command-line JSON viewer designed for reading, exploring, and searching through JSON data.
- [Laconic](https://github.com/yungSNAT/Laconic) — Australian English prose linter (`laconic-check`), MCP server, WebAssembly browser checker and agent writing skill that flags dropped or altered facts.
- [local-clone-backup](https://github.com/yungSNAT/local-clone-backup) — Backs up local clones and worktrees of GitHub repositories as Git bundles, restoring and checking each bundle before keeping it.
- [lurk](https://github.com/JakWai01/lurk) — A pretty (simple) alternative to strace.
- [mask](https://github.com/jacobdeichert/mask) — 🎭 A CLI task runner defined by a simple markdown file.
- [mise](https://github.com/jdx/mise) –  dev tools, env vars, task runner.
- [mitts](https://github.com/alex09x/mitts) — A Rust-first build system that reads Cargo.toml and Cargo.lock and shares compiled artifacts across projects and worktrees through a content-addressed cache.
- [nika](https://github.com/supernovae-st/nika) — Workflow engine for AI: .nika.yaml DAGs statically checked before execution (schema, permits, cost), tamper-evident traces after; local-first, MCP client and server.
- [onefetch](https://github.com/o2sh/onefetch) – Command-line Git information tool.
- [omnigraph](https://github.com/ModernRelay/omnigraph) — "Typed graph database where agents branch and merge like Git. S3-native, traversal + vector + BM25 in one runtime."
- [oxid](https://github.com/ops0-ai/oxid) - Infrastructure as code engine that runs Terraform and OpenTofu configurations, with state in SQLite or PostgreSQL.
- [pastel](https://github.com/sharkdp/pastel) — A command-line tool to generate, analyze, convert and manipulate colors.
- [qsv](https://github.com/dathere/qsv) — Blazing-fast Data-Wrangling toolkit.
- [rfrp](https://github.com/HuChengSheng/rfrp) — High-performance Rust reverse proxy for NAT traversal with frp compatibility and a native mode supporting TLS 1.3 and automatic compression.
- [riff](https://github.com/walles/riff) – A diff filter highlighting which line parts have changed.
- [rootstock](https://github.com/bodasooqa/rootstock) — Create projects from versioned git templates and update them by three-way merge without losing local edits; a single-binary alternative to Copier.
- [rust-intelligence](https://github.com/alex09x/rust-intelligence) — A Rust language server that answers from an on-disk index written by rustc during cargo check, instead of holding the whole project in memory.
- [rust_sqlite](https://github.com/joaoh82/rust_sqlite) — Simple embedded database modeled off SQLite in Rust
- [rust_kanban](https://github.com/yashs662/rust_kanban) — A kanban board for the terminal built with ❤️ in Rust.
- [sccache](https://github.com/mozilla/sccache) — sccache is a [ccache](https://ccache.dev/)-like compiler caching tool.
- [sem](https://github.com/Ataraxy-Labs/sem) - Semantic version control on top of Git: entity-level diffs, blame, and cross-file impact analysis (28 languages via tree-sitter), built for coding agents.
- [silicon](https://github.com/Aloxaf/silicon) — Silicon is an alternative to [Carbon](https://github.com/dawnlabs/carbon) implemented in Rust. It can render your source code into a beautiful image.
- [slumber](https://github.com/LucasPickering/slumber) — Terminal-based HTTP/REST client.
- [sqleibniz](https://github.com/xNaCly/sqleibniz) – LSP and analysis cli for sql. Check for valid syntax, semantics and perform dynamic analysis.
- [steel](https://github.com/mattwparas/steel) — An embedded scheme interpreter in Rust.
- [StyLua](https://github.com/JohnnyMorganz/StyLua) — An opinionated Lua code formatter.
- [supercov](https://github.com/supercorp-ai/supercov) — Line, branch and MC/DC coverage per test on stable Rust, by wrapping `cargo test` or `cargo nextest run`.
- [Synaps](https://github.com/HaseebKhalid1507/SynapsCLI) — Terminal AI agent runtime with parallel subagents, MCP, and plugins.
- [tealdeer](https://github.com/dbrgn/tealdeer) — A very fast implementation of tldr in Rust.
- [tlrc](https://github.com/tldr-pages/tlrc) — A tldr client written in Rust.
- [tinty](https://github.com/tinted-theming/tinty) — A base16 and base24 color scheme manager.
- [tokei](https://github.com/XAMPPRocky/tokei) — Count your code, quickly.
- [Tura](https://github.com/Tura-AI/tura) — Tura is a local, open-source coding agent for developers who are tired of vague skill claims, token-saving extensions with no evidence, and agents that change a repository before understanding it.
- [ugdb](https://github.com/ftilde/ugdb) — An alternative TUI for gdb wrote in Rust.
- [VidaiMock](https://github.com/vidaiUK/VidaiMock) — Mock server for LLM APIs (OpenAI, Anthropic, Gemini, Bedrock and more) with realistic streaming and tool calls, as a binary, Docker image or Rust library.
- [xsv](https://github.com/BurntSushi/xsv) — A fast CSV command line toolkit written in Rust.
- [ZeroLog Pipeline Converter](https://github.com/ZerologCH/pipeline-converter) — Local-first Rust/WebAssembly CLI (`zl-pipeline-convert`) and browser tool (MIT) that converts CI/CD pipelines across 12 platforms with Execution DAG/Mermaid export, supply-chain pin auditing, and SARIF 2.1.0 security diagnostics.

## Editor

- [amp](https://github.com/jmacdonald/amp) — A text editor for your terminal.
- [DESIGN:OS Studio](https://github.com/jangtrinh/design-os-studio) — Free native interface design editor for macOS, Windows and Linux that opens and saves .fig files, with a built-in MCP server so AI coding agents can edit the open file.
- [gnvim](https://github.com/vhakulinen/gnvim) — GNvim, Neovim GUI aiming for rich code editing experience without any unnecessary web bloat.
- [helix](https://github.com/helix-editor/helix) — A post-modern modal text editor.
- [IDE TEA](https://github.com/fabiocmazzo/idetea) — A fast, quiet IDE written in pure Rust with iced, built for working side by side with coding agents.
- [iota](https://github.com/gchp/iota) — A terminal-based text editor written in Rust.
- [Koru](https://github.com/koruworks/mono) - Local-first workspace for notes, docs and files with a native Rust UI, code blocks and terminal tabs, storing notes in a local database on Windows and macOS.
- [lapce](https://github.com/lapce/lapce) — Lightning-fast and Powerful Code Editor written in Rust.
- [neovide](https://github.com/Kethku/neovide) — No Nonsense Neovim Client in Rust.
- [PinkDown](https://github.com/3xian/PinkDown) — Fast native split-pane Markdown editor and reader for Windows and macOS, built with Rust and egui.
- [qnote](https://github.com/Omibranch/qnote) — Minimal frameless notepad for Linux with Markdown preview, PDF export via Typst, OCR via Tesseract, and version history. Built with Tauri 2.
- [Rivet Edit](https://github.com/rivetsoft/apps/tree/main/apps/rivet-edit) — A lightweight code editor for Linux written in Rust with egui, with tree-sitter highlighting and color themes.
- [rnote](https://github.com/flxzt/rnote) — Sketch and take handwritten notes.
- [TUI-Journal](https://github.com/AmmarAbouZor/tui-journal) — Your journal app if you live in a terminal.
- [xi-editor](https://github.com/xi-editor/xi-editor) — A modern editor with a backend written in Rust.
- [zed](https://github.com/zed-industries/zed) — Code at the speed of thought.

## Others

- [404ME](https://github.com/DamienDrash/404me) - Local CLI and desktop app (alpha) that drafts GDPR objection and erasure requests to data brokers and people-search sites and tracks their deadlines; includes a local MCP server.
- [ApollinaireASCII](https://github.com/yungSNAT/ApollinaireASCII) — ASCII art generator turning images, video, text and Mermaid diagrams into printable ASCII characters, with CLI, library, MCP server and browser editor.
- [bartib](https://github.com/nikolassv/bartib) - A simple timetracker for the command line.
- [coreutils](https://github.com/uutils/coreutils) – Cross-platform Rust rewrite of the GNU coreutils.
- [DiogenesLamp](https://github.com/yungSNAT/DiogenesLamp) — CLI and local web viewer that scrapes and indexes Yupoo seller catalogues onto one searchable page.
- [faro](https://github.com/harababurel/faro) — A Signal client for the terminal, built for tmux and SSH, with a command palette, themes and inline images.
- [fend](https://github.com/printfn/fend) — Arbitrary-precision unit-aware calculator.
- [gittype](https://github.com/unhappychoice/gittype) - A code-typing game that turns your source code into typing challenges.
- [himalaya](https://github.com/soywod/himalaya) – 📫 CLI email client written in Rust.
- [inlyne](https://github.com/Inlyne-Project/inlyne) — A GPU powered yet browserless tool to help you quickly view markdown files in the blink of an eye.
- [kanata](https://github.com/jtroo/kanata) - Improve keyboard comfort and usability with advanced customization.
- [kwant](https://github.com/alexsergivan/kwant) — Self-hosted team of AI bots in one Rust binary (Tokio, Axum, SQLite): bots hand work to each other with @mentions, routines run on a schedule, and risky steps wait for approval.
- [md-tui](https://github.com/henriklovhaug/md-tui) - A TUI application for viewing markdown files.
- [nginr](https://github.com/svviitzerland/nginr) — A web server and reverse proxy with automatic HTTPS, HTTP and TCP load balancing, a short config file and an importer for nginx configs.
- [OpenTypeless](https://github.com/tover0314-w/opentypeless) — Cross-platform AI voice typing desktop app built with Tauri.
- [see](https://github.com/guilhermeprokisch/see) - A file visualization tool for terminal, offering advanced code viewing capabilities, Markdown rendering, and more. It provides syntax highlighting, emoji support, and image rendering capabilities, offering a visually appealing way to view various file types directly in your console.
- [poketex](https://github.com/ckaznable/poketex) – Simple Pokedex based on TUI(Terminal User Interface).
- [ratatui](https://github.com/ratatui/ratatui) — A Rust crate for cooking up terminal user interfaces (TUIs).
- [rustdesk](https://github.com/rustdesk/rustdesk) — The best open source remote desktop client software.
- [Rustyard](https://github.com/rustyardorg/rustyard) — Open-source app store and package manager for apps written in Rust, with a desktop app and a CLI for Windows, macOS and Linux. https://rustyard.store
- [SubnetDesk](https://github.com/zibo-chen/SubnetDesk) — LAN/VPN-only remote desktop that connects directly by IP or hostname without public rendezvous or relay services.
- [screenpipe](https://github.com/screenpipe/screenpipe) — Local 24/7 screen & mic recorder that indexes OCR, accessibility, and audio transcripts for AI search and agents (works with Ollama).
- [shadowsocks-rust](https://github.com/shadowsocks/shadowsocks-rust) — A Rust port of shadowsocks
- [sudo.rs](https://github.com/memorysafety/sudo-rs) — A safety oriented and memory safe implementation of sudo and su written in Rust.
- [takhrij](https://github.com/codercor/takhrij) — Offline deterministic Rust/WASM citation linter, SARIF 2.1.0 scanner, and stdio MCP server for Quran and classical Arabic hadith corpora.
- [vaultwarden](https://github.com/dani-garcia/vaultwarden) — Unofficial Bitwarden compatible server written in Rust, formerly known as bitwarden_rs.
- [youtube-tui](https://github.com/Siriusmart/youtube-tui) – An aesthetically pleasing YouTube TUI written in Rust.
- [ytermusic](https://github.com/ccgauche/ytermusic) — An in terminal youtube music client with focus on privacy, simplicity and performance.
- [zola](https://github.com/getzola/zola) — A fast static site generator in a single binary with everything built-in. https://www.getzola.org
- [zerobrew](https://github.com/lucasgelfond/zerobrew) – A drop-in, 5-20x faster, experimental Homebrew alternative.

## Security

- [fnprint](https://github.com/1rhino2/fnprint) - Behavioral function fingerprinting; names functions in stripped ELF binaries and patch-diffs vuln vs patched builds by microexecution.
- [HadesHelm](https://github.com/yungSNAT/HadesHelm) — Offline CLI preparing Australian Privacy Act 1988 access, correction and deletion requests for data brokers, recruiters and businesses.

- [n01d-forge](https://github.com/bad-antics/n01d-forge) — Native GUI image burner with LUKS/VeraCrypt encryption support for creating secure bootable drives.
- [n01d-machine](https://github.com/bad-antics/n01d-machine) — Secure VM manager with Tor/VPN integration, sandbox isolation, and network compartmentalization.
- [BTC Migration Kit](https://github.com/btcmigrationkit/btc-migration-kit) - Desktop app and CLI that tell, for each unspent output of a Bitcoin wallet, whether the chain already shows its public key (BIP 362), and prepare unsigned PSBTs to move the exposed ones with the signer you already use.

Thanks these authors.
