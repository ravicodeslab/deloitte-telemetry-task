# Deloitte Telemetry Data Conversion Task

This project converts two different telemetry JSON formats into a single unified format.

## Files
- `data-1.json` – Telemetry data in format 1
- `data-2.json` – Telemetry data in format 2
- `data-result.json` – Expected unified output format
- `main.py` – Python implementation that performs the conversion

## What the program does
1. Reads telemetry data from two different formats.
2. Converts both formats into a unified structure.
3. Converts ISO timestamp to milliseconds since epoch.
4. Verifies correctness using unit tests.

## How to run
```bash
python main.py
