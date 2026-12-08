# Changelog

## 0.1.5 — 2026-12-08

- **OCR engine upgraded:** `rapidocr-onnxruntime` 1.4.4 (PP-OCRv4) is replaced by
  `rapidocr` 3.x (PP-OCRv6 small, ONNX Runtime CPU). Chinese text and numbers are
  noticeably more accurate and a warm frame takes roughly half the time. The public
  `ocr_image()` contract (`text` / `score` / `box`) is unchanged, so `mk ocr`,
  `mk watch` and the MCP server need no changes. `vision`/`all` extras now install
  `rapidocr>=3.10,<4` plus `onnxruntime`.

## 0.1.4 — 2026-11-22

- Add `.github/workflows/publish.yml`: releases are published to PyPI from CI
  with Trusted Publishing (OIDC), no API token stored in the repo.
- The workflow refuses to publish when the tag and `pyproject.toml` version differ.

## 0.1.3 — 2026-11-22

- Fix project URLs in package metadata (`Homepage` pointed at a placeholder).
- No functional changes.

## 0.1.2 — 2026-11-22

- **Packaging:** import package renamed from `mediakit` to `mediakit_cli`.
  PyPI already has a `mediakit` package (a YouTube downloader); installing both
  would have made the two `mediakit/` directories collide. The distribution
  name stays `mediakit-cli` and the CLI stays `mk`.
- No functional changes.

## 0.1.1 — 2026-11-22

- Fix: importing `mediakit.auto` no longer requires OpenCV, so a core-only
  install (`pip install mediakit-cli`) passes the test suite and can plan
  montages without the `vision` extra.
- CI now runs on Ubuntu and Windows across Python 3.10–3.12 and is green.

## 0.1.0 — 2026-11-22

First public release.

- 17 CLI subcommands: `probe`, `shots`, `frames`, `shotcard`, `ocr`, `index`,
  `search`, `watch`, `subs`, `subqa`, `polish`, `voices`, `dub`, `lyrics`,
  `music`, `edit`, `auto`.
- MCP server (`mediakit-mcp`) exposing 12 tools over stdio.
- Pause-aware subtitle line breaking with word timestamps, karaoke `\kf`
  output, PlayRes calibration and a reading-speed QA pass.
- Beat-synced montage generator with section-aware pacing, `xfade` video
  transitions and `acrossfade` audio transitions.
- Local VLM shot descriptions, CLIP frame search, SAPI dubbing,
  vocal-separation lyric pipeline.
- Benchmarks in `tools/` for retrieval recall, lyric CER and beat tracking.

Known limitations are listed in the README; they are measured, not assumed.
