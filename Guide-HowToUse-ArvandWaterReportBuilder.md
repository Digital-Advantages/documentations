# Arvand Water Report Builder
## Official User Guide

---

*This document is prepared for project owners and business stakeholders. No technical background is required to understand or follow this guide.*

---

## Table of Contents

1. [About This Software](#1-about-this-software)
2. [How the Software Works — The Big Picture](#2-how-the-software-works--the-big-picture)
3. [Key Terms Explained](#3-key-terms-explained)
4. [Before You Begin](#4-before-you-begin)
5. [Getting Started — First Time Setup](#5-getting-started--first-time-setup)
6. [Navigating the Application](#6-navigating-the-application)
7. [Step 1 — Connecting Your Existing Database](#7-step-1--connecting-your-existing-database)
8. [Step 2 — Creating a Report Template](#8-step-2--creating-a-report-template)
9. [Step 3 — Entering Daily Data](#9-step-3--entering-daily-data)
10. [Step 4 — Viewing Your Report](#10-step-4--viewing-your-report)
11. [Step 5 — Printing or Saving the Report as PDF](#11-step-5--printing-or-saving-the-report-as-pdf)
12. [Understanding How Balances Are Calculated](#12-understanding-how-balances-are-calculated)
13. [Frequently Asked Questions](#13-frequently-asked-questions)
14. [Language Options](#14-language-options)

---

## 1. About This Software

The **Arvand Water Report Builder** is a desktop application designed specifically for businesses that need to produce structured operational reports — such as water distribution, stock movement, or any activity that involves an opening balance, daily movements, and a closing balance.

The software connects to your **existing Microsoft Access database** (the one you already use for recording sales or other activities), reads the data from it, and uses that data to automatically fill in parts of your reports.

> **Important:** The software will never change, delete, or overwrite anything in your existing database. It only reads from it.

---

## 2. How the Software Works — The Big Picture

Think of the software in three simple steps:

**① Your Existing Database (Read Only)**
Your existing Microsoft Access file contains years of historical records — sales quantities, dates, item names, and so on. The Report Builder reads this information automatically.

**② The Report Template (You Set This Up Once)**
You define the structure of your report — what columns you need, what items you are tracking (e.g., Factory A, Factory B), and what date range you want to cover. This is done in the **Setup Builder** section and only needs to be done once per report type.

**③ The Generated Report (Automatic Calculations)**
Once the template is set and daily data is entered, the software automatically calculates:
- Opening balances carried forward from previous entries
- Totals from your database
- Closing balances after all additions and subtractions

The result is a clean, professional report you can print or export.

---

## 3. Key Terms Explained

| Term | What It Means |
|------|---------------|
| **Your Existing Database** | The Microsoft Access file your organisation already uses to record activities. The software reads from this file. |
| **Report Template** | The structure you define once — which columns and items appear on your report. |
| **Opening Balance** | The starting quantity at the beginning of a reporting period. Carried forward automatically. |
| **Add Column** | A column that adds to the running total (e.g., production received, returns). |
| **Subtract Column** | A column that reduces the running total (e.g., sales dispatched, damaged goods). |
| **Auto-Fetch Column** | A column that automatically pulls and sums a value directly from your existing database. |
| **Closing Balance** | The final calculated quantity after all additions and subtractions for the period. |
| **Ripple Engine** | The automatic calculation system. When you enter or update any number, all dependent columns recalculate instantly. |

---

## 4. Before You Begin

Before using the Report Builder, please have the following ready:

1. **Your Microsoft Access database file** (`.accdb` format) — the one containing your historical sales or activity records. It can have any name; keep it accessible on your computer.

2. **Three pieces of information about your database** — you will need to know:
   - The **name of the table** that holds your records (e.g., your sales records table).
   - The **name of the column** that contains the quantity or amount you want to report on.
   - The **name of the column** that contains the transaction date.
   - The **name of the column** that identifies the item, product, or location name.

   *You can find these by opening your Access file and looking at the table structure. If you are unsure, ask your database administrator.*

3. **The Report Builder application** installed and available on your workstation. Contact your developer if it is not yet installed.

---

## 5. Getting Started — First Time Setup

When you launch the application for the first time, you will see the main dashboard with a sidebar on the left.

**Connect your existing database:**

1. Click the **Settings** icon (⚙️) at the bottom of the sidebar.
2. Look for the option labelled **"Open Legacy Database"** or **"Connect Access File"**.
3. Click **Browse** and select your existing `.accdb` database file from your computer.
4. Once selected, the application will confirm the connection.

*After this step, the application knows where your historical data is stored and can read from it.*

---

## 6. Navigating the Application

The application has four main sections, accessible from the sidebar on the left:

| Section | What You Do Here |
|---------|-----------------|
| **Setup Builder** | Create and manage your report templates — define columns, rows, and structure. |
| **Data Entry** | Enter the daily figures for each report row and column. |
| **Report Builder** | View the generated report, apply date filters, and export or print. |
| **User Guide** | Access this guide at any time from within the application. |

At the top right of the screen, you can switch the display language between **English** and **Nigeria English**.

---

## 7. Step 1 — Connecting Your Existing Database

This step only needs to be done once, or whenever you change to a different database file.

1. Go to **Settings** (⚙️ icon in the sidebar).
2. Click **"Open Legacy Database"** and browse to your `.accdb` file.
3. Click **Open**. The application will load the list of available tables and columns from your file.

Once connected, all the dropdown menus in the Setup Builder will automatically show the real tables and columns from your database.

---

## 8. Step 2 — Creating a Report Template

A template defines *what* your report will look like. You set this up once and reuse it.

1. Click **Setup Builder** in the sidebar.
2. Click **"+ New Report"** and enter a name for this report type (e.g., `Monthly Water Distribution Report`).
3. Set the **date range** for the reporting period using the date pickers or preset options (Today, Last 7 Days, This Month, etc.).

**Adding the rows (reporting items):**

4. Click **"Add Row"** and type the name of each item you are tracking (e.g., `Factory A`, `Factory B`, `Treatment Plant 1`). Add as many rows as needed.

**Adding the columns (in the order they should appear on your report):**

5. Click **"Add Column"** for each column your report requires. For each column, enter the column name and select the column type:

   | Column Type | When to use it |
   |-------------|----------------|
   | **Start Qty / Opening Balance** | The first column — the opening figure. Calculated automatically. |
   | **Add** | Any column that increases the total (production, intake, returns received). |
   | **Subtract** | Any column that reduces the total (sales dispatched, damaged goods). |
   | **Auto-Fetch from Database** | A column that reads and sums a value directly from your existing Access database. |
   | **Result / Closing Balance** | The final column — the closing figure. Calculated automatically. |

**Setting up the Auto-Fetch column (connecting to your existing database):**

When you select **Auto-Fetch from Database** as the column type, four dropdown menus will appear:

   - **Source Table** — Select the name of the table in your Access database that contains the records.
   - **Value to Sum** — Select the column that contains the quantity or amount you want to fetch.
   - **Date Column** — Select the column that contains the transaction date (so the software can filter by the selected reporting period).
   - **Item Column** — Select the column that contains the item or location name (so the software can match the correct row, e.g., `Factory A`).

   *These dropdowns will be pre-populated with the actual table and column names from your connected database.*

6. Once all rows and columns are added, click **Save**.

---

## 9. Step 3 — Entering Daily Data

1. Click **Data Entry** in the sidebar.
2. Select the **date** you are entering data for.
3. For each row (item) and each column (that is not auto-calculated), enter the figure for that day.
4. Click **Save**. The Ripple Engine will instantly recalculate all derived columns — opening balance, closing balance, and auto-fetched values.

*Auto-Fetch columns and calculated columns (Opening Balance, Closing Balance) do not need manual entry — they are filled in automatically.*

---

## 10. Step 4 — Viewing Your Report

1. Click **Report Builder** in the sidebar.
2. Select the report template from the dropdown menu.
3. Use the date range selectors or presets to choose the period you want to review.
4. Click **Preview Data**.

The report grid will display all rows and columns for the selected period, including a **TOTAL** row at the bottom summarising all figures.

---

## 11. Step 5 — Printing or Saving the Report as PDF

Once the report is displayed in the preview:

**To save as PDF:**
- Click **Export PDF**. A PDF file will be saved to your computer automatically. The file name will include the report name and the date range.

**To print directly:**
- Click **Print**. Your operating system print dialog will appear — select your printer and click Print. The report will be sent to your printer exactly as it appears on screen.

---

## 12. Understanding How Balances Are Calculated

The closing balance formula is straightforward:

> **Closing Balance = Opening Balance + (Sum of all Add columns) − (Sum of all Subtract columns) + (Auto-Fetched value)**

**Example:**

| Column | Value |
|--------|-------|
| Opening Balance | 500 units |
| Daily Production *(Add)* | + 200 units |
| Returns Received *(Add)* | + 50 units |
| Sales Dispatched *(Subtract)* | − 300 units |
| Legacy Sales Data *(Auto-Fetched)* | − 80 units |
| **Closing Balance** | **= 370 units** |

The Opening Balance for the next day is automatically set to the previous day's Closing Balance.

---

## 13. Frequently Asked Questions

**Will the software change or delete any data in my existing Access file?**
No. The software only reads from your existing database. It never modifies, adds to, or deletes from your original records.

**What if my database has different column names than expected?**
That is perfectly fine. When you set up the Auto-Fetch column, the dropdown menus will show you the actual column names from your own database. Simply select the correct ones.

**What if I cannot see my database table in the dropdown?**
Make sure your Access file is connected (see Step 1). Also ensure the file is not currently open in exclusive mode by another program such as Microsoft Access itself.

**Can I have multiple report templates?**
Yes. You can create as many report templates as needed — one for each type of report your business produces.

**What if I need to correct an entry I already saved?**
Go to **Data Entry**, select the date of the entry you need to correct, and update the values. The Ripple Engine will automatically recalculate all affected balances.

**Can I report on more than one database table?**
Currently, each Auto-Fetch column can be linked to one table. If you need to pull from multiple tables, add multiple Auto-Fetch columns, each mapped to the appropriate table and field.

**The Closing Balance does not look correct — what should I check?**
- Verify that you selected the correct column type (Add vs. Subtract) for each column.
- Confirm that the Auto-Fetch column is pointing to the correct table, quantity field, date field, and item field.
- Ensure the date range covers the period you intend.

---

## 14. Language Options

At the top right corner of every screen, you will find a language selector:

- **English** — Default language.
- **Nigeria** — Displays the interface and in-app guide in simplified Nigerian English.

Select your preferred language; the change takes effect immediately.

---

*This guide is accurate as of the current version of the Arvand Water Report Builder. For technical support or questions about the software, please contact your development team.*
