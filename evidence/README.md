# Evidence handling

This assessment involved confidential training evidence. This repository is a public portfolio and should contain **only sanitized, non-sensitive material**.

## Safe layout

- `public/` — optional, sanitized evidence that has been reviewed and cleared for public release.
- `private/` — reserved path excluded by the repository `.gitignore`. **Do not add confidential files to this repository**, even under an ignored path.

## Never publish

Do not commit patient or employee information, original or decrypted PDFs, PDF contents, recovered passwords, password hashes, credentials, confidential screenshots, or other sensitive assessment artifacts.

## Screenshot checklist before publishing

If adding a screenshot to `public/`, confirm it does NOT show:

- A real-looking name, email, phone number, national ID, or salary figure
- A recovered password or decryption key in plaintext
- A full PDF password hash
- Any internal username visible in metadata output

Tool-output screenshots (e.g. robots.txt output, directory listings, hash-calculator UI, cracking-tool progress) are generally safe as long as they do not also show the items above in the same frame.
