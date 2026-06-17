# Rajya Sabha Debates — Markdown Archive (1952–2025)

A plain-text archive of the official **Rajya Sabha** (Council of States — the upper house of the Parliament of India) debates, covering 1952 (the first session of the Council of States) through 2025. The debates are published by Parliament only as scanned PDFs, which are hard to search and analyse at scale. This repository repackages them as searchable **Markdown**, with **one file per calendar year**, compiled from **5,603 source PDFs** (one per sitting day's Official Report).

The data lives in [`data/`](data/) as one ZIP per year — `data/1952.zip` … `data/2025.zip`. Each ZIP contains a single `RS <year>.md`.

| | |
|---|---|
| **Years covered** | 1952–2025 (74 years) |
| **Source PDFs compiled** | 5,603 (one per sitting day) |
| **Uncompressed text** | ~2.6 GB |
| **Compressed (in repo)** | ~824 MB |
| **Format** | UTF-8 Markdown, one file per year, zipped |

> This is the upper-house companion to the Lok Sabha (House of the People) debates archive. The Rajya Sabha is a permanent body that is not subject to dissolution; its sittings are recorded here year by year on the same basis.

---

## Repository layout

```
.
├── README.md            # this file
├── LICENSE              # licensing for the code in this repo
├── manifest.csv         # per-year stats: source PDF count, raw size, zip size, ratio
├── .gitignore
├── data/                # the archive — one ZIP per year
│   ├── 1952.zip         #   └─ contains "RS 1952.md"
│   ├── 1953.zip
│   ├── ...
│   └── 2025.zip
└── scripts/             # reference implementation of the build pipeline
    ├── 1_download_pdfs.py
    ├── 2_arrange_by_year.py
    └── 3_compile_to_markdown.py
```

The year files are stored as ZIPs because several exceed GitHub's 100 MB per-file limit when uncompressed (e.g. 2023 is ~131 MB of text). Zipping keeps every file well under the limit (largest is ~33 MB) and the OCR text compresses ~3.5×.

## Coverage by decade

| Decade | Years | Source PDFs | Compressed size |
|---|---:|---:|---:|
| 1950s | 8  | 693 | 53 MB  |
| 1960s | 10 | 882 | 78 MB  |
| 1970s | 10 | 843 | 82 MB  |
| 1980s | 10 | 817 | 103 MB |
| 1990s | 10 | 698 | 102 MB |
| 2000s | 10 | 697 | 125 MB |
| 2010s | 10 | 686 | 146 MB |
| 2020s | 6  | 287 | 134 MB |

Full per-year figures are in [`manifest.csv`](manifest.csv). Coverage reflects what was available in the source archive at the time of download; sitting days, and therefore PDF counts, vary year to year.

---

## How this archive was built

The archive was produced by a scripted pipeline in three stages: **download → arrange by year → convert to Markdown.** Reference implementations of each stage are in [`scripts/`](scripts/).

### 1. Downloading the source PDFs

The debate PDFs were **downloaded in bulk by a script** from the official Parliament of India debate archive (Digital Sansad / the Rajya Sabha Official Debates collection). The script walks the archive's listing of Council of States sittings and downloads each day's Official Report PDF, preserving the original filenames.

Source filenames encode the sitting date, e.g. `F13.05.1952.pdf`:

```
F 13.05.1952 .pdf
│  └ sitting date (DD.MM.YYYY)
└ Official Report file prefix
```

Because the sitting date is embedded in every filename, downloads can be verified and re-run idempotently (skip files already fetched).

### 2. Arranging year-wise

Each PDF was assigned to a calendar year using the **date in its filename**, then grouped into per-year sets. This is the organising key for the whole archive: every sitting in a given year is collected together, ordered chronologically by sitting date.

### 3. Converting to Markdown

The source PDFs are **scanned images**, so each was passed through **OCR** (optical character recognition, e.g. Tesseract via OCRmyPDF / `pdftotext` for text-layer PDFs) to extract its text. For each year, the extracted text of every sitting was concatenated into a single `RS <year>.md` file with:

- a top header — `# Rajya Sabha Debates — <year>` — and a note recording how many source PDFs were compiled;
- one section per sitting, introduced by a heading carrying the **sitting date** (`## DD Month YYYY`), followed by a `` `Source: <filename>.pdf` `` line so any passage can be traced back to its original document.

```markdown
# Rajya Sabha Debates — 1952

*Auto-generated from 35 source PDF(s). Each section is one day's Official Report.*

---

## 13 May 1952

`Source: F13.05.1952.pdf`

<OCR text of that day's Official Report…>

## 16 May 1952

`Source: F16.05.1952.pdf`

<…>
```

This layout keeps each year as one self-contained, greppable document while preserving a clear trail back to the exact PDF every line came from.

---

## Using the data

Unzip a single year:

```bash
unzip data/1952.zip          # → "RS 1952.md"
```

Unzip everything:

```bash
cd data && for z in *.zip; do unzip -o "$z"; done
```

Search across years without unzipping to disk (example with `ripgrep`):

```bash
for z in data/*.zip; do
  unzip -p "$z" | rg -i "council of states" | sed "s|^|$(basename "$z" .zip): |"
done
```

Each `RS <year>.md` is plain UTF-8 Markdown, so it works with any text editor, `grep`/`ripgrep`, pandas, or an LLM ingestion pipeline.

## Reproducing the pipeline

The scripts in [`scripts/`](scripts/) are a **reference implementation** of the download → arrange → compile pipeline described above. They document the method and let others rebuild or extend the archive; adapt the source URLs and OCR settings to your environment before running.

```bash
pip install requests ocrmypdf pytesseract pypdf   # plus the Tesseract binary
python scripts/1_download_pdfs.py   --out pdfs/
python scripts/2_arrange_by_year.py --in pdfs/ --out by_year/
python scripts/3_compile_to_markdown.py --in by_year/ --out markdown/
```

## Data quality & limitations

- **OCR errors.** The text is machine-recognised from decades-old scans. Older volumes in particular contain recognition errors, broken words, stray characters, and imperfect spacing. Treat the text as a search-and-research aid, not a verbatim certified transcript.
- **Layout loss.** Original column layouts, tables, and marginal column-numbers are flattened into linear text.
- **Source completeness.** The archive contains what was published and available for download; if Parliament's archive was missing a sitting, it is missing here too.
- **Authoritative copy.** For citation or legal use, always refer back to the original PDF named in the relevant section heading.

## Source & attribution

The underlying debates are official records of the **Rajya Sabha (Council of States), Parliament of India**, retrieved from Parliament's public digital archives. All proceedings are public records of the Government of India. This repository only reformats them; it does not alter their content beyond OCR text extraction.

## License

The debate **content** consists of Government of India parliamentary records and is reproduced here for research and public access; rights in the original material rest with their respective owners. The **code** in this repository (the pipeline in `scripts/`) is released under the MIT License — see [`LICENSE`](LICENSE).
