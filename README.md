# LogLens

LogLens is a command-line tool that counts records by severity level in a CSV log file. It is built for developers, IT staff, and anyone who needs a quick count of `INFO`, `WARN`, or `ERROR` entries without opening the file in a spreadsheet.

LogLens runs entirely on your own computer. It **reads** your CSV file but never repairs, rewrites, or modifies it, and it never transmits, uploads, or stores your data anywhere else. It does not diagnose the cause of system failures — it only counts records.

## Requirements

- Python **3.10 or newer**
- No other installation needed — LogLens uses only the Python standard library (no `pip install`, no third-party packages)

> On some systems the Python launcher is `python3` or `py` instead of `python`. If a command below doesn't run, try that instead.

## Getting started

1. Download or clone this repository.
2. Open a terminal and navigate to the repository root — the folder that contains `loglens.py`. All commands below must be run from there.
3. Make sure your log file is a CSV with these exact column headers: `timestamp`, `level`, `message`.

For full setup details and troubleshooting, see [`docs/INSTALL.md`](docs/INSTALL.md).

## Usage

\`\`\`bash
python loglens.py --file <path-to-csv> --level <LEVEL>
\`\`\`

- `--file` (required) — path to your CSV log file
- `--level` (optional) — one of `INFO`, `WARN`, or `ERROR` (uppercase). Omit it to count every record regardless of level.

### Example

Using the sample log included in this repository:

\`\`\`bash
python loglens.py --file data/sample_logs.csv --level ERROR
\`\`\`

\`\`\`text
Records matching ERROR: 2
\`\`\`

Omitting `--level` counts all records:

\`\`\`bash
python loglens.py --file data/sample_logs.csv
\`\`\`

\`\`\`text
Records matching ALL: 6
\`\`\`

To see all available options:

\`\`\`bash
python loglens.py --help
\`\`\`

## Input format

LogLens expects a CSV file with exactly these column headers: `timestamp`, `level`, and `message`. The `level` column must use one of the uppercase values `INFO`, `WARN`, or `ERROR`. A working example is included at [`data/sample_logs.csv`](data/sample_logs.csv).

## Getting help

If something isn't working, see the troubleshooting section in [`docs/INSTALL.md`](docs/INSTALL.md) first. If that doesn't resolve it, open an issue and describe:

- the exact command you ran
- the full error message
- your Python version (`python --version`)

**Do not paste your original log file into a public issue.** Log files can contain sensitive information. Instead, describe the problem or include a short, sanitized example that reproduces it.
