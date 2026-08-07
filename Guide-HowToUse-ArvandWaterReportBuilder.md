# 📘 Arvand Water Report Builder – Full User Guide

> **Audience**: Project owners, non‑technical stakeholders, and developers who need a clear, step‑by‑step manual for testing the Report Builder with *their own* Microsoft Access database.

---

## Table of Contents
- [📘 Arvand Water Report Builder – Full User Guide](#-arvand-water-report-builder--full-user-guide)
  - [Table of Contents](#table-of-contents)
  - [1. What is the Report Builder?](#1-what-is-the-report-builder)
  - [2. Key Concepts \& Terminology](#2-key-concepts--terminology)
  - [3. Prerequisites](#3-prerequisites)
  - [4. Preparing Your Access Database](#4-preparing-your-access-database)
  - [5. Installing \& Starting the Application](#5-installing--starting-the-application)
  - [6. User Interface Walk‑through](#6-user-interface-walkthrough)
  - [7. Mapping Legacy Fields to the Builder](#7-mapping-legacy-fields-to-the-builder)
    - [Example Mapping (using the client’s default table)](#example-mapping-using-the-clients-default-table)
  - [8. Running a Test Report (Step‑by‑Step)](#8-running-a-test-report-stepbystep)
  - [9. Understanding the Results](#9-understanding-the-results)
  - [10. Exporting \& Printing](#10-exporting--printing)
  - [11. Common Questions \& Troubleshooting](#11-common-questions--troubleshooting)
  - [12. Changing the Guide Language](#12-changing-the-guide-language)
  - [13. Appendix – Full Field Mapping Table](#13-appendix--full-field-mapping-table)
    - [🎉 You’re ready!](#-youre-ready)

---

## 1. What is the Report Builder?
The **Arvand Water Report Builder** is a desktop dashboard (built with **ElectronJS**) that lets you:
- **Read** historic sales data from your existing Microsoft Access (`.accdb`) file.
- **Add** custom columns (Add, Subtract, Opening Balance, Closing Balance, etc.).
- **Automatically calculate** totals using the built‑in **Ripple Engine**.
- **Export** the final report as PDF or CSV, or **print** it directly.

All **original sales rows** stay untouched – the builder only **reads** them.

---

## 2. Key Concepts & Terminology
| Term | Meaning |
|------|----------|
| **Legacy DB** | Your existing Access database (e.g., `Client_Legacy_DB.accdb`). It contains the raw `Sales_Activities` table.
| **DB Fetch column** | A special column in the builder that pulls a **SUM** of a numeric field (e.g., `Qty_Sold`) from the legacy DB.
| **Opening Balance** | Starting quantity for a reporting period – calculated automatically by the Ripple engine.
| **Add / Subtract columns** | User‑defined columns that increase or decrease the running total.
| **Closing Balance** | Final total after applying all adds/subtracts and the fetched value.
| **Ripple Engine** | Background process that updates derived columns instantly after any data entry.

---

## 3. Prerequisites
1. **Microsoft Access** installed (to open the `.accdb` file if you need to verify data).  
2. **Node.js (>=18)** and **npm** installed on your workstation.  
3. The **Report Builder** source folder (`s:\PROJECTS\Arvand‑Water‑Report‑Builder`).  
4. Your **client Access file** (e.g., `Client_Legacy_DB.accdb`). Keep it somewhere accessible, e.g., `C:\Data\Client_Legacy_DB.accdb`.
5. Basic knowledge of **date formats** (the app expects `YYYY‑MM‑DD`).

---

## 4. Preparing Your Access Database
1. **Open the Access file** and locate the **sales table** (normally named `Sales_Activities`).
2. Ensure it contains at least the following columns (names are case‑insensitive):
   - `Qty_Sold` – numeric quantity of water sold.
   - `Date_Sold` – date of the transaction.
   - `Item_Name` – name of the factory/plant (e.g., `Factory A`).
3. **Do NOT modify** any row values for testing – the builder will only read them.
4. If your column names differ, **note the exact names**; you will map them later in the UI.
5. Save the file and close Access.

---

## 5. Installing & Starting the Application
```powershell
# 1️⃣ Navigate to the project directory
cd "s:\PROJECTS\Arvand-Water-Report-Builder"

# 2️⃣ Install dependencies (run once)
npm install

# 3️⃣ Start the Electron development server
npm run dev
```
The UI will open in a desktop window once the build finishes (≈10‑15 seconds).

---

## 6. User Interface Walk‑through
| Area | Description |
|------|-------------|
| **Sidebar** | Links to *Data Entry*, *Setup Builder*, *Report Builder*, and *User Guide*.
| **Setup Builder** | Define a new report template – choose a name, date range, rows (e.g., `Factory A`, `Factory B`) and columns.
| **Report Builder** | Preview data, run Ripple, export PDF/CSV, or click **Print**.
| **Data Entry** | Input daily numbers for each row/column.
| **Language Switch** (top‑right) | Choose **English** (default) or **Nigeria** – the guide text updates instantly.

---

## 7. Mapping Legacy Fields to the Builder
When you add a **DB Fetch** column in *Setup Builder*, the UI shows four dropdowns:
1. **Source Table** – select the table that holds your historic data (e.g., `Sales_Activities`).
2. **Value Column (SUM)** – choose the numeric column you want to sum (`Qty_Sold`).
3. **Match Report Date to** – pick the date column (`Date_Sold`).
4. **Match Item Row to** – pick the identifier column (`Item_Name`).

### Example Mapping (using the client’s default table)
```text
Source Table:          Sales_Activities
Value Column (SUM):    Qty_Sold
Match Report Date to:  Date_Sold
Match Item Row to:    Item_Name
```
If your client’s Access file uses different names (e.g., `Quantity`, `SaleDate`, `Factory`), simply select those names from the dropdowns – the app works regardless of the exact spelling.

---

## 8. Running a Test Report (Step‑by‑Step)
1. **Open Setup Builder** (sidebar → *Setup Builder*).  
2. Click **+ New Report** and give it a title (e.g., `July‑2026 Water Report`).
3. **Select Date Range** – use the calendar presets or type a custom range.
4. **Add Rows** – click **Add Row** and type the names of your factories (e.g., `Factory A`, `Factory B`).
5. **Add Columns** in the exact order required by the client:
   - `Opening Balance` – type column, **Start Qty** (auto‑calculated).
   - `Daily Intake` – type column, **Add**.
   - `Returns` – type column, **Add**.
   - `Sales` – type column, **Subtract**.
   - `Legacy Sales Data` – **DB Fetch** (follow the mapping from section 7).
   - `Closing Balance` – type column, **Result** (auto‑calculated).
6. **Save** the template.
7. Switch to **Data Entry** and fill in numbers for each row/column for a specific day.
8. Click **Preview Data** – the grid shows the calculated totals.
9. The **Ripple Engine** runs automatically; you will see a subtle spinner while it updates.
10. Once satisfied, go to **Report Builder** and:
    - Click **Export PDF** to download a PDF.
    - Click **Print** to send the same PDF directly to your printer.

---

## 9. Understanding the Results
- **Opening Balance** = value stored from the previous reporting period (or `0` for the first day).  
- **Add columns** increase the balance (e.g., daily production, returns).  
- **Subtract columns** decrease the balance (e.g., sales, damage).  
- **Legacy Sales Data** is the summed `Qty_Sold` from the Access table for the selected date range.  
- **Closing Balance** = `Opening + Σ(Add) – Σ(Subtract) + LegacyFetch`.  
- The **Preview grid** shows each column per row and a **TOTAL** row at the bottom.

---

## 10. Exporting & Printing
The **Export PDF** button already existed; we added a **Print** button that:
1. Generates the same PDF internally.
2. Opens a hidden `<iframe>` with the PDF content.
3. Calls `iframe.contentWindow.print()` – your system print dialog appears.
4. No extra file is saved; the action is instantaneous.

Both actions respect the current styling (dark mode, gradients) for a premium look.

---

## 11. Common Questions & Troubleshooting
| Question | Answer |
|----------|--------|
| *Why does the legacy table stay unchanged?* | The app only runs `SELECT … SUM()` queries – it never writes back to the legacy DB. This protects the client’s source data.
| *My dropdowns are empty – I don’t see my table name.* | Make sure the Access file is **opened** by the app. Click the **⚙️ Settings → Open Legacy DB** button and browse to `Client_Legacy_DB.accdb`. Then reload the Setup Builder.
| *I get “No items or columns available”.* | That usually means the DB connection failed. Verify the file path and that the Access file isn’t opened in exclusive mode.
| *The numbers don’t add up.* | Check that the **Value Column (SUM)** is a **numeric** field. Non‑numeric columns will be ignored by the fetch.
| *Can I use the tool on a different Access file?* | Absolutely – just map the new fields in the DB Fetch column as described in section 7.

---

## 12. Changing the Guide Language
At the top‑right of every screen there is a **language selector**:
- **English** – default, all guide text shown here.
- **Nigeria** – switches UI labels and this guide into Nigerian‑English (simple, clear wording).
Select the desired language and the entire interface refreshes instantly.

---

## 13. Appendix – Full Field Mapping Table
| Legacy Table | Legacy Field | Intended Use in Builder |
|--------------|--------------|------------------------|
| `Sales_Activities` | `Qty_Sold` | Value Column (SUM) – total quantity sold.
| `Sales_Activities` | `Date_Sold` | Match Report Date to – filters rows by the selected date range.
| `Sales_Activities` | `Item_Name` | Match Item Row to – maps each factory/plant.
| *If your file uses different column names, replace them in the mapping UI.* |

---

### 🎉 You’re ready!
Follow the steps above, test with your own Access file, and you’ll have a fully‑functional, visually‑rich report ready for the client’s business meetings.

*For any remaining doubts, refer back to the **User Guide** tab inside the application, or contact the development team.*
