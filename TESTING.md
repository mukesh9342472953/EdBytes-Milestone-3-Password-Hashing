# Testing Record — EdBytes Milestone 3: Password Hashing Experiment

All tests below were executed against the unmodified official starter script [hash-demo.py](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/hash-demo.py) using **Python 3.14.6** and synthetic dummy values only. Raw terminal outputs are stored in [experiment-output.txt](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/evidence/experiment-output.txt).

## 1. Required Checks (`PASS-CHECKLIST.md`)

| Check | Description | Status | Verification Evidence |
| --- | --- | --- | --- |
| 1 | Run the script with the supplied dummy value (`b"dummy-practice-value"`) | PASS | Direct execution of `starter/hash-demo.py` printed `Different salts: True`, `Different hashes: True`, `Correct value: True`, `Wrong value: False` across Run 1 and Run 2. |
| 2 | Observe two different salts and stored hashes | PASS | Observed distinct 16-byte random salts (`salt1`, `salt2`) and distinct 32-byte PBKDF2-HMAC-SHA256 derived hashes (`a`, `b`) both within a single run and across two separate runs. |
| 3 | Verify the correct and an incorrect dummy value | PASS | `hmac.compare_digest(a, derive(b"dummy-practice-value", salt1))` returned `True`; `hmac.compare_digest(a, derive(b"wrong-dummy", salt1))` returned `False`. |
| 4 | Explain why a password hash is not encryption and why the salt differs | PASS | Documented in beginner-friendly language in [password-hashing-report.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/report/password-hashing-report.md). |

## 2. Ordinary and Boundary/Failure Tests

| Test Case | Category | Test Input (Dummy Only) | Expected Result | Actual Output | Status | Explanation |
| --- | --- | --- | --- | --- | --- | --- |
| T1: Direct script execution (Run 1) | Ordinary test | Supplied `password = b"dummy-practice-value"` and `b"wrong-dummy"` inside `starter/hash-demo.py` | Prints `True, True, True, False` per `EXAMPLE-OUTPUT.md` | `Different salts: True`, `Different hashes: True`, `Correct value: True`, `Wrong value: False` | PASS | Confirms the official standard-library script executes cleanly, generates two distinct random salts, produces two distinct derived hashes, accepts the matching dummy value, and rejects the mismatched dummy value. |
| T2: Repeated script execution (Run 2) | Ordinary test | Same supplied `password = b"dummy-practice-value"` executed a second time | Generates new random salts (`salt1`, `salt2`) and new hashes (`a`, `b`) that differ from Run 1 | Direct output: `True, True, True, False`. Detailed inspection confirmed `Run 1 salt1 != Run 2 salt1: True` (`99ae5bf41cdfdada77952f9ee2afdb3a` vs `a3aae47edee0582ea958e63c9ccfbfa4`) and `Run 1 hash a != Run 2 hash a: True`. | PASS | Demonstrates that `secrets.token_bytes(16)` produces fresh cryptographic randomness on every run, preventing identical passwords from producing identical stored hashes across runs or accounts. |
| T3: Incorrect dummy password | Failure test | `b"wrong-dummy"` verified against `a` (derived from `b"dummy-practice-value"` and `salt1`) | `hmac.compare_digest` returns `False` | `Wrong value: False` (Run 1 & Run 2) | PASS | Re-deriving with `b"wrong-dummy"` and `salt1` yields a different 32-byte digest, so constant-time comparison rejects it. |
| T4: Empty dummy password | Boundary test | `b""` (0 bytes) verified against `a` using `derive(b"", salt1)` | `hmac.compare_digest` returns `False` | `Boundary empty (b'' with salt1): False` (Run 1 & Run 2) | PASS | Passing an empty byte string still computes a 32-byte PBKDF2-HMAC-SHA256 digest, which does not match the digest stored for `b"dummy-practice-value"`. |
| T5: Case-mismatch dummy password | Boundary test | `b"Dummy-practice-value"` (capitalized `D`) verified against `a` using `derive(b"Dummy-practice-value", salt1)` | `hmac.compare_digest` returns `False` | `Boundary case-mismatch (b'Dummy-practice-value' with salt1): False` (Run 1 & Run 2) | PASS | Changing even a single bit (uppercase vs lowercase) completely changes the PBKDF2-HMAC-SHA256 output (avalanche effect), so verification fails as expected. |
