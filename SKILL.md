---
name: buaa-reimbursement
description: Prepare and, when explicitly authorized, submit consumables and other expense reimbursement materials through a BUAA-affiliated finance workflow. Covers order review, invoice and payment evidence, finance workbooks, and offline-submission covers.
---

# BUAA reimbursement

Use this skill for a reimbursement package or filing task for a BUAA-affiliated finance system. It supports both preparing evidence and entering an already-reviewed reimbursement draft. Follow the user's chosen scope and the currently available portal. Do not assume that a portal, browser profile, network route, or login session from a previous task is still available.

## Workflow

### 1. Establish the scope

- Ask for the inclusive purchase/order date range, reimbursing project or projects, reimbursee(s), and which expenses are in scope. If the user has already supplied an audited selection workbook, use it instead of collecting every order again.
- Ask whether the requested result is an order-review workbook, a complete reimbursement package, portal data entry, or all of these. Clarify whether invoices and payment proof are required when the request does not say.
- Ask for the current invoice header and required reimbursement rules only when they are not already available in the conversation or source materials. Do not copy personal billing, bank, tax, email, or login details into this skill or a public repository.
- Identify previous reimbursement records or archives when supplied. Exclude a prior reimbursement only when order ID, invoice number, or another reliable identifier establishes the match. Keep ambiguous matches for review.

### 2. Collect orders and prepare the user's review

- Check which authenticated Taobao surfaces and device-control methods are actually available for this task. Prefer a working desktop browser for order search, screenshots, and downloads. Do not assume a saved login, browser profile, or phone connection still works.
- If the browser is blocked by a login challenge, CAPTCHA, repeated errors, or unusable loading, ask the user to complete the required verification. Continue on the phone only if a phone is connected and the user has authorized its operation for this task, using a control method available in the current environment. Do not assume ADB or another particular phone tool is installed.
- When both devices are available, split only non-overlapping order ranges or order IDs. Keep one durable progress register mapping each order ID to its source device, capture/download status, and output path. Avoid concurrent actions against the same account page or order, and reconcile the register before retrying so work is not duplicated. If one device becomes unavailable, move its unfinished orders to the other and update the register.
- Complete QR, SMS, CAPTCHA, and other account verification with the user in the device session. Never ask them to send credentials or one-time codes in chat. Do not bypass a platform verification challenge.
- Retrieve all orders within the agreed range unless the user sets a narrower purpose or category filter. Keep exact order IDs as text and retain the original order evidence.
- Make a review workbook with one order per row. Use a simple first-column selection mark that works in Excel and WPS, followed by the order screenshot and adjacent payment-evidence columns for bank, Alipay, WeChat, or another channel. Add order date, full item/SKU description, seller, actual paid amount, order ID, invoice status when known, and notes.
- Capture the order list or detail page from the device where the order is visible. Keep the original screenshot intact. For the review copy, preserve the page/screen context, platform header, column labels, and layout, mark the target order clearly, and obscure unrelated orders while retaining enough context to authenticate the page. Keep order ID, date, item/specification, amount, and status readable where shown. Do not crop down to a single reconstructed row.
- If an invoice file must be downloaded to a phone, transfer it to the durable reimbursement folder and verify it opens before removing the phone copy when the user requested phone cleanup.
- For bank statements, preserve the full original page and bank/header information. Highlight the matched transaction and obscure unrelated transactions according to the user's instructions. Keep a payment screenshot on the same workbook row as the order it supports.
- Leave missing or ambiguous evidence visible and label its status. Do not present an inferred payment match as confirmed.
- Send the workbook for user review and wait for the user's marked copy or exact selected order IDs before assembling the reimbursement batch.

### 3. Reconcile selected orders, invoices, and payments

- Match returned selections by exact order ID, not row number or product title. Report selected, unselected, duplicate, missing, and ambiguous rows. Calculate the selected total from unique orders.
- Calculate reimbursable order amounts from actual paid amounts and exclude refunded portions. Keep invoice face value, order paid amount, and payment transactions as separate facts.
- Search the invoice center, order detail, seller messages, and user-provided mail attachments when invoice collection is requested. Download and inspect available invoice files. Match invoice number, issue date, title/tax identity, amount, item, and order coverage where available.
- Use explicit invoice statuses such as `已下载并核验`, `已申请`, `已联系商家`, `无记录`, `未开票`, `已开票待下载`, or `待确认`. A chat promise, application, or invoice-center search result is not a downloaded verified invoice.
- Contact a seller, request, reissue, or change invoice details only when the user has specifically requested that action and the necessary information is known. Ask before making a consequential invoice-type or eligibility choice.
- Prefer a matching bank-statement transaction when it clearly supports the order. Use Alipay for Huabei payments or where the bank transaction is unavailable, as the user directs. If one order was paid in multiple parts, include each supporting transaction and verify their sum against the order payment. Keep the separate proof images together in that order's folder.
- If the purchase date and payment date differ, include the payment detail when it helps establish the match. Distinguish a payment record from an order screenshot.
- Classify project and purpose from the user's explicit project mapping and item details. Write a concrete use, such as connection, calibration, robot lighting, or robot power, only when supported by the user or reviewed source material. Ask about uncertain project assignments.

### 4. Produce both spreadsheet views and the evidence package

When a completed package is requested, prepare two distinct workbooks:

1. **User review workbook.** Keep one order per row, the selection mark first, and order, Alipay, bank, and other relevant evidence images side by side. State clearly when a proof is missing, not applicable, or uncertain. Prefer basic Excel/WPS-compatible cell marks over unsupported checkbox plugins.
2. **Finance workbook.** Use a single-sheet summary-and-detail layout. Put project subtotals and the overall total at the top, then list each selected order below with date, order ID, full item name, use/purpose, and the actual reimbursable amount. Do not embed screenshots in this finance sheet when the user asks for the concise finance-facing format. Exclude refunds and avoid counting one order or payment twice.

Organize the package by order. Name each order folder with date, a readable item name, amount, and order ID for uniqueness. Put the order screenshot, every relevant payment-proof image, and invoice file directly in that folder. Use descriptive filenames that identify the date, item, amount, evidence type, payment channel, and transaction detail where applicable. Keep the review workbook, finance workbook, evidence folders, and ZIP in a durable user-controlled location. Never rely on `/tmp` for deliverables or resumable work.

Before delivery, reopen both workbooks, reconcile summary totals against detail rows, inspect that embedded images are aligned and readable, verify invoice files and payment matches, check filenames and folder membership, and run archive integrity validation. Report unresolved evidence separately.

### 5. Enter and submit through the finance portal

- Use the institution's currently available portal and the user's preferred dedicated browser or remote desktop. Let the user complete login, MFA, CAPTCHA, and other identity checks in the browser. Do not ask for or store a password or one-time code in chat, scripts, logs, or this skill.
- Prefer the existing unsubmitted draft when its business number, project, amount, and reimbursee match. Do not create a duplicate or delete another draft. If no exact draft exists, prepare a new form only when the user requested data entry.
- Before moving past a form step, confirm the live page has loaded the expected business number, nonzero detail rows, amount, project, and invoice/payment sections. If the portal shows zero amount, missing rows, a timeout, a network error, or inconsistent data, stop and recover the page or connection. Never advance or submit a partially loaded draft.
- Verify invoice count/status and invoice total against the saved review records. Check the payment method, beneficiary, bank, account, payment amount, and zero balance difference against the selected reimbursee's verified source. Do not silently substitute a bank account.
- Save drafts when requested. Click an online or offline submission control only after the user explicitly authorized submission of the exact reviewed draft(s). If authorization covers filling or saving only, stop before submission.
- For an offline-signature route, choose the portal's offline-signature action, then verify the resulting appointment number, business number, reimbursee, project, amount, invoice count, and payment details. Describe this as an offline reimbursement appointment/submission, not as final reimbursement payment or completion of paper signatures.
- Download the portal-generated reimbursement cover or official export. Do not recreate it from screenshots or compose a substitute PDF. Verify the PDF opens and displays the appointment/business number, reimbursee, project, amount, and invoice list. Save it next to the batch's other submitted materials and report the appointment number and remaining paper-signature steps, if any.

## Completion report

Report the date range, selected order count and paid total, invoice counts/statuses, matched/missing payment proofs, project totals, output folder/workbooks/ZIP, and any unresolved cases. For portal work, separately report each draft's business number, reimbursee, amount, appointment number, portal state, and cover-PDF path. Do not label a draft, appointment, or printed cover as finally reimbursed unless the system confirms payment or settlement.
