# Changelog

## Unreleased

### Fixed
- `scripts/process_documents.py` stops with an error, before writing anything, when two input
  documents would get the same output file name (#12, @yushuosun).
- `scripts/create_embeddings.py` reports how many documents had no text and exits with status 1
  when it skipped any. The embeddings of the other documents are kept (#13, @henrivalle).

## v1.1.0 (2026-11-26)

Nothing the book shows has changed.

### Added
- `make search QUERY=...` (with optional `FILTER=` and `RESULTS=`) searches the local index.
- `make check-data DIR=...` and `make load DIR=...`: check a folder of your own documents (laid
  out like `data/`) and index it in local mode (`scripts/load_documents.py`). Tests in
  `tests/test_own_data.py`.
- Three measured experiments: `make try-hybrid`, `make try-chunks`, `make try-index-size`
  (`experiments/`).
- README: numbered Run it steps, time tiers, Try this, Use your own data, What you end up with,
  Before production, and What it costs with an estimate for the cloud mode from Google's list prices.
- CI: runs the Run it steps with checks on their output, the three experiments, the own-data
  tests, and prints the time to first output in a clean devcontainer.
- `make setup` and `make run`. `make run` runs the five pipeline steps in local mode (the same
  steps as `make local`) and prints the search results. No cloud account. `make smoke`,
  `make local`, `make data` and `make clean` are unchanged.
- `.devcontainer/` so the repo opens in GitHub Codespaces with dependencies installed.
- CI: a weekly scheduled run, a `make run` step, and a job that builds the devcontainer and runs
  `make run` inside it.
- `DATA_SOURCES.md`: the datasets and models this playbook uses, with their licenses and citations.
- `make run` writes `.playbook-done` when it passes (ignored by git). `make card` in the
  organization's `.github` repository reads these files and draws a completion card.

### Fixed
- `src/vector_search.py` hard-coded `"YOUR_PROJECT_ID"` in its example. It now reads
  `GOOGLE_CLOUD_PROJECT` and falls back to the same placeholder.

### Changed
- README: "What you'll build" is now "How it works"; "Quick start" is now "Run it the way the
  book does", with its content unchanged. The first-edition note points to it.
- `make clean` has a comment saying what it deletes (unchanged).
- README opening: a title that says what you'll do, three sentences on why, the example and what you'll do, then the data engineering problem and what you'll work with.
- Book page numbers now match the printed book (they were Early Release page numbers).
- README: a header image (light and dark), badges for CI, Python, license and Codespaces, a diagram at
  the top of "How it works", and a footer that links the book, all playbooks, and the previous and
  next playbook.
- Dependencies: security patch releases (opentelemetry-api 1.45.1 to 1.45.2, pyasn1 0.6.4 to 0.6.5,
  pypdf 6.21.2 to 6.21.4).

## 2026.10.1 (2026-10-27)

### Changed
- README, after checking against the book (Early Release, pages 91–98): page numbers; the `gsutil
  mkdir` lines and the under-$10 estimate were in the first-edition README, not the book; the
  differences table's left column is the first edition.

## 2026.10 (2026-10-22): 2026 maintenance update

The printed version is tagged `first-edition`.

### Added
- **Sample documents.** The 22 documents the README uploads were never committed, so the first pipeline step failed as printed. `data/` now holds 22 synthetic documents for the same five customers and file names: driver's license photos, Forms W-2 and 1040 (tax year 2024), utility bills and bank statements. They come from `scripts/generate_sample_data.py`, and their figures agree across documents. Every name and number is invented; see `data/README.md`.
- **Local mode.** `--local` on every script runs the pipeline on a laptop CPU with no cloud account: pypdf, the text on each license card, `all-MiniLM-L6-v2` and a NumPy index.
- `scripts/teardown_vector_search.py` and a Clean up section: the deployed Vector Search index is billed per hour, and the README never said to remove it.
- `pyproject.toml`, `uv.lock` and a pinned `requirements.txt` (Python 3.12+); `.env.example`; `.gitignore`.
- `tests/test_smoke.py` (`make smoke`) and GitHub Actions on Python 3.12 and 3.13, including the printed `pip install` path.

### Fixed
- `--filter` crashed: `find_neighbors` takes a list of `Namespace`, not a dict.
- `src/vector_search.py` read `neighbor.metadata`, which doesn't exist, and passed upserts in the wrong format.
- `src/document_processor.py` called `aiplatform.TextEmbeddingModel` (doesn't exist), sent a Document AI request field that doesn't exist, and used `us-central1` as the Document AI location.
- `setup_vector_search.py` exited 0 when setup failed. `process_documents.py` embedded failed documents as their error message; it now reports them and exits 1.
- Document categories came from file names, and `'id' in name` matched any name containing "id". They now come from the sample-data folder.
- README: the real clone URL and folder, Python 3.12+, and the `gsutil mkdir` lines, which fail (`gsutil mkdir` means `gsutil mb`).

### Changed
- **Embeddings** go through the `google-genai` SDK with the same model, `text-embedding-005`. The `vertexai.language_models` API was scheduled for removal on June 24, 2026. Google lists `text-embedding-005` for retirement on April 1, 2027. The model is now a setting (`EMBEDDING_MODEL`, `EMBEDDING_DIMENSIONS` in `.env`) so readers can switch before then without editing code; cloud vectors are normalized for the index's dot-product ranking.
- README: notes that Google renamed Vertex AI "Gemini Enterprise Agent Platform" (April 2026) with no API or code changes; `gcloud storage` equivalents next to the printed `gsutil` commands, which Google has deprecated; a note that Vector Search's index-and-endpoint version stays, next to its successor, Agent Retrieval.
- **Utility bills** go to the Form Parser: Google discontinued the Utility Parser on June 30, 2026. Four processors instead of five.
- The embeddings file holds only the fields Vector Search reads (`id`, `embedding`, `restricts`). The labels the search scripts print are in `vector-search/document-metadata.json`. First-edition files still work.
- Processor IDs, project, bucket, location and endpoint come from environment variables instead of edits to the source. The printed flags still work.
- The README follows the standard playbook layout; its expected output comes from a local run of this version.

### Removed
- `vertexai` (a duplicate of `google-cloud-aiplatform`), `google-cloud-vision`, `pandas` and `python-dotenv` from the requirements: unused.
