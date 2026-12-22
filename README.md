# Cyrnn — the bill rectifier

Cyrnn checks a running bill against the tender or agreement, the previous bill and the measurement book. It highlights every mistake and produces the corrected bill in the previous bill's format.

**Open the app:** the GitHub Pages link of this repository (Settings → Pages).

## What it does
- Reads PDF, scanned PDF, photos, Excel, CSV, Word and text files.
- Checks:
  - rates against the agreement and the last bill
  - units, with automatic conversion
  - item matching and duplicates
  - carry-forward from the last bill
  - measurement-book quantities and deviation limits
  - line arithmetic and digit slips
  - totals, GST, TDS, GST TDS, labour cess, security deposit and retention
  - forensic patterns
- AI features:
  - AI reading of scans
  - an AI double-check of the extracted data
  - an AI expert-panel scan: five specialists, then a chief auditor who keeps only findings with evidence
- Exports the corrected bill to Excel, PDF or CSV, each carrying a SHA-256 seal.

## Security
- Everything runs in your browser. There is no server and no database.
- Project files can be encrypted with AES-256-GCM (PBKDF2-SHA256, 310,000 iterations).
- A tamper-evident audit trail (SHA-256 hash chain) records every file, edit, AI action and export.
- Before any text goes to AI, PAN, GSTIN, Aadhaar, bank account, IFSC, phone and email are masked.
- Exports are protected against spreadsheet formula injection.
- The libraries are pinned to exact versions and checked with Subresource Integrity.
- A "Don't keep data on this device" mode and a one-click wipe are available.

## AI on this website
On the public site, the AI features use your own Anthropic API key. You enter it under **Rules & sector → AI connection**. The key goes straight from your browser to Anthropic. By default it is kept only until the tab closes. Use a key with a spending limit. Without a key, every non-AI check still works.

Cyrnn checks arithmetic and the contract terms you give it. Confirm statutory rates and approvals with your contract and engineer-in-charge before payment.
