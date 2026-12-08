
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
| `m1-robots-txt-recon.png` | M1 / recon | robots.txt disallow entries, including `/old/` |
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
| `m2-qpdf-decrypt-commands.png` | M2 / Finding 4 | QPDF decrypting all 3 files (passwords redacted) |
| `m3-exiftool-report1.png` | M3 / Finding 5 | ExifTool metadata, report 1 (patient name redacted) |
| `m3-exiftool-report2.png` | M3 / Finding 5 | ExifTool metadata, report 2 (patient name redacted) |
| `m3-exiftool-report3.png` | M3 / Finding 5 | ExifTool metadata, report 3 (internal username + patient name redacted), showing the backup-location comment |
| `m3-directory-listing.png` | M3 / Finding 6 | `Index of /old/` directory listing exposing the backup filename |
| `m3-sql-backup-structure.png` | M3 / Finding 7 | SQL backup header and table schema (structure only, no data rows) |

All 23 images listed above are included in this repository.
