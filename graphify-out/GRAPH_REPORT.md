# Graph Report - Trik_Klip  (2026-07-11)

## Corpus Check
- 155 files · ~136,690 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 1123 nodes · 1822 edges · 208 communities (67 shown, 141 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 43 edges (avg confidence: 0.78)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `799949bf`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- QLabel
- StreamClipper.jsx (React prototype)
- AppState
- OpenAiCompatProvider struct
- provider_registry.rs
- LlmProvider trait
- ANALYSIS_SYSTEM_PROMPT constant
- StreamClipper.jsx
- pipeline.rs
- Trik_Klip
- QDialog
- chunk_transcript
- stores.ts
- claude_cli.rs (Claude CLI subprocess provider)
- Exception
- whisper.rs
- mod.rs
- RATE_LIMIT_PHRASES heuristic
- package.json
- releases/ (published artifacts depot)
- About Profile Image
- Trik_Klip
- codex_cli.rs
- mod.rs
- ensure_downloaded
- LicenseResult struct
- Azure Trusted Signing Stub
- requirements.txt (legacy Python deps)
- cli.rs
- compilerOptions
- PremiereConfig
- init_pool (sqlx WAL)
- Concept: ProgressEvent broadcast over SSE
- definitions
- OpenAI Whisper
- definitions
- definitions
- KdenliveConfig
- properties
- properties
- licensing.rs
- properties
- Settings
- permissions
- webviews
- webviews
- webviews
- CapabilityRemote
- CapabilityRemote
- CapabilityRemote
- Deploy Trik_Klip
- permissions
- permissions
- lib.rs
- Capability
- Capability
- Capability
- parse_whisper_timestamp
- claude_cli.rs
- desktop-schema.json
- API Fetch Module
- SSE Progress Subscription
- linux-schema.json
- CLI Parser Struct
- PipelineParams request type
- GET /api/providers/{name}/models
- POST /api/providers/test
- build_python/ (PyInstaller intermediate depot)
- windows-schema.json
- build.md
- local
- local
- local
- tauri.linux.conf.json
- Project Notes for AI Agents
- Identifier
- ShellScopeEntryAllowedArgs
- ShellScopeEntryAllowedArgs
- Identifier
- Target
- metrics/ (pre-computed cloc depot)
- index.html (Tauri WebView shell)
- update_metrics.sh
- theme.ts
- AnthropicProvider (re-used from anthropic.rs)
- Claude Code CLI
- Gyan.dev FFmpeg builds
- HuggingFace ggml-base.bin
- Nuldrums Launcher distribution
- whisper.cpp (Vulkan build)
- Concept: AtomicBool pipeline_running mutex
- AVAILABLE_MODELS constant
- AnalysisChunk (rust)
- ClipSuggestion (rust)
- CutEntry (parsed CUT LIST)
- LlmProvider trait (implied)
- ProgressEvent SSE enum
- TranscriptSegment (rust)
- VolumeSpike (rust)
- analyze_chunk (single-chunk LLM call)
- annotate_chunks_with_spikes
- apply_creation_flags (CREATE_NO_WINDOW)
- build_editing_prompt
- build_system_prompt
- cancel module (watch-based cancellation)
- chunk_transcript (sliding window)
- chunking module
- clip_scoring module
- db module (SQLite pool + migrations)
- run_migrations (CREATE TABLE IF NOT EXISTS)
- detect_volume_spikes (rust)
- ensure_downloaded (HF streaming download)
- extract_audio (rust, 16kHz mono WAV)
- extract_clip (stream copy + AAC)
- extract_slice (cut list slices)
- ffmpeg subprocess wrappers
- find_clips (parallel LLM analysis + dedup)
- fmt_time (rust)
- generate_visual_aids
- get_duration (ffprobe)
- trik-klip-core crate root (lib.rs)
- Rust licensing module (Gumroad)
- AnthropicProvider (direct HTTP)
- Rust core data models
- prompts module (system + editing templates)
- resolve_path (model path resolution)
- spike_detection (RMS-based)
- strip_fences (markdown JSON cleanup)
- transcribe (whisper-cli wrapper)
- verify_license (rust)
- visuals module (per-slice image scrape)
- wait_cancelled (tokio select helper)
- whisper module (whisper-cli subprocess)
- whisper_models catalog + downloader
- gemini.rs (Gemini API provider)
- llm/mod.rs (LLM provider module root)
- openai_compat.rs (OpenAI-compatible provider)
- provider_registry.rs (factory + model lists)
- provider.rs (LlmProvider trait)
- resources/ (runtime bundled assets depot)
- CHANGELOG.md (release history)
- README.md (project overview)
- RELEASE_README.md (end-user docs)
- QMainWindow
- QObject
- QThread
- QWidget
- Rationale: Audio sidecar for verifying whisper hallucinations
- Rationale: Delete ~900MB WAV after clips.json written
- Rationale: Local build, CI distribute — Vulkan whisper.cpp
- Rationale: Seed model cache before async refresh
- Rationale: Skip source file hashing on extract (multi-GB)
- Rationale: PyInstaller needs clean build venv (pathlib conflict)
- Rationale: Premiere UXP track-index offset workaround
- build_routes router
- GET /api/providers
- POST /api/pipeline/load-saved
- POST /api/pipeline/analyze handler
- POST /api/pipeline/extract handler
- GET /api/pipeline/progress SSE
- POST /api/pipeline/run handler
- POST /api/pipeline/slices handler
- POST /api/pipeline/transcribe handler
- POST /api/license/verify
- POST /api/slices/premiere-prompt
- AppState (db, settings, progress_tx)
- AppState::collect_api_keys
- init_tracing (file+stderr subscribers)
- log_request middleware
- AppState::refresh_provider_models
- start_server bootstrap
- App.svelte (Root Component)
- ClipCard Component
- DropZone Component
- LicenseGate Component
- LogPanel Component
- ProgressBar Component
- Svelte Stores
- Frontend Theme Constants
- Shared TypeScript Types
- main.ts (Svelte Mount)
- About Tab
- Extract Tab
- Settings Tab
- Slice Tab
- Transcribe Tab
- Tauri build.rs
- CLI Commands Enum (10 subcommands)
- Commands::Run full pipeline (6 steps)
- env_search_paths (.env lookup order)
- resolve_resources_dir (exe/NSIS/dev fallback)
- AppError enum
- AppError IntoResponse impl
- reconstruct_clip_suggestion_from_prompt (Python compat)
- run_full_pipeline orchestrator
- PremiereConfig (banners, positions)
- load_config / save_config (system_state)
- PREMIERE_PROMPT_INTRO template
- get_api_port Tauri Command
- Tauri lib.rs (App Entry)

## God Nodes (most connected - your core abstractions)
1. `AppState` - 57 edges
2. `AppError` - 30 edges
3. `run_full_pipeline_inner()` - 24 edges
4. `LlmProvider trait` - 18 edges
5. `run_transcribe_only_inner()` - 17 edges
6. `process_single_clip_dir()` - 17 edges
7. `run_analyze_only_inner()` - 16 edges
8. `provider_models()` - 15 edges
9. `generate_visual_aids()` - 14 edges
10. `compilerOptions` - 14 edges

## Surprising Connections (you probably didn't know these)
- `trik_klip_lib::run entry` --conceptually_related_to--> `index.html (Tauri WebView shell)`  [INFERRED]
  src-tauri/src/main.rs → index.html
- `About Profile Avatar (public)` --semantically_similar_to--> `About Profile Avatar (assets duplicate)`  [INFERRED] [semantically similar]
  public/about_profile.png → assets/about_profile.png
- `run_analyze_only_inner()` --calls--> `chunk_transcript()`  [INFERRED]
  src-tauri/src/server/pipeline.rs → crates/trik-klip-core/src/chunking.rs
- `run_full_pipeline_inner()` --calls--> `chunk_transcript()`  [INFERRED]
  src-tauri/src/server/pipeline.rs → crates/trik-klip-core/src/chunking.rs
- `run_analyze_only_inner()` --calls--> `annotate_chunks_with_spikes()`  [INFERRED]
  src-tauri/src/server/pipeline.rs → crates/trik-klip-core/src/chunking.rs

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **End-to-end clip pipeline (audio → spikes → chunks → LLM scoring → clips)** — core_extract_audio, core_detect_volume_spikes, core_transcribe, core_chunk_transcript, core_annotate_chunks_with_spikes, core_find_clips, core_extract_clip [INFERRED 0.90]
- **Cooperative cancellation pattern across long-running stages** — core_wait_cancelled, core_extract_audio, core_extract_clip, core_extract_slice, core_ensure_downloaded, core_transcribe, core_generate_visual_aids [EXTRACTED 0.95]
- **ProgressEvent SSE producers (stages that emit UI progress)** — core_ProgressEvent, core_extract_audio, core_ensure_downloaded, core_find_clips, core_transcribe, core_generate_visual_aids, core_detect_volume_spikes [EXTRACTED 0.90]
- **LlmProvider trait implementations** — crates_trik_klip_core_src_llm_provider_llmprovider, crates_trik_klip_core_src_llm_claude_cli_claudecliprovider, crates_trik_klip_core_src_llm_gemini_geminiprovider, crates_trik_klip_core_src_llm_openai_compat_openaicompatprovider, anthropic_provider_ref [EXTRACTED 1.00]
- **App.svelte tabs router (5 tabs)** — src_app_svelte, src_tabs_transcribe_svelte, src_tabs_extract_svelte, src_tabs_slice_svelte, src_tabs_settings_svelte [EXTRACTED 0.95]
- **Pipeline progress SSE flow** — tauri_run, src_lib_sse_connectprogress, src_lib_stores_ts, src_components_progressbar_svelte [INFERRED 0.85]
- **Dynamic API port discovery** — tauri_find_free_port, tauri_get_api_port, src_lib_api_getapibase [EXTRACTED 0.95]
- **HTTP Routing Stack (router + middleware + error model)** — routes_build_routes, server_log_request, src_tauri_src_server_error_app_error [EXTRACTED 0.90]
- **Release Flow (local build + CI distribute + launcher)** — doc_release_md, rationale_local_build, cite_nuldrums_launcher [EXTRACTED 0.90]

## Communities (208 total, 141 thin omitted)

### Community 2 - "AppState"
Cohesion: 0.09
Nodes (79): D, Event, Infallible, Item, Json, PipelineParams, Query, Router (+71 more)

### Community 3 - "OpenAiCompatProvider struct"
Cohesion: 0.10
Nodes (17): AnthropicProvider, Client, Result, Self, String, GeminiProvider struct, Client, Result (+9 more)

### Community 4 - "provider_registry.rs"
Cohesion: 0.24
Nodes (25): default_anthropic_models(), default_claude_code_models(), default_codex_cli_models(), default_gemini_models(), default_grok_models(), default_ollama_models(), default_openai_models(), fetch_anthropic_models() (+17 more)

### Community 5 - "LlmProvider trait"
Cohesion: 0.07
Nodes (54): analyze_chunk(), Candidate, ChunkAnalysis, find_clips(), Arc, ClipSuggestion, Option, ProgressEvent (+46 more)

### Community 7 - "StreamClipper.jsx"
Cohesion: 0.33
Nodes (7): buildWindows(), ClipCard(), fmtTime(), parseTranscript(), StreamClipper(), TYPE_COLORS, TYPE_ICONS

### Community 8 - "pipeline.rs"
Cohesion: 0.12
Nodes (49): AnalyzeOnlyParams, check_cancel(), cleanup_audio_artifacts(), ClipSliceInfo, copy_audio_sidecar(), default_language(), extract_prompt_field(), ExtractedClipInfo (+41 more)

### Community 9 - "Trik_Klip"
Cohesion: 0.05
Nodes (38): Dev loop, Prerequisites, Release build, Trik_Klip — Build Guide, Trik_Klip Changelog, v1.0.00, v1.0.01_a, v1.0.01_b (+30 more)

### Community 11 - "chunk_transcript"
Cohesion: 0.11
Nodes (29): Array1, annotate_chunks_with_spikes(), chunk_transcript(), empty_segments_returns_empty(), make_segments(), no_spikes_leaves_text_unchanged(), overlapping_windows(), TranscriptSegment (+21 more)

### Community 12 - "stores.ts"
Cohesion: 0.06
Nodes (45): ../assets/about_profile.png, ../lib/api, ../lib/stores, ../lib/types, @tauri-apps/plugin-dialog, ../components/ClipCard.svelte, ../components/DropZone.svelte, ../components/ProgressBar.svelte (+37 more)

### Community 15 - "whisper.rs"
Cohesion: 0.11
Nodes (28): Command, apply_creation_flags(), extract_audio(), extract_clip(), extract_slice(), get_duration(), CancelRx, Option (+20 more)

### Community 16 - "mod.rs"
Cohesion: 0.15
Nodes (24): delete_provider_profile(), get_system_state(), get_transcript_by_hash(), init_pool(), list_provider_profiles(), Option, Result, SqlitePool (+16 more)

### Community 18 - "package.json"
Cohesion: 0.08
Nodes (25): dependencies, @tauri-apps/plugin-dialog, devDependencies, svelte, @sveltejs/vite-plugin-svelte, @tauri-apps/api, @tauri-apps/cli, typescript (+17 more)

### Community 19 - "releases/ (published artifacts depot)"
Cohesion: 0.67
Nodes (3): releases/ (published artifacts depot), src-tauri/target/ (Cargo build depot), RELEASE.md (local build + CI distribute)

### Community 20 - "About Profile Image"
Cohesion: 0.25
Nodes (9): About Tab (Svelte Component Usage), About Profile Avatar (assets duplicate), Profile/Branding Artwork, Stylized Figure with Geometric Mask and Wild Hair, About Profile Image, Black and White Ink/Brush Illustration Style, Nuldrums Brand Identity, Stylized Profile Avatar Artwork (+1 more)

### Community 21 - "Trik_Klip"
Cohesion: 0.08
Nodes (24): Analysis Tab, Application Tabs, Claude Code (Subscription -- No API Key, Uses Your Pro/Max Plan), Clip Extraction Panel, Cloud Providers (API Key Required), Content Types, Editing Tab, File Paths Tab (+16 more)

### Community 22 - "codex_cli.rs"
Cohesion: 0.21
Nodes (18): call_codex_cli(), CodexCliProvider, CodexError, find_codex(), find_codex_uncached(), is_available(), parse_codex_jsonl(), resolve_native_codex_exe() (+10 more)

### Community 23 - "mod.rs"
Cohesion: 0.12
Nodes (16): AtomicBool, Next, Request, init_tracing(), log_request(), Arc, HashMap, Option (+8 more)

### Community 24 - "ensure_downloaded"
Cohesion: 0.16
Nodes (17): is_cancelled(), CancelRx, Option, wait_cancelled(), ensure_downloaded(), filename_for(), huggingface_url(), resolve_path() (+9 more)

### Community 28 - "cli.rs"
Cohesion: 0.25
Nodes (18): Cli, Commands, create_provider(), default_output(), exit_error(), find_clip_mp4(), main(), read_json_file() (+10 more)

### Community 29 - "compilerOptions"
Cohesion: 0.11
Nodes (17): src/**/*.svelte, src/**/*.ts, compilerOptions, allowJs, checkJs, esModuleInterop, forceConsistentCasingInFileNames, isolatedModules (+9 more)

### Community 30 - "PremiereConfig"
Cohesion: 0.21
Nodes (16): banner_filename(), BannerEntry, build_prompt(), filter_valid_banners(), load_config(), PremiereConfig, BannerEntry, Default (+8 more)

### Community 34 - "definitions"
Cohesion: 0.12
Nodes (16): definitions, Number, PermissionEntry, ShellScopeEntryAllowedArg, Target, Value, anyOf, description (+8 more)

### Community 36 - "definitions"
Cohesion: 0.12
Nodes (16): definitions, Number, PermissionEntry, ShellScopeEntryAllowedArg, Target, Value, anyOf, description (+8 more)

### Community 37 - "definitions"
Cohesion: 0.12
Nodes (16): definitions, Number, PermissionEntry, ShellScopeEntryAllowedArg, ShellScopeEntryAllowedArgs, Value, anyOf, description (+8 more)

### Community 38 - "KdenliveConfig"
Cohesion: 0.24
Nodes (14): BannerEntry, build_prompt(), ClipLayer, filter_valid_banners(), KdenliveConfig, load_config(), BannerEntry, Default (+6 more)

### Community 39 - "properties"
Cohesion: 0.13
Nodes (15): properties, default, description, type, type, array, null, description (+7 more)

### Community 40 - "properties"
Cohesion: 0.13
Nodes (15): properties, default, description, type, type, array, null, description (+7 more)

### Community 41 - "licensing.rs"
Cohesion: 0.26
Nodes (13): clear_license(), GumroadPurchase, GumroadResponse, license_path(), LicenseResult, load_saved_license(), Client, Option (+5 more)

### Community 42 - "properties"
Cohesion: 0.15
Nodes (13): properties, Identifier, default, description, type, description, oneOf, type (+5 more)

### Community 43 - "Settings"
Cohesion: 0.29
Nodes (7): env_or(), PathBuf, Result, Self, String, Vec, Settings

### Community 44 - "permissions"
Cohesion: 0.17
Nodes (12): $ref, array, null, description, items, type, uniqueItems, description (+4 more)

### Community 45 - "webviews"
Cohesion: 0.20
Nodes (10): type, webviews, windows, items, description, items, type, description (+2 more)

### Community 46 - "webviews"
Cohesion: 0.20
Nodes (10): type, webviews, windows, items, description, items, type, description (+2 more)

### Community 47 - "webviews"
Cohesion: 0.20
Nodes (10): type, webviews, windows, items, description, items, type, description (+2 more)

### Community 48 - "CapabilityRemote"
Cohesion: 0.22
Nodes (9): description, properties, required, type, CapabilityRemote, urls, urls, description (+1 more)

### Community 49 - "CapabilityRemote"
Cohesion: 0.22
Nodes (9): description, properties, required, type, CapabilityRemote, urls, urls, description (+1 more)

### Community 50 - "CapabilityRemote"
Cohesion: 0.22
Nodes (9): description, properties, required, type, CapabilityRemote, urls, urls, description (+1 more)

### Community 51 - "Deploy Trik_Klip"
Cohesion: 0.25
Nodes (7): Arguments, Deploy Trik_Klip, Failure handling, Pre-flight checks (do these BEFORE bumping the version), Steps, Version scheme, What the CI workflow does (for reference)

### Community 52 - "permissions"
Cohesion: 0.29
Nodes (7): $ref, description, items, type, uniqueItems, items, permissions

### Community 53 - "permissions"
Cohesion: 0.29
Nodes (7): $ref, description, items, type, uniqueItems, items, permissions

### Community 54 - "lib.rs"
Cohesion: 0.43
Nodes (6): ApiPort, find_free_port(), get_api_port(), Option, State, run()

### Community 55 - "Capability"
Cohesion: 0.33
Nodes (6): description, required, type, Capability, identifier, permissions

### Community 56 - "Capability"
Cohesion: 0.33
Nodes (6): description, required, type, Capability, identifier, permissions

### Community 57 - "Capability"
Cohesion: 0.33
Nodes (6): description, required, type, Capability, identifier, permissions

### Community 59 - "claude_cli.rs"
Cohesion: 0.21
Nodes (16): call_claude_cli(), ClaudeCliProvider struct, CliError enum, find_claude(), find_claude_uncached(), is_available(), CancelRx, Client (+8 more)

### Community 60 - "desktop-schema.json"
Cohesion: 0.40
Nodes (4): anyOf, description, $schema, title

### Community 63 - "linux-schema.json"
Cohesion: 0.40
Nodes (4): anyOf, description, $schema, title

### Community 68 - "build_python/ (PyInstaller intermediate depot)"
Cohesion: 1.00
Nodes (3): build_python/ (PyInstaller intermediate depot), dist_python/ (PyInstaller output depot), BUILD.md (legacy PyInstaller build)

### Community 69 - "windows-schema.json"
Cohesion: 0.40
Nodes (4): anyOf, description, $schema, title

### Community 70 - "build.md"
Cohesion: 0.50
Nodes (3): Build, Publish, Version Bumping

### Community 71 - "local"
Cohesion: 0.50
Nodes (4): default, description, type, local

### Community 72 - "local"
Cohesion: 0.50
Nodes (4): default, description, type, local

### Community 73 - "local"
Cohesion: 0.50
Nodes (4): default, description, type, local

### Community 74 - "tauri.linux.conf.json"
Cohesion: 0.50
Nodes (3): app, windows, $schema

### Community 76 - "Identifier"
Cohesion: 0.67
Nodes (3): Identifier, description, oneOf

### Community 77 - "ShellScopeEntryAllowedArgs"
Cohesion: 0.67
Nodes (3): ShellScopeEntryAllowedArgs, anyOf, description

### Community 78 - "ShellScopeEntryAllowedArgs"
Cohesion: 0.67
Nodes (3): ShellScopeEntryAllowedArgs, anyOf, description

### Community 79 - "Identifier"
Cohesion: 0.67
Nodes (3): Identifier, description, oneOf

### Community 80 - "Target"
Cohesion: 0.67
Nodes (3): Target, description, oneOf

## Knowledge Gaps
- **381 isolated node(s):** `TYPE_COLORS`, `TYPE_ICONS`, `name`, `private`, `version` (+376 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **141 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `LlmProvider trait` connect `LlmProvider trait` to `OpenAiCompatProvider struct`, `provider_registry.rs`, `pipeline.rs`, `codex_cli.rs`, `mod.rs`, `claude_cli.rs`, `cli.rs`?**
  _High betweenness centrality (0.102) - this node is a cross-community bridge._
- **Why does `AppState` connect `AppState` to `pipeline.rs`, `Settings`, `mod.rs`?**
  _High betweenness centrality (0.062) - this node is a cross-community bridge._
- **Why does `process_single_clip_dir()` connect `pipeline.rs` to `LlmProvider trait`, `whisper.rs`?**
  _High betweenness centrality (0.037) - this node is a cross-community bridge._
- **What connects `TYPE_COLORS`, `TYPE_ICONS`, `name` to the rest of the system?**
  _381 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `AppState` be split into smaller, more focused modules?**
  _Cohesion score 0.08698207464002351 - nodes in this community are weakly interconnected._
- **Should `OpenAiCompatProvider struct` be split into smaller, more focused modules?**
  _Cohesion score 0.10160427807486631 - nodes in this community are weakly interconnected._
- **Should `LlmProvider trait` be split into smaller, more focused modules?**
  _Cohesion score 0.07080200501253132 - nodes in this community are weakly interconnected._