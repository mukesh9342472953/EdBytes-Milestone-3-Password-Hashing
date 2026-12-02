# EdBytes Milestone 3: Guided Password-Hashing Experiment Report

## 1. Introduction

Authentication systems need a safe way to confirm a user's password without storing the actual password text. Storing passwords in plain text exposes every user account if a database or backup is ever leaked. This experiment uses the official EdBytes Python 3 script ([hash-demo.py](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/hash-demo.py)) to demonstrate how **salted password hashing** (`PBKDF2-HMAC-SHA256`) protects dummy credentials and verifies login attempts safely.

All values used in this experiment are synthetic dummy strings (`dummy-practice-value`, `wrong-dummy`, and boundary test values). No real passwords, tokens, keys, or personal data were used.

## 2. Objective

- Run the unmodified official EdBytes Python example (`starter/hash-demo.py`) using its supplied dummy password.
- Observe two different random salts generated during execution and compare their corresponding derived hashes across runs.
- Verify both a matching dummy password and an incorrect dummy password using constant-time comparison.
- Explain password hashing, salting, verification, and the difference between hashing and encryption in beginner-friendly terms.
- Execute and document an ordinary test and boundary/failure tests.

## 3. Tools and Setup

- **Operating System:** Windows
- **Python Runtime:** Python 3.14.6 (`C:\Users\MUKESH\AppData\Local\Python\bin\python.exe`)
- **Official Starter Pack:** `task-cs-02-beginner-20261028.zip` extracted unchanged into [starter/](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter)
- **Script Executed:** [hash-demo.py](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/hash-demo.py)
- **Libraries Used:** Python standard library only (`hashlib`, `secrets`, `hmac`); no third-party packages are required.

Key parameters inside `starter/hash-demo.py`:
- Supplied dummy password: `b"dummy-practice-value"`
- Salt generator: `secrets.token_bytes(16)` (16 random bytes / 128 bits per salt)
- Key-derivation / hashing function: `hashlib.pbkdf2_hmac("sha256", value, salt, 100000)` (PBKDF2 with HMAC-SHA256 and 100,000 iterations, producing a 32-byte / 256-bit digest)
- Verification function: `hmac.compare_digest(...)` (constant-time digest comparison)

## 4. Procedure

1. Inspected the official starter pack files: [START-HERE.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/START-HERE.md), [EXAMPLE-OUTPUT.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/EXAMPLE-OUTPUT.md), [PASS-CHECKLIST.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/PASS-CHECKLIST.md), [guide.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/guide.md), and [hash-demo.py](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/hash-demo.py).
2. Left `starter/hash-demo.py` completely unchanged.
3. Ran `starter/hash-demo.py` directly twice from the terminal (`Run 1` and `Run 2`) to confirm the four target checks (`True, True, True, False`).
4. Because `starter/hash-demo.py` prints only boolean results (`True`/`False`), executed it twice via Python's standard `runpy.run_path("starter/hash-demo.py")` to inspect the actual runtime `salt1`, `salt2`, `a`, and `b` byte values in hexadecimal without modifying the starter script.
5. Performed verification checks using the script's own `derive` function and `hmac.compare_digest` for the correct dummy value (`b"dummy-practice-value"`), the wrong dummy value (`b"wrong-dummy"`), and boundary inputs (`b""` and `b"Dummy-practice-value"`).
6. Saved raw terminal outputs in [experiment-output.txt](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/evidence/experiment-output.txt) and test records in [TESTING.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/TESTING.md).

## 5. Two Salt and Hash Observations

Direct execution of `starter/hash-demo.py` produced the expected output on both runs:

```text
Different salts: True
Different hashes: True
Correct value: True
Wrong value: False
```

Inspecting the generated 16-byte salts and 32-byte PBKDF2-HMAC-SHA256 derived hashes across two runs for the exact same dummy input (`dummy-practice-value`) yielded:

| Observation | Variable | Observed Hex Value | Length |
| --- | --- | --- | --- |
| Run 1 — Salt 1 | `salt1` | `99ae5bf41cdfdada77952f9ee2afdb3a` | 16 bytes |
| Run 1 — Hash A (`salt1`) | `a` | `989f50d0bfc34c04c56d8d8a309d8c1cad0a55a929972a58cead0ce14f6439f3` | 32 bytes |
| Run 1 — Salt 2 | `salt2` | `4c4411a830e8c8c2f5bf711490f63ba7` | 16 bytes |
| Run 1 — Hash B (`salt2`) | `b` | `975684e885b429a18ac027a723e42736ccef0a8a594a7641a1888130c28581b0` | 32 bytes |
| Run 2 — Salt 1 | `salt1` | `a3aae47edee0582ea958e63c9ccfbfa4` | 16 bytes |
| Run 2 — Hash A (`salt1`) | `a` | `564b70c0be2b7cbe3257cae2798740ac899f0403d363fe638404e9bc9e312036` | 32 bytes |
| Run 2 — Salt 2 | `salt2` | `4a24ac46fd7375b69c4a36c3bdaf16f0` | 16 bytes |
| Run 2 — Hash B (`salt2`) | `b` | `97592dd2f4e7d19ebe3d8a875c02024bca4500a78fa91eb9f75992158d5c4e72` | 32 bytes |

**Comparison findings:**
- Within Run 1, `salt1 != salt2` (`True`) and `a != b` (`True`).
- Within Run 2, `salt1 != salt2` (`True`) and `a != b` (`True`).
- Across Run 1 and Run 2, both salts and both stored hashes were completely different (`Run 1 salt1 != Run 2 salt1: True`, `Run 1 hash a != Run 2 hash a: True`), even though the password input (`dummy-practice-value`) never changed.

## 6. Correct and Incorrect Password Verification

Using `salt1` and its stored digest `a` from each run:
- **Correct dummy value (`b"dummy-practice-value"`):** Re-computing `derive(b"dummy-practice-value", salt1)` reproduces the exact same 32-byte digest as `a`, so `hmac.compare_digest(a, derive(password, salt1))` returns `True`.
- **Incorrect dummy value (`b"wrong-dummy"`):** Computing `derive(b"wrong-dummy", salt1)` produces a completely different digest, so `hmac.compare_digest(a, derive(b"wrong-dummy", salt1))` returns `False`.
- **Boundary checks:** Empty input (`b""`) and case-mismatched input (`b"Dummy-practice-value"`) both returned `False` when compared against `a` using `salt1`.

## 7. Explanation of Hashing and Salting

### What is password hashing?
Password hashing is a **one-way** mathematical process that turns a password (of any length) into a fixed-length string of seemingly random bytes (called a hash or digest). In this experiment, `hashlib.pbkdf2_hmac("sha256", value, salt, 100000)` runs HMAC-SHA256 100,000 times to stretch the password into a 32-byte digest. The high iteration count intentionally slows down brute-force guessing by an attacker.

### What is a salt?
A salt is a unique, random value (16 bytes generated via `secrets.token_bytes(16)` in `hash-demo.py`) that is combined with the password before hashing. A salt does not need to be kept secret like an encryption key; it is stored alongside the resulting hash so the system can re-run the same calculation during login.

### Why does the same dummy password produce different hashes when different salts are used?
Because the hash function receives `(password + salt)` as its input rather than the password alone. Cryptographic hash functions have an **avalanche effect**: changing even one bit of the input completely changes the output digest. When `salt1` (`99ae5bf4...`) and `salt2` (`4c4411a8...`) are paired with `dummy-practice-value`, the inputs to `pbkdf2_hmac` are different, so the resulting hashes (`989f50d0...` and `975684e8...`) look completely unrelated. This prevents attackers from using precomputed lookup tables (rainbow tables) or spotting two users who chose the same password.

### Why is password hashing not encryption?
Encryption is **two-way**: you encrypt data with a key so someone with the decryption key can later turn the ciphertext back into the original readable message. Password hashing is **one-way**: there is no decryption key and no mathematical reverse step to recover `dummy-practice-value` from `989f50d0bfc34c04c56d8d8a309d8c1cad0a55a929972a58cead0ce14f6439f3`. A login server never needs to know your original password—only whether what you just typed hashes to the same stored digest.

### How does password verification work?
When a user tries to log in, the system does **not** decrypt anything:
1. It looks up the user's stored `salt` and stored `hash`.
2. It runs the exact same hashing function (`derive(entered_password, stored_salt)`) on the password the user just entered.
3. It compares the newly computed digest with the stored hash using a constant-time comparison (`hmac.compare_digest`), which prevents timing side-channel leaks.
4. If the two digests match (`True`), the password is verified; otherwise (`False`), access is denied.

### Why should passwords not be stored as plain text?
If passwords are stored as plain text, anyone who gains read access to the database, logs, or a backup immediately learns every user's password. Because people frequently reuse passwords across multiple websites, a single plain-text leak can compromise many other accounts. Salted, slow password hashing ensures that even if the stored hashes and salts are leaked, attackers cannot directly read the passwords and must spend significant computing effort to guess each salted hash individually.

## 8. Testing Results

Full test details are recorded in [TESTING.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/TESTING.md). Summary:

- **T1 & T2 (Ordinary tests — Run 1 & Run 2 of `starter/hash-demo.py`):** **PASS** — Printed `True, True, True, False` on both runs, and generated fresh salts and hashes on each execution.
- **T3 (Failure test — `b"wrong-dummy"`):** **PASS** — Verification returned `False`.
- **T4 (Boundary test — empty input `b""`):** **PASS** — Verification returned `False`.
- **T5 (Boundary test — case mismatch `b"Dummy-practice-value"`):** **PASS** — Verification returned `False`.

## 9. What I Learned

1. Even a single 16-byte random salt completely changes the 32-byte PBKDF2-HMAC-SHA256 hash of the exact same password.
2. Password verification works by re-hashing the candidate input with the stored salt and comparing digests in constant time (`hmac.compare_digest`), never by decrypting a stored password.
3. Keeping the official starter script untouched while inspecting its runtime behavior and boundary cases ensures reproducible, verifiable evidence.

## 10. Conclusion

All required checks from [PASS-CHECKLIST.md](file:///c:/Users/MUKESH/OneDrive/Desktop/EdBytes-Milestone-3-Password-Hashing/starter/PASS-CHECKLIST.md) were executed and verified using the official unmodified EdBytes script (`starter/hash-demo.py`) and synthetic dummy values only. The experiment confirmed unique salt generation per run, distinct derived hashes for identical passwords with different salts, and accurate constant-time verification for both valid and invalid inputs.
