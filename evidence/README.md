# Evidence handling

This assessment involved confidential training evidence. This repository is a public portfolio and should contain **only sanitized, non-sensitive material**.

## Folder layout

- `redacted/` — sanitized, redacted screenshots approved for public inclusion, one per finding/step. See the naming convention and mapping table below.
- `private/` — reserved path excluded by the repository `.gitignore`. **Do not add confidential files to this repository**, even under an ignored path.

## Never publish

Do not commit patient or employee information, original or decrypted PDFs, PDF contents, recovered passwords, password hashes, credentials, unredacted screenshots, or other sensitive assessment artifacts.

## Screenshot checklist before publishing

Before any screenshot goes into `redacted/`, confirm it does NOT show:

- A real-looking patient, staff, or shareholder name
- A national ID, salary figure, email, or phone number
- A recovered password or decryption key in plaintext
- A full PDF password hash
- Any internal username visible in metadata output
- The target's full URL alongside the exposed backup filename in the same frame

Tool-output screenshots (robots.txt output, directory listings, hash-calculator UI, cracking-tool progress) are generally safe once the above are cropped or blacked out.

## Naming convention

Files are named `m<milestone>-<short-description>.png`, so each filename documents which finding it supports.

## Current evidence index

| Filename | Milestone / Finding | What it shows |
|---|---|---|
| `m1-step1-username-not-found.png` | M1 / Finding 1 | Login form response for an unknown username |
| `m1-step2-incorrect-password.png` | M1 / Finding 1 | Login form response for a valid username, wrong password |
| `m1-step3-sql-injection-bypass.png` | M1 / Finding 2 | SQL injection payload entered in the login form |
| `m1-step4-portal-access.png` | M1 / Finding 3 | Authenticated portal listing the 3 PDFs (patient names redacted) |
| `m2-file1-hash.png` | M2 / Finding 4 | Hash extraction for file 1 (hash redacted) |
| `m2-file1-crack-progress.png` | M2 / Finding 4 | Cracking in progress, file 1 (password + hash redacted) |
| `m2-file1-cracked-result.png` | M2 / Finding 4 | Crack success, file 1 (password + hash redacted) |
| `m2-file1-decrypt-dialog.png` | M2 / Finding 4 | PDF password entry dialog, file 1 |
| `m2-file2-hash.png` | M2 / Finding 4 | Hash extraction for file 2 (hash redacted) |
| `m2-file2-crack-progress.png` | M2 / Finding 4 | Cracking in progress, file 2 (password + hash redacted) |
| `m2-file2-cracked-result.png` | M2 / Finding 4 | Crack success, file 2 (password + hash redacted) |
| `m2-file2-decrypt-dialog.png` | M2 / Finding 4 | PDF password entry dialog, file 2 |
| `m2-file3-crack-progress.png` | M2 / Finding 4 | Cracking in progress, file 3, built-in dictionary (hash redacted) |
| `m2-file3-denied.png` | M2 / Finding 4 | Built-in dictionary exhausted, no match (hash redacted) |
| `m2-file3-johntheripper.png` | M2 / Finding 4 | John the Ripper + RockYou successfully cracks file 3 (password redacted) |
| `m2-file3-decrypt-dialog.png` | M2 / Finding 4 | PDF password entry dialog, file 3 |

Milestone 3 evidence (ExifTool metadata, directory listing, SQL backup structure) is pending and will be added to this index once provided.
