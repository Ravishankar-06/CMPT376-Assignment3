# LogLens Installation and Setup Guide

This guide explains how to download, set up, and run LogLens v1.0. It is intended for undergraduate computing students and new technical interns who are familiar with CSV files and basic terminal commands but have not used LogLens before.

For an overview of the tool and its functionality, see the [LogLens README](../README.md).

## 1. Prerequisites

Before getting started, ensure that you have:
- Python **3.10 or newer**.
- Access to a terminal
- A csv log file or the sample log file included in the repository.

To check your Python version, open a terminal and run:

```bash
python --version
```

If your Python version is below 3.10, update Python before continuing.

> **Note:** On some computers, the Python launcher is `python3` or `py` instead of `python`. If necessary, use the appropriate launcher in the commands throughout this guide.

LogLens uses only the Python standard library. No third-party packages or `pip install` commands are required.

## 2. Download and Set Up LogLens

1. Open the [LogLens repository](../) on GitHub.
2. Select **Code**, then **Download ZIP**.
3. Extract the downloaded ZIP file to a location you can easily access.
4. Open a terminal and navigate to the extracted repository folder using the `cd` command.
5. Confirm that you are in the repository root, which is the folder containing `loglens.py`.

The following files and folders are relevant to this guide:

| File or folder | Purpose |
|---|---|
| `loglens.py` | Python script used to run LogLens. |
| `data/sample_logs.csv` | Sample CSV file used to test the program. |
| `README.md` | Overview, usage instructions, and input requirements. |
| `docs/INSTALL.md` | Installation, setup, and troubleshooting guide. |

Run all commands in the following sections from the repository root.

## 3. Verify That LogLens Works

Use the included sample file to confirm that LogLens runs correctly before using your own log files.

### Count ERROR records

Run the following command:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

### Count all records

To count every record regardless of its log level, omit the optional `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If both commands produce the expected results, LogLens is ready to use.

If you encounter an error, refer to the [Troubleshooting](#5-troubleshooting) section.

## 4. Run LogLens with Your Own CSV File

### Prepare your CSV file

Your CSV file must contain the following column headers:

| Header | Description |
|---|---|
| `timestamp` | Time associated with the log record. |
| `level` | Log level of the record. |
| `message` | Message associated with the log record. |

The header names must match exactly. The supported log levels are `INFO`, `WARN`, and `ERROR`, written in uppercase.

See the [sample CSV file](../data/sample_logs.csv) for an example of the required format.

### Run the program

To count records in your own CSV file, use:

```bash
python loglens.py --file "PATH_TO_YOUR_CSV" --level ERROR
```

Replace `PATH_TO_YOUR_CSV` with the actual path to your CSV file.

The `--file` argument is required. The `--level` argument is optional and accepts `INFO`, `WARN`, or `ERROR`.

To count all records, omit `--level`:

```bash
python loglens.py --file "PATH_TO_YOUR_CSV"
```

To view the available command-line options, run:

```bash
python loglens.py --help
```

LogLens processes files locally and does not modify or upload the input data. It counts log records rather than diagnosing system failures or repairing log files.

## 5. Troubleshooting

If LogLens does not run as expected, use the following table to identify possible causes and solutions.

| Problem | Suggested solution |
|---|---|
| Python command is not recognized. | Try `python3` or `py`. Verify that Python 3.10 or newer is available. |
| Python version is below 3.10. | Update Python to version 3.10 or newer. |
| Python cannot find `loglens.py`. | Confirm that your terminal is in the repository root containing `loglens.py`. |
| CSV file cannot be found. | Check that the path and filename supplied with `--file` are correct. |
| CSV format error. | Confirm that the file contains the exact headers `timestamp`, `level`, and `message`. |
| Invalid log level. | Use one of the supported uppercase values: `INFO`, `WARN`, or `ERROR`. |
| Incorrect or missing command-line arguments. | Run `python loglens.py --help` to review the available options. |

If the problem continues, try running LogLens with the included sample CSV file to help determine whether the issue is related to your own input file.

## 6. Reporting Issues Safely

If the troubleshooting steps do not resolve your problem, open a GitHub issue and provide:

- A brief description of the problem.
- The command you ran, with sensitive information removed.
- The error message, with sensitive information removed.
- Your Python version.
- A small, sanitized example that reproduces the problem, if necessary.

**Do not publicly share original log files.** They may contain personal information, credentials, or confidential organizational data.

Providing clear and relevant information helps maintainers investigate the problem while protecting sensitive data.

## Further Information

For more information about LogLens and its command-line usage, return to the [LogLens README](../README.md).
