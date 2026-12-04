# 🧾 Price Lists → Odoo Products

An n8n workflow that takes a supplier price list and produces a sheet you can import into Odoo as products. The table structure is rebuilt in code, and an LLM is used only for the part a parser can't do: reading what each cell means.

This repository explains the idea and the workflow. It does not contain the workflow export, the code, any file or sheet identifiers, or credentials.

---

## 🎯 The problem

A company running Odoo receives price lists from a dozen suppliers, and every file looks different:

- headers in Arabic, product names in Arabic, categories in neither
- merged cells, so one product name sits beside three barcode rows
- section titles that look like product rows
- notes dropped between sections, like "الأسعار شاملة الضريبة"
- two or three price columns with no fixed rule for which one is the sales price
- some products have a barcode, some don't

Someone then retypes all of it into Odoo, a few hundred rows per file.

### Why not send the whole file to a model

That was the first thing I tried, and the results weren't reliable.

Merged cells stop carrying their meaning once the table is flattened into text. A row that reads `6221…58 | 365` has lost the product name that was spanning down from two rows above, and the model fills that gap with something plausible instead of leaving it empty. The cost also scales per row, since the model ends up walking the table structure itself. And when a cell is blank, the model will often write a barcode that was never in the file.

---

## 💡 The idea

Split the work by which tool is actually suited to it.

A table's geometry is deterministic: which cell belongs to which row, what a `rowspan` carries downward, which lines are headers. That part can be computed, so it goes in a parser. Deciding which cell is the product name, which category a product falls into, and which of three numbers is the price needs reading comprehension, so that part goes to the model.

---

## ⚙️ How it works

### 0. Parse the file into Markdown

Supplier files arrive in whatever format the supplier uses, including PDFs and scans. Before the workflow runs, the file goes through LlamaCloud, which parses it into structured Markdown and lands it on Google Drive. Complex tables stay as HTML inside that Markdown, which is what the parser in step 2 works on.

### 1. Read the file

The workflow pulls the Markdown file from Google Drive and reads it as raw text.

### 2. Rebuild the table in code

Most of the work happens here, with no model involved. A code node:

- finds every `<table>`, then every row and cell inside it
- carries `rowspan` and `colspan` into a real grid, so a name spanning three rows appears on all three
- decodes HTML entities, strips tags, and collapses whitespace
- drops header rows (`اسم الصنف`, `رقم الموديل`, `باركود`) and single-cell rows

What comes out is one clean row per candidate product.

### 3. Batch the rows

Rows are grouped twenty at a time, so there is one model call per batch instead of one per row. This is the main cost decision in the workflow.

### 4. The agent reads the rows

A short, strict prompt. It returns exactly four fields per product:

| Field | Rule |
| --- | --- |
| `name` | taken from the source, not rewritten |
| `product_type` | a short normalized English category, inferred from the name |
| `barcode` | exactly as it appears, or `null` |
| `price` | the product's own price, read from the row and never calculated |

The rest of the prompt is a list of things it must not do: invent values, add fields, return prose, wrap the JSON in code fences, or treat a section title as a product. When it can't tell what a category is, it returns `null`.

### 5. Validate the output

The model's reply is parsed before anything is written. Code fences are stripped if they appear anyway, the JSON is parsed, the result has to be an array, and each of the four fields gets an explicit `null` fallback. If the shape is wrong the run stops instead of writing bad rows.

### 6. Write a sheet Odoo can import

Rows are appended to a Google Sheet laid out like Odoo's product import template, with columns for External ID, Name, Product Type, Internal Reference, Barcode, Sales Price, Cost, Weight and Sales Description.

---

## 🧭 The workflow

![Workflow](./docs/workflow.png)

---

## 🛠️ Technologies used

- LlamaCloud to parse supplier files into structured Markdown before the workflow runs
- n8n for orchestration, batching and the agent node
- OpenRouter for model access
- Google Drive, where the supplier files land
- Google Sheets for the Odoo-shaped output
- Ollama, wired up as a local-model alternative to avoid per-call cost

---

## ✨ What it handles

- merged cells rebuilt into a proper grid
- Arabic headers and product names mixed with English and numbers
- section titles and free-text notes, discarded instead of imported
- missing barcodes kept as `null`
- several price columns, with the product's own price read from its row
- output shaped for Odoo's import template

---

## 📌 Example

One product spanning two barcode rows, with a section title above it and a tax note below:

    أقفال ومفصلات
    اسم الصنف    | باركود   | السعر
    كالون باب    | 6221…41  | 310
                 | 6221…58  | 365
    الأسعار شاملة الضريبة
    مفصلة 4 بوصة | —        | 48

What comes out:

| name | product_type | barcode | price |
| --- | --- | --- | --- |
| كالون باب | Door Lock | 6221…41 | 310 |
| كالون باب | Door Lock | 6221…58 | 365 |
| مفصلة 4 بوصة | Hinge | `null` | 48 |

The section title and the tax note don't become products, and the missing barcode stays empty.

---

## 🧱 Design notes

Anything that can be computed is computed, so the model runs last rather than first. Batching twenty rows per call turns a per-row cost into a per-file one. The model's reply is treated like any other untrusted input and validated before use, and a malformed response stops the run. Where a value is missing, the workflow writes `null`, because a human can spot an empty field but not a confident wrong one.

---

## 🚀 Future improvements

- Map `price` into the sheet. The agent already extracts it, but the sheet currently writes name, type and barcode only.
- Push to Odoo through its API instead of producing a sheet to import by hand.
- Accept PDF and XLSX price lists, which mainly means growing the parser.
- Deduplicate against products already in Odoo, so a re-sent price list updates instead of duplicating.
- Run the extraction on a local model to remove the per-call cost.
- Watch a Drive folder instead of starting the run by hand.

---

## 📄 What's in this repository

    Price-Lists-to-Odoo-Products/
    │
    ├── docs/
    │   └── workflow.png     the diagram above
    └── README.md

---

## 👨‍💻 About

This started as a data-entry problem and ended up being about where an LLM belongs in a pipeline. The answer here was: as late as possible, doing only the part that needs judgment, with its output checked before anything downstream uses it.
