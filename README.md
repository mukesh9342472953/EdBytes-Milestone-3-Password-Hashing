# EdBytes Milestone 3: Guided Password-Hashing Experiment

This repository contains the completed deliverables for **EdBytes Cybersecurity Internship — Milestone 3 (Password Hashing Experiment)**. It runs the unmodified official EdBytes Python 3 script ([hash-demo.py](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/hash-demo.py)) to demonstrate random salt generation, PBKDF2-HMAC-SHA256 key derivation, and constant-time password verification using synthetic dummy values only.

## Python Setup

- **Required version:** Python 3 (tested on **Python 3.14.6**)
- **External dependencies:** None. `starter/hash-demo.py` uses only the Python 3 standard library (`hashlib`, `secrets`, `hmac`), so no `requirements.txt` or `pip install` step is required.

Verify Python is available:

```powershell
python --version
```

*(If `python` resolves to an inactive Windows Store alias, invoke your installed Python 3 binary directly, e.g., `C:\Users\MUKESH\AppData\Local\Python\bin\python.exe --version`.)*

## Execution Instructions

Run the untouched official starter script from the project root:

```powershell
python starter/hash-demo.py
```

Expected output (`True, True, True, False` per [EXAMPLE-OUTPUT.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/EXAMPLE-OUTPUT.md)):

```text
Different salts: True
Different hashes: True
Correct value: True
Wrong value: False
```

Run it a second time to confirm fresh random salts are generated on every execution.

## Folder Structure

```text
EdBytes-Milestone-3-Password-Hashing/
├── README.md                          # Project overview, setup, and review guide
├── TESTING.md                         # Required checks, ordinary test, and boundary/failure test results
├── evidence/
│   └── experiment-output.txt          # Actual verbatim terminal outputs (synthetic values only)
├── report/
│   └── password-hashing-report.md     # Full beginner-friendly Milestone 3 report
└── starter/                           # Untouched official EdBytes starter pack (task-cs-02-beginner-20261028)
    ├── EXAMPLE-OUTPUT.md
    ├── LICENSE.txt
    ├── LOCAL-SCAN-OPTION.md
    ├── PASS-CHECKLIST.md
    ├── START-HERE.md
    ├── capture-notes.md
    ├── fictional-messages.md
    ├── guide.md
    ├── hash-demo.py
    ├── synthetic-scan.txt
    └── synthetic.pcap
```

## How to Review the Report

1. Read the full experiment report in [password-hashing-report.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/report/password-hashing-report.md).
2. Inspect the captured terminal evidence in [experiment-output.txt](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/evidence/experiment-output.txt).
3. Check test coverage and pass/fail status in [TESTING.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/TESTING.md).
4. Cross-check against the official criteria in [PASS-CHECKLIST.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/PASS-CHECKLIST.md).
