<div align="center">

<h1 style="margin-bottom: 4px;">Aritro Saha</h1>

<p>
  <b>Software Engineer 1</b> at <b>Bristol Myers Squibb</b> · Hyderabad, India<br/>
  <i>Python • AWS • Databricks • GenAI • Distributed Systems</i>
</p>

<p>
  <a href="https://www.aritro.cloud/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-%230969da.svg?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/></a>&nbsp;
  <a href="https://www.linkedin.com/in/aritro-saha/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>&nbsp;
  <a href="https://twitter.com/halcyon_past" target="_blank"><img src="https://img.shields.io/badge/Twitter-%231DA1F2.svg?style=flat-square&logo=Twitter&logoColor=white" alt="Twitter"/></a>&nbsp;
  <a href="https://www.youtube.com/@veripyed" target="_blank"><img src="https://img.shields.io/badge/YouTube-%23FF0000.svg?style=flat-square&logo=YouTube&logoColor=white" alt="YouTube"/></a>&nbsp;
  <a href="https://komarev.com/ghpvc/?username=halcyon-past"><img src="https://komarev.com/ghpvc/?username=halcyon-past&label=Visits&color=6e40c9&style=flat-square" alt="Profile Views"/></a>
</p>

</div>

---

## Upstream Open-Source Contributions (Merged PRs)

| Ecosystem | Project | Merged PR | Summary |
| :--- | :--- | :--- | :--- |
| **Test & Browser Automation** | [**microsoft/playwright**](https://github.com/microsoft/playwright) | [**#44575**](https://github.com/microsoft/playwright/pull/44575), [**#44114**](https://github.com/microsoft/playwright/pull/44114) | Exposed deduplicated `testInfo.locks` ([#44570](https://github.com/microsoft/playwright/issues/44570)); fixed `TypeError` crash in `CoverageReporter` for empty lcov branch locations ([#44113](https://github.com/microsoft/playwright/issues/44113)) |
| **AI Orchestration** | [**microsoft/semantic-kernel**](https://github.com/microsoft/semantic-kernel) | [**#14825**](https://github.com/microsoft/semantic-kernel/pull/14825) | Preserved `AudioContent` and `BinaryContent` in `ChatMessageContent` during XML prompt serialization ([#14824](https://github.com/microsoft/semantic-kernel/issues/14824)) |
| **Enterprise APIs** | [**atlassian-api/atlassian-python-api**](https://github.com/atlassian-api/atlassian-python-api) | [**#1727**](https://github.com/atlassian-api/atlassian-python-api/pull/1727) | Fixed Confluence Cloud v2 HTTP 400 error when `get_body=False` by omitting invalid `body-format=none` ([#1726](https://github.com/atlassian-api/atlassian-python-api/issues/1726)) |
| **Data Orchestration** | [**kestra-io/plugin-jdbc**](https://github.com/kestra-io/plugin-jdbc) | [**#1044**](https://github.com/kestra-io/plugin-jdbc/pull/1044) | Added automated artifact file capture for DuckDB JDBC tasks |
| **Python Tooling** | [**astral-sh/ruff**](https://github.com/astral-sh/ruff) | [**#29843**](https://github.com/astral-sh/ruff/pull/29843) | Expanded `I001` (`isort`) documentation covering import-sorting edge cases |
| **Web Tooling** | [**vitejs/vite**](https://github.com/vitejs/vite) | [**#23954**](https://github.com/vitejs/vite/pull/23954) | Fixed infinite layout resize loop on ViteConf tag hover |
| **Design Systems** | [**lucide-icons/lucide**](https://github.com/lucide-icons/lucide) | [**#5325**](https://github.com/lucide-icons/lucide/pull/5325) | Designed pixel-snapped diagonal `link` icon adopted as default ([#5131](https://github.com/lucide-icons/lucide/pull/5131)) |

> *Additional upstream bug diagnostics: [google/agents-cli#99](https://github.com/google/agents-cli/issues/99) (root-caused fix shipped in v1.16.0), [angular/angular#71917](https://github.com/angular/angular/issues/71917), [#71956](https://github.com/angular/angular/issues/71956).*

---

## Flagship Systems

### 1. [quarantine (`quarantine-py`)](https://github.com/halcyon-past/quarantine) — Dead-Letter Queue for Python
> *When one bad item crashes your loop of 10,000 — don't crash. Set it aside, keep going, fix it later.*

[![PyPI](https://img.shields.io/pypi/v/quarantine-py.svg?style=flat-square&color=3776ab)](https://pypi.org/project/quarantine-py/)
[![Conda Forge](https://img.shields.io/conda/vn/conda-forge/quarantine-py.svg?style=flat-square&color=43B02A)](https://anaconda.org/conda-forge/quarantine-py)
[![CI](https://github.com/halcyon-past/quarantine/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/halcyon-past/quarantine/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-quarantine--py.aritro.cloud-blue?style=flat-square)](https://quarantine-py.aritro.cloud)

- Zero-dependency resilience decorator for Python batch loops, ETL pipelines, and async workers.
- Atomic disk rename isolation, pluggable S3 / Azure / GCS / Databricks Unity Catalog Volumes backends, ADR specs, and Hypothesis property-based tests (90%+ branch coverage).
- `pip install quarantine-py` · `conda install -c conda-forge quarantine-py`

### 2. [tldextract-rs](https://github.com/halcyon-past/tldextract-rs) — Rust-Backed Domain & Suffix Parser for Python
> *Zero-dependency Rust drop-in replacement for Python's `tldextract` via PyO3 with GIL-free batching.*

[![CI](https://github.com/halcyon-past/tldextract-rs/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/halcyon-past/tldextract-rs/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-tldextract--rs.aritro.cloud-blue?style=flat-square)](https://tldextract-rs.aritro.cloud/)

- Extracts subdomains, domains, and public suffixes with a 1-line swap and native Rust performance.
- Includes criterion/pytest benchmarks, stress tests, and automated Public Suffix List updates.

### 3. [byakugan-scan](https://github.com/halcyon-past/byakugan-scan) — Native macOS Screen OCR & Barcode Scanner
> *Instant, 100% offline, in-memory screen OCR, QR code, and barcode scanner for macOS powered by Apple Vision.*

[![CI](https://github.com/halcyon-past/byakugan-scan/actions/workflows/ci.yml/badge.svg?style=flat-square)](https://github.com/halcyon-past/byakugan-scan/actions/workflows/ci.yml)
[![Docs](https://img.shields.io/badge/docs-byakugan--scan.aritro.cloud-blue?style=flat-square)](https://byakugan-scan.aritro.cloud)

- Native Swift menu-bar app with zero network telemetry, distributed via Homebrew Cask (`brew install --cask halcyon-past/tap/byakugan-scan`).

<!-- Wikidata: https://www.wikidata.org/wiki/Q141715213 -->
<a href="https://www.wikidata.org/wiki/Q141715213" rel="me" style="display:none">&#8203;</a>
