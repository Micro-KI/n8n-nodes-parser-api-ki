<p align="center">
  <a href="https://parser-api.micro-ki.de" target="_blank" rel="noopener noreferrer">
    <img src="nodes/ParserApiKi/parser-api.svg" width="90" height="90" alt="Parser API KI+ Logo">
  </a>
</p>

<h1 align="center">Parser API KI+ for n8n</h1>

<p align="center">
  <b>Extract structured, validated JSON data from business documents with fixed schemas in n8n workflows.</b>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/n8n-nodes-parser-api-ki"><img src="https://img.shields.io/npm/v/n8n-nodes-parser-api-ki.svg?style=flat-square" alt="npm version"></a>
  <a href="https://www.npmjs.com/package/n8n-nodes-parser-api-ki"><img src="https://img.shields.io/npm/dm/n8n-nodes-parser-api-ki.svg?style=flat-square" alt="npm downloads"></a>
  <a href="https://docs.n8n.io/integrations/community-nodes/"><img src="https://img.shields.io/badge/n8n-Community%20Node-EA4B71?style=flat-square&logo=n8n" alt="n8n Community Node"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT"></a>
  <a href="https://parser-api.micro-ki.de/doku"><img src="https://img.shields.io/badge/Docs-English%20%26%20German-007a8a.svg?style=flat-square" alt="Documentation"></a>
  <img src="https://img.shields.io/badge/AI%20Inference-EU%20Hosted%20(GDPR)-0b7a2f.svg?style=flat-square" alt="EU Hosted">
  <img src="https://img.shields.io/badge/Schemas-invoice%20%7C%20creditnote%20%7C%20deliverynote%20%7C%20purchaseorder%20%7C%20bankstatement%20%7C%20cv-3d4a56.svg?style=flat-square" alt="Schemas">
</p>

<p align="center">
  <sub>🇩🇪 <b>Deutschsprachige Dokumentation &amp; Vorlagen:</b> <a href="https://parser-api.micro-ki.de/n8n">n8n-Integration (/n8n)</a> · <a href="https://parser-api.micro-ki.de/doku/n8n.de.md">Handbuch DE (.md)</a> · <a href="https://parser-api.micro-ki.de/doku/n8n.de.pdf">Handbuch DE (.pdf)</a> · <a href="https://parser-api.micro-ki.de/doku">API-Doku (DE/EN)</a></sub>
</p>

---

Official [n8n](https://n8n.io/) community node for [Parser API KI+](https://parser-api.micro-ki.de). It sends business documents to `https://parser-api.micro-ki.de` and returns fixed, predictable JSON schemas (`invoice.v1`, `creditnote.v1`, `deliverynote.v1`, `purchaseorder.v1`, `bankstatement.v1`, `cv.v1`).

- **Deterministic Fast Path:** Structured e-documents (ZUGFeRD 1.0 & 2.x, Factur-X, XRechnung CII/UBL, Peppol BIS, EDIFACT INVOIC/DESADV, camt.052/053/054, SWIFT MT940/MT942) are parsed deterministically without AI at lightning speed.
- **EU-Hosted AI OCR:** Office documents (`DOCX`, `ODT`, `TXT`), scanned PDFs, and photos (`PDF`, `JPG`, `PNG`, `WEBP`, `TIFF`, `HEIC`) are processed via OCR and LLMs hosted entirely within the European Union (GDPR-compliant, no training on user data).
- **Comprehensive Automation:** Parse documents, calculate price quotes before processing, monitor credit balances, or search recent API call history.

The node package and workflow templates in this repository are free and [MIT-licensed](LICENSE). Parser API KI+ is a paid service; real document processing consumes prepaid credits from your account (no subscription required).

---

## Table of Contents

- [Typical Automation Workflows](#typical-automation-workflows)
- [Two Ways to Run in n8n](#two-ways-to-run-in-n8n)
- [Installation](#installation)
- [Credentials & API Keys](#credentials--api-keys)
- [Operations & Document Types](#operations--document-types)
- [Quick Start](#quick-start)
- [Working with Line Items & Arrays](#working-with-line-items--arrays)
- [Public Sample Files for Free Testing](#public-sample-files-for-free-testing)
- [Ready-to-Import Workflow Templates](#ready-to-import-workflow-templates)
- [Node Options & Advanced Settings](#node-options--advanced-settings)
- [Error Handling & Automatic Retries](#error-handling--automatic-retries)
- [Timeout & Performance](#timeout--performance)
- [Compatibility](#compatibility)
- [Documentation & Links](#documentation--links)
- [License & Support](#license--support)

---

## Typical Automation Workflows

- 📥 **Accounts Payable & Invoicing:** Read invoice attachments from **Gmail**, **Microsoft 365 / Outlook**, **IMAP**, or cloud storage (**Nextcloud**, **Google Drive**, **Dropbox**). Extract totals, line items, VAT rates, and IBANs, then create bills in QuickBooks, Xero, DATEV, Sage, SAP, Airtable, or PostgreSQL.
- 🔀 **Intelligent Document Routing:** Route documents arriving at a shared inbox. Use a Switch node on `error.detected_type` to catch mismatches (for example, when a vendor sends a credit note, delivery note, or order confirmation to the invoice inbox) and route to the correct workflow branch.
- 🏦 **Automated Bank Reconciliation:** Ingest bank statements (whether as scanned PDF, XML camt.053, or SWIFT MT940/MT942), iterate over `transactions[]` with booking dates, counterparty details, and reference IDs, and match payments against open invoices.
- 👥 **Candidate & Resume Parsing (ATS):** Ingest incoming PDF resumes and turn them into structured candidate records (contact info, work history, education, skills, certifications) in Notion, Airtable, or Personio.
- 📦 **Order & Delivery Verification:** Ingest delivery notes and purchase orders to automatically match shipped goods and quantities against inventory or ERP records.

---

## Two Ways to Run in n8n

| Feature | Community Node *(Recommended)* | HTTP Workflow Templates |
| --- | --- | --- |
| **Best for** | Self-hosted n8n instances (2.x / 3.x) | n8n Cloud & users who prefer no npm packages |
| **Setup** | Install via **Settings → Community nodes** | Import `.n8n.json` directly into n8n canvas |
| **Node Type** | Native **Parser API KI+** node | Built-in HTTP Request + Switch + Wait nodes |
| **Credentials** | Dedicated credential with auto-validation | Standard Header Auth (`Authorization: Bearer ...`) |
| **Retries & Backoff** | Handled automatically by node options | Pre-configured 3x Wait loop in the template |
| **Test Entry** | Direct canvas execution with input binary | Built-in interactive test form trigger included |

---

## Installation

### Self-Hosted n8n

1. Open your n8n web interface and navigate to **Settings → Community nodes**.
2. Click **Install a community node**.
3. Enter the package name:
   ```text
   n8n-nodes-parser-api-ki
   ```
4. Check the acknowledgement box and click **Install**.

> **Self-Hosting Environment Flags:** Ensure community packages are enabled in your environment:
> - `N8N_COMMUNITY_PACKAGES_ENABLED=true`
> - On n8n 3.0+: `N8N_UNVERIFIED_PACKAGES_ENABLED=true` (until Creator verification is finalized).

### n8n Cloud

On n8n Cloud, community nodes require package verification. In the meantime, you can run all document parsing immediately using the [Ready-to-Import Workflow Templates](#ready-to-import-workflow-templates) (built with standard native nodes).

---

## Credentials & API Keys

Create a credential of type **Parser API KI+ API** and paste your API key without the `Bearer` prefix:

| Key | Usage & Cost | Description |
| --- | --- | --- |
| `pak_live_…` | **Live account** (Spends credits) | Your production API key from the [Parser API KI+ Dashboard](https://parser-api.micro-ki.de/account/zugang). Parsing real files spends prepaid credits. Need credits? [Get the Starter Package](https://parser-api.micro-ki.de/starten) (German web checkout · pay-as-you-go, no recurring subscription). |
| `pak_test_X0001` | **Public Sandbox** (`0` credits, free) | Public test key. Ignores uploaded file content, executes no AI inference, spends **`0` credits**, and always returns the official reference sample JSON for the selected endpoint. Ideal for building and testing workflows. |

> **Security & Validation:** Saving the credential verifies the key against `GET /api/v1/account` (`0` credits) and displays your account email address. The server host is hardcoded to `https://parser-api.micro-ki.de`, ensuring your API key is never sent to any other destination.

---

## Operations & Document Types

The node provides four operations:

| Operation | HTTP Call | Description |
| --- | --- | --- |
| **Parse Document** *(default)* | `POST /api/v1/{type}` | Sends the binary file and outputs the fixed, predictable JSON schema. |
| **Get Quote** | `POST /api/v1/quote` | Calculates exact credit cost, billable units, kind, and page count (`0` credits). |
| **Get Account Balance** | `GET /api/v1/account` | Retrieves balance, available credits, email, and alert thresholds (`0` credits). |
| **Get Recent Usage** | `GET /api/v1/usage` | Returns calls from today and yesterday (up to 50, newest first). Filterable by type. |

### Document Types & Output Schemas

When using **Parse Document**, select the matching document type:

| Document Type | Endpoint | Output Schema | Specification (EN / DE) |
| --- | --- | --- | --- |
| **Invoice** | `/api/v1/invoice` | `invoice.v1` | [EN](https://parser-api.micro-ki.de/doku/rechnung.en.md) ([PDF](https://parser-api.micro-ki.de/doku/rechnung.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/rechnung.de.md) ([PDF](https://parser-api.micro-ki.de/doku/rechnung.de.pdf)) |
| **Credit Note** | `/api/v1/credit-note` | `creditnote.v1` | [EN](https://parser-api.micro-ki.de/doku/gutschrift.en.md) ([PDF](https://parser-api.micro-ki.de/doku/gutschrift.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/gutschrift.de.md) ([PDF](https://parser-api.micro-ki.de/doku/gutschrift.de.pdf)) |
| **Delivery Note** | `/api/v1/delivery-note` | `deliverynote.v1` | [EN](https://parser-api.micro-ki.de/doku/lieferschein.en.md) ([PDF](https://parser-api.micro-ki.de/doku/lieferschein.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/lieferschein.de.md) ([PDF](https://parser-api.micro-ki.de/doku/lieferschein.de.pdf)) |
| **Purchase Order** | `/api/v1/purchase-order` | `purchaseorder.v1` | [EN](https://parser-api.micro-ki.de/doku/bestellung.en.md) ([PDF](https://parser-api.micro-ki.de/doku/bestellung.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/bestellung.de.md) ([PDF](https://parser-api.micro-ki.de/doku/bestellung.de.pdf)) |
| **Bank Statement** | `/api/v1/bank-statement` | `bankstatement.v1` | [EN](https://parser-api.micro-ki.de/doku/kontoauszug.en.md) ([PDF](https://parser-api.micro-ki.de/doku/kontoauszug.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/kontoauszug.de.md) ([PDF](https://parser-api.micro-ki.de/doku/kontoauszug.de.pdf)) |
| **CV** | `/api/v1/cv` | `cv.v1` | [EN](https://parser-api.micro-ki.de/doku/lebenslauf.en.md) ([PDF](https://parser-api.micro-ki.de/doku/lebenslauf.en.pdf)) · [DE](https://parser-api.micro-ki.de/doku/lebenslauf.de.md) ([PDF](https://parser-api.micro-ki.de/doku/lebenslauf.de.pdf)) |

---

## Quick Start

1. **Provide a Binary File:** Add a node that outputs a file in a binary property (default name: `data`), such as **Gmail** (*Watch Messages / Get Attachments*), **Microsoft Outlook**, or **Read/Write Files from Disk**.
2. **Add Parser API KI+:** Connect the **Parser API KI+** node and select **Parse Document** and the desired **Document Type**.
3. **Execute:** Run the workflow. The output item is the clean, structured JSON from the API (for example `$json.invoice.number`, `$json.totals.due`, `$json.lines`).

### Handling Files from URLs

This node accepts binary files, not URLs. If your upstream trigger only provides a download link:
1. Insert an **HTTP Request** node before Parser API KI+.
2. Set **Method** to `GET` and **URL** to your download link.
3. In options, set **Response > Response Format** to `File`.
4. Ensure the output property is named `data`.

---

## Working with Line Items & Arrays

Documents such as invoices, delivery notes, and bank statements include repeating item collections (`lines[]` or `transactions[]`).

To process these items individually in n8n:

```
[ Ingest File ] ➔ [ Parser API KI+ ] ➔ [ Split Out: body.lines ] ➔ [ Create Row / ERP Item ]
```

1. Insert n8n's native **Split Out** (or **Item Lists**) node directly after **Parser API KI+**.
2. Set **Field to Split Out** to:
   - `lines` (for invoices, credit notes, delivery notes, purchase orders)
   - `transactions` (for bank statements)
3. Each item in the array will become a separate n8n execution item, making it trivial to insert rows into Google Sheets, Airtable, or your ERP.
4. *(Optional)* If you process high volumes of files, place a **Loop Over Items** node with a batch size of 5–10 items before the parser to stay comfortably within the API's standard rate limit (60 calls/min).

---

## Public Sample Files for Free Testing

You can build and verify your n8n workflows without connecting live mailboxes or spending credits. Use an **HTTP Request** node (*Response Format: File*) to download any of these synthetic sample files:

| Document Type | Format | Sample Download URL |
| --- | --- | --- |
| **Invoice** (Hybrid e-invoice) | ZUGFeRD / Factur-X PDF | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/invoice.pdf` |
| **Invoice** (Pure XML) | XRechnung CII XML | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/invoice.xml` |
| **Credit Note** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/credit-note.pdf` |
| **Delivery Note** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/delivery-note.pdf` |
| **Purchase Order** | PDF Scan | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/purchase-order.pdf` |
| **Bank Statement** | Multi-page PDF | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/bank-statement.pdf` |
| **CV / Resume** | English PDF CV | `https://raw.githubusercontent.com/Micro-KI/make-app-parser-api-ki/main/samples/cv.pdf` |

Combine these download URLs with the sandbox key `pak_test_X0001` for 100% free offline development.

---

## Ready-to-Import Workflow Templates

Running on **n8n Cloud** or prefer a turnkey workflow without manually wiring error routers or wait loops? Import one of our production-ready HTTP templates from [`workflows/`](workflows/):

| Document Type | Workflow Template | Included Capabilities |
| --- | --- | --- |
| **Invoice** | [`parser-api-ki-invoice.n8n.json`](workflows/parser-api-ki-invoice.n8n.json) | Upload form, HTTP request, 6-branch switch (`ok`, `human`, `credits`, `wait`, `unusable`, `other`), auto-retry loop, optional support ticket |
| **Credit Note** | [`parser-api-ki-credit-note.n8n.json`](workflows/parser-api-ki-credit-note.n8n.json) | Credit note parsing with `preceding_number` review checks, wait loop, optional support |
| **Delivery Note** | [`parser-api-ki-delivery-note.n8n.json`](workflows/parser-api-ki-delivery-note.n8n.json) | Delivery note parsing (`lines[].quantity`, `unit`), wait loop, optional support |
| **Purchase Order** | [`parser-api-ki-purchase-order.n8n.json`](workflows/parser-api-ki-purchase-order.n8n.json) | Purchase order parsing (deterministic UBL Order XML or Mistral AI), wait loop, optional support |
| **Bank Statement** | [`parser-api-ki-bank-statement.n8n.json`](workflows/parser-api-ki-bank-statement.n8n.json) | Bank statement parsing (`transactions[]`, `balances`), wait loop, optional support |
| **CV / Resume** | [`parser-api-ki-cv.n8n.json`](workflows/parser-api-ki-cv.n8n.json) | Candidate CV parsing (`person.email`, `skills`, `experience`), wait loop, optional support |

### How to Import into n8n:
1. In n8n, open or create a workflow, click the **`...` (More)** menu in the top right, and choose **Import from File**.
2. Select the downloaded `.n8n.json` file.
3. In **Header Auth**, set Name = `Authorization` and Value = `Bearer <YOUR_API_KEY>` (or test key `Bearer pak_test_X0001`).
4. In the templates, parsed document fields sit under `$json.body.*` (e.g. `{{ $json.body.invoice.number }}`). Use n8n's **Split Out** node on `body.lines` or `body.transactions` for line-by-line processing.
5. Read the purple **Sticky Notes** on the canvas for configuration tips and connecting your real triggers.

---

## Node Options & Advanced Settings

Under **Options** on the node, you can configure optional behaviors:

| Option | Available in | Default | Effect |
| --- | --- | --- | --- |
| **Read Lines with OCR** | `parse`, `quote` (Invoice only) | `false` | Sends `X-Parser-Lines: ocr`. For hybrid ZUGFeRD or Factur-X PDFs in `MINIMUM` or `BASIC WL` profile whose XML contains header totals but no line items (`warnings` contains `xml_without_lines`). The AI reads line items from the visible page while preserving XML header and total values intact. Billed at the per-page PDF-OCR rate. |
| **Force a Fresh Read** | `parse`, `quote` | `false` | Sends `X-Parser-Force: 1`. Bypasses the 15-minute server cache and forces a fresh extraction (spending credits again). On hybrid ZUGFeRD/Factur-X PDFs, skips the embedded XML and reads the visible page via OCR (`xml_forced_ocr`). In **Get Quote**, calculates the price of a fresh parse (`0` credits). |
| **Idempotency Key** | `parse` | *Automatic* | Sends `Idempotency-Key` (`8` to `128` characters: `A–Z`, `a–z`, `0–9`, `.`, `_`, `-`). **Default:** Automatically generated from execution ID and item index (e.g. `000001-0`). Reused on retries so an item is never billed twice. You can supply a custom unique string (e.g. `gmail-{{ $json.id }}`); reusing the same key for a different file returns `409 idempotency_key_conflict`. |
| **Remove the File Afterwards** | `parse`, `quote` | `true` | Drops the input binary data from the item after a successful call to conserve n8n memory. Other binary fields are kept intact. |
| **Retry on a Short Outage** | all operations | `true` | Automatically waits and retries up to 3 times on transient failures (`429`, `409 parse_in_progress`, `409 account_busy`, `5xx`), respecting the server's `Retry-After` header. |

---

## Error Handling & Automatic Retries

Parser API KI+ answers every failure with an HTTP status code, stable snake_case `error.code`, descriptive English `error.message`, and—when a document was sent to the wrong endpoint—the `detected_type` hint:

```json
{
  "request_id": "req_01JG...",
  "error": {
    "code": "unsupported_document_type",
    "message": "Credit notes go to /api/v1/credit-note.",
    "detected_type": "credit_note"
  }
}
```

### Node Error Behavior (Node Settings → On Error)

- **Stop Workflow *(default)*:** The workflow halts immediately, logging the HTTP status and English API error message.
- **Continue:** The item proceeds to the regular output with `error.code`, `error.message`, `error.detected_type`, `request_id`, and `httpStatus`. The original binary file remains intact on the item, allowing you to route failed items using a **Switch** or **If** node:
  - `httpStatus == 402` (`insufficient_credits`): Send an email or Slack alert to top up credits.
  - `httpStatus == 422` with `detected_type`: Forward the document to the correct endpoint branch.
  - `httpStatus == 413` or `415`: Route to a manual review queue.

### Built-in Retries

When **Retry on a Short Outage** is enabled (default), the node automatically handles transient delays:
- Retried: `429 rate_limited`, `409 parse_in_progress`, `409 account_busy`, and transient `5xx` server errors.
- Never retried: `401` (invalid key), `402` (insufficient credits), `409 idempotency_key_conflict`, `413`/`415`, `422` (unsupported document).
- The retry delay respects the server's `Retry-After` header (up to a safe maximum of 120s per retry).

---

## Timeout & Performance

The node configures a **280-second HTTP timeout**, perfectly matching the 270-second server processing budget of Parser API KI+:
- **Structured Files** (ZUGFeRD, Factur-X, XRechnung, EDIFACT, camt, MT940): Processed in **`< 2 seconds`** deterministically.
- **Scanned Multi-Page PDFs & Images** (up to 20 pages / 15 MB): Complete OCR and AI extraction within the full 280-second window.

---

## Compatibility

- Built for **n8n 2.x** and **n8n 3.x** using `n8nNodesApiVersion: 1`.
- Self-hosted instances require community packages enabled:
  ```env
  N8N_COMMUNITY_PACKAGES_ENABLED=true
  N8N_UNVERIFIED_PACKAGES_ENABLED=true
  ```

---

## Documentation & Links

- **In-Depth Node Guides:**
  - [Operations, fields, and options](docs/operations.md)
  - [Errors, retries, and idempotency](docs/errors-and-retries.md)
  - [Development, building, and releases](docs/development.md)
- **Detailed Endpoint Specifications (English & German):**
  - Invoice (`invoice.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/rechnung.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/rechnung.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/rechnung.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/rechnung.de.pdf)
  - Credit Note (`creditnote.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/gutschrift.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/gutschrift.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/gutschrift.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/gutschrift.de.pdf)
  - Delivery Note (`deliverynote.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/lieferschein.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/lieferschein.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/lieferschein.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/lieferschein.de.pdf)
  - Purchase Order (`purchaseorder.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/bestellung.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/bestellung.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/bestellung.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/bestellung.de.pdf)
  - Bank Statement (`bankstatement.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/kontoauszug.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/kontoauszug.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/kontoauszug.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/kontoauszug.de.pdf)
  - CV (`cv.v1`): [EN (.md)](https://parser-api.micro-ki.de/doku/lebenslauf.en.md) · [EN (.pdf)](https://parser-api.micro-ki.de/doku/lebenslauf.en.pdf) | [DE (.md)](https://parser-api.micro-ki.de/doku/lebenslauf.de.md) · [DE (.pdf)](https://parser-api.micro-ki.de/doku/lebenslauf.de.pdf)
- **Platform Reference:**
  - [Micro-KI+ Platform & Product Overview](https://micro-ki.de)
  - [Parser API KI+ Web Documentation](https://parser-api.micro-ki.de/doku)
  - [n8n Integration Landing Page](https://parser-api.micro-ki.de/n8n)

---

## License & Support

- **Node License:** [MIT](LICENSE) — The MIT license covers this n8n community node and workflow templates. Parser API KI+ is a commercial web service.
- **Issues & Contributions:** Report bugs or suggest improvements in [GitHub Issues](https://github.com/Micro-KI/n8n-nodes-parser-api-ki/issues).
- **Security Inquiries:** For vulnerability disclosures, please review [SECURITY.md](SECURITY.md) or contact `support@micro-ki.de`.
