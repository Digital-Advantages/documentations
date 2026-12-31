# BridgePOS — Complete End-to-End User & Testing Guide

This is a **complete click-by-click guide** to using BridgePOS from scratch — starting from signing up a business on the website, setting up and managing everything from the **Super Admin** panel, creating all staff roles, and testing every business feature with copy-paste data and exact expected results (`Verify`).

- **Website URL:** `http://qxueguhc5hlicwc1fbz9x8b3.57.129.141.134.sslip.io` (or your live BridgePOS URL)
- **Super Admin Login:** `superadmin` (or `superadmin@bridgepos.com`) | Password: `SuperAdmin@2026`

---

## Step 1: Open the Website, Sign Up a Business & Log In

### 1.1 Explore the Homepage (`http://qxueguhc5hlicwc1fbz9x8b3.57.129.141.134.sslip.io`)
1. Open `http://qxueguhc5hlicwc1fbz9x8b3.57.129.141.134.sslip.io` in your browser.
2. Check the top bar: **`Product tour`**, **`Features`**, **`Industries`** (all 6 business models), **`Pricing`**, **`FAQ`**, plus **Language Switcher**, **Font Size (`A-`/`A+`)**, and **Light / Dark Theme** (verify the logo swaps cleanly between `logo.png` and `logo-light.webp` with a subtle header border).

### 1.2 How a Trader Signs Up a New Business (`/#signup`)
1. Click **`Start free trial`** on the homepage → opens `/#signup`.
2. Fill in these exact details and click **`Create Account`**:
   - **Business name:** `Golden Crust Bakery`
   - **Business type:** `Bakery`
   - **Plan:** `Trial`
   - **Your name:** `Elena Rossi`
   - **Email:** `bakery@test.com`
   - **Password:** `Pass@12345`
   - **Confirm password:** `Pass@12345`
3. **Verify:** You are signed into `Golden Crust Bakery`'s own isolated workspace, with every dashboard metric starting cleanly at **`0`**.
4. *(Note: On `/#login`, users can sign in with **Username**, **Email**, or **Phone**, use **Forgot Password**, enter a **2FA OTP**, **Accept an Invite**, or submit a **Staff Access Request**.)*

---

## Step 2: Super Admin Setup & Managing All Businesses

Open a fresh tab (or sign out), go to `http://qxueguhc5hlicwc1fbz9x8b3.57.129.141.134.sslip.io/#login`, and sign in with **`superadmin`** / **`SuperAdmin@2026`**.

### 2.1 Platform Setup (7 Dedicated Super Admin Sidebar Pages)
In the left sidebar under **Platform**, every management area now has its own dedicated page:
1. **`Platform`** *(Executive Overview)*: View all 8 KPI cards (`Total businesses`, `Active`, `Pending approval`, `Suspended / closed`, `MRR`, `Collected revenue`, `Due invoices`, `Users / products`), **`Needs your attention`** (one-click Approve + due invoices), the **6 Business Types** breakdown chart, **Top businesses**, and **System status**.
2. **`Plans & Billing`**: View/edit subscription plan cards (`Trial`, `Basic`, `Pro`, `Enterprise`) or click **`+ New plan`**, and manage **Platform invoices** (`All` / `Due` / `Paid`, **`Mark paid`**).
3. **`Announcements`**: Click **`+ New announcement`**, enter Title `Welcome to BridgePOS`, Message `Platform systems are live.` → **`Save`** (live broadcasts to all tenants' notification bells; toggle **`Hide / Publish`** anytime).
4. **`System Health`**: View live DB health, query latency, uptime, memory, **`Require Super Admin approval for new signups`** toggle (turn ON to test `Pending → Approve`), **`Maintenance mode banner`**, Outbox preview, and Recent errors.
5. **`All Users`** & **`Activity`**: Manage every account across all businesses (reset password / block / unblock) and inspect the full Audit Trail (with Before/After JSON diffs) and Notification Outbox.

### 2.2 How Super Admin Creates All Remaining Business Types Manually
1. In the left sidebar, click **`Businesses`** → click **`+ New business`** (top right).
2. Create the remaining **5 business types** (together with `Golden Crust Bakery` from Step 1.2, all **6 business types** are covered):

| # | Business Name | Type | Plan | Owner Name | Owner Email | Owner Password |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `Golden Crust Bakery` *(created in Step 1.2)* | `Bakery` | `Trial` | `Elena Rossi` | `bakery@test.com` | `Pass@12345` |
| **2** | `Metro Fresh Market` | `Retail` | `Pro` | `Alex Morgan` | `retail@test.com` | `Pass@12345` |
| **3** | `Apex Trade Wholesale` | `Wholesale` | `Pro` | `Marcus Reid` | `whole@test.com` | `Pass@12345` |
| **4** | `Harbor Bistro` | `Restaurant` | `Pro` | `Sophia Reed` | `rest@test.com` | `Pass@12345` |
| **5** | `Sunrise Cafe & Market` | `Bakery & Retail` | `Pro` | `Olivia Grant` | `hybrid@test.com` | `Pass@12345` |
| **6** | `PureFlow Water Co.` | `Water Plant` | `Pro` | `David Brooks` | `water@test.com` | `Pass@12345` |

3. **Verify:** All **6 businesses** appear in the list as `Active`, one for each business type in the platform.

### 2.3 Super Admin Management Controls (For Any Business)
In the left sidebar, click **`Businesses`** — use the status filter tabs (`All`, `Active`, `Trial`, `Pending`, `Suspended`, `Closed`) or the business-type dropdown, then click **`Manage`** (or **`Open`**) on any row:
- **Edit details:** Update Business name, Business type, or Plan and click **`Save changes`**.
- **Approve:** Approve any `Pending` self-signup.
- **Suspend / Activate:** Temporarily block or restore access for all users of that business.
- **Modules:** Turn optional modules (`Production`, `Kitchen`, `Loyalty`, `Multi-branch`, etc.) ON or OFF per business.
- **Close business:** Permanently deactivate a closed business.
- **Open workspace (`Super Admin Support Mode`):** Click **`Open`** to enter the business's workspace — an amber **`SUPER ADMIN SUPPORT MODE`** banner shows the active business name, type, and plan with a prominent **`← Exit Business · Back to Super Admin`** button (plus a quick **`← Exit to Super Admin`** button at the bottom of the sidebar).

---

## Section 3: Business Onboarding & Setup (Owner Workflow)

Sign in as the Owner of **`Metro Fresh Market`**:
- **Email:** `retail@test.com` | **Password:** `Pass@12345`

In the left sidebar under **Business Admin**, click **`Settings`**. Notice the **6 tabs** at the top right: `Profile & Tax` | `Loyalty & Approvals` | `Branches & Units` | `Opening Balances` | `Hardware & Backups` | `Subscription & Invoices`.

### 3.1 Tab 1: `Settings` → **`Profile & Tax`**
Set these exact fields and click **`Save`**:
- **Currency code:** `USD`
- **Tax rate %:** `10`
- **Prices include tax:** **Unticked (OFF)** *(means 10% tax is added on top of the item price so you can easily verify the math)*
- **Costing method:** `FIFO` *(you can also choose `Weighted average` or `LIFO`)*
- **Allow selling below zero stock:** **Unticked (OFF)** *(means cashiers cannot sell an item if stock is 0)*
- **Receipt footer:** `Thank you for shopping at Metro Fresh Market!`

### 3.2 Tab 2: `Settings` → **`Loyalty & Approvals`**
Click the **`Loyalty & Approvals`** tab, set these fields, and click **`Save`**:
- **Loyalty reward %:** `2`
- **Minimum spend to qualify:** `1000`
- **Settlement mode:** `Voucher`
- **Include credit sales in loyalty:** **Unticked (OFF)** *(means only fully paid sales earn loyalty rewards)*
- *(Optional: under **Approval Limits**, you can set a limit if you want large purchases or adjustments to require Manager/Owner approval.)*

### 3.3 Tab 3: `Settings` → **`Branches & Units`**
Click the **`Branches & Units`** tab:
1. Under **Locations**, click **`+ New location`**:
   - **Location name:** `Central Warehouse` | **Type:** `Warehouse` | **Active:** `Ticked (ON)` → click **`Save`**.
2. Under **Units**, click **`+ New unit`**:
   - **Short code:** `ctn` | **Full name:** `Carton` → **`Save`**.
   - Click **`+ New unit`** again → **Short code:** `pc` | **Full name:** `Piece` → **`Save`**.
3. Under **Unit conversions**, click **`+ New conversion`**:
   - **From unit:** `ctn` | **To unit:** `pc` | **Factor:** `12` *(1 Carton = 12 Pieces)* → **`Save`**.

*(Note: Tab 4 **`Opening Balances`** is for entering existing cash/stock/balances when migrating a live shop — skip it here so every figure starts cleanly from `0`. Tab 5 **`Hardware & Backups`** has your **`Download backup`** button, and Tab 6 **`Subscription & Invoices`** shows your current plan and invoices.)*

---

## Section 4: Users, Roles & Role-Specific Dashboards

Still signed in as **Owner (`retail@test.com`)**, click **`Users`** in the left sidebar (under **Business Admin**). Notice the **5 tabs** at the top right: `Team` | `Requests` | `Invites` | `Roles & Permissions` | `Audit Log`.

### 4.1 Tab: `Users` → **`Team`** (Create Staff Accounts)
Click **`+ New user`** and create these 5 team members (keep **Active** ticked ON for each):

| Name | Username (3+ characters) | Email | Base role | Temporary password (10+ characters) |
| :--- | :--- | :--- | :--- | :--- |
| `Sarah Chen` | `mgr` | `mgr@test.com` | `Manager` | `Pass@12345` |
| `Daniel Park` | `acc` | `acc@test.com` | `Accountant` | `Pass@12345` |
| `Lucas Meyer` | `stock` | `stock@test.com` | `Storekeeper` | `Pass@12345` |
| `Claire Martin` | `prod` | `prod@test.com` | `Production` | `Pass@12345` |
| `Chloe Bennett` | `cash` | `cash@test.com` | `Cashier` | `Pass@12345` |

### 4.2 Tab: `Users` → **`Roles & Permissions`** (Create a Custom Role)
1. Click the **`Roles & Permissions`** tab → click **`+ New role`**:
   - **Name:** `Sales Auditor`
   - **Permissions:** Tick `view` only on `sales` and `customers` → click **`Save`**.
2. Switch back to the **`Team`** tab → click **`+ New user`** → create `Ryan Scott` (`audit`, `audit@test.com`, Role: `Sales Auditor (Custom · cashier)`, Password: `Pass@12345`).

### 4.3 Test First-Time Login, Password Change & Every Role's Dashboard
Open an Incognito window and sign in as each role:
1. **Cashier (`cash` / `Pass@12345`):**
   - Prompts for a new password (`Pass@12346`) on first login → lands directly on **Point of Sale**.
   - **Security Verify:** Check `Products`, `Point of Sale`, and `Sales` — **zero cost, COGS, margin, profit, or stock valuation figures are visible**.
2. **Storekeeper (`stock`):** Sees **Stock Dashboard** (`Inventory`, `Products`, `Purchases`). No `Point of Sale` or `Accounting`.
3. **Accountant (`acc`):** Sees **Financial Dashboard** (`Expenses`, `Payroll`, `Accounting`, `Reports`). No `Point of Sale` or `Users`.
4. **Manager (`mgr`):** Sees **Operational Dashboard**, `Approvals`, `Sales`, `Inventory`, `Reports`. No `Users` or `Settings`.
5. **Custom Role (`audit`):** Sees only `Sales` and `Customers` in read-only mode.
6. **Tab: `Users` → `Audit Log`:** Back in `Owner`'s **`Users`** page, click the **`Audit Log`** tab to verify every user and role change is recorded.

---

## Section 5: End-to-End Business Feature Testing (With Exact Field Labels & Calculations)

### 5A. Retail — Type 1 Finished Products (`Metro Fresh Market`)

Stay signed in as **Owner (`retail@test.com` / `Pass@12345`)**.

#### Step 1 — Create Category (`Categories` → `+ New category`)
- **Name:** `Beverages`
- **Counts towards loyalty:** `Ticked (ON)`
- Click **`Save`**.

#### Step 2 — Create Finished Product (`Products` → `+ New product`)
- **Product name:** `Spring Water 500ml`
- **Type:** `Finished (resold as is)`
- **Category:** `Beverages`
- **Stock unit:** `pc`
- **Retail price:** `30`
- **Wholesale price:** `28`
- **Barcode:** `890123456`
- **Low-stock alert level:** `60`
- Click **`Save`**.

#### Step 3 — Create Supplier (`Suppliers` → `+ New supplier`)
- **Name:** `Global Beverage Supply`
- **Phone:** `+1-555-0101`
- Click **`Save`**.

#### Step 4 — Purchase #1 with Inbound Freight (`Purchases` → `+ New purchase`)
- **Supplier:** `Global Beverage Supply`
- **Destination branch / warehouse:** `Main Branch`
- Product line:
  - **Choose product…:** `Spring Water 500ml (pc)`
  - **Qty:** `100`
  - **Unit price:** `20`
- **MULTI-HEAD LANDED COSTS** section:
  - **Cost head:** `Freight`
  - **Amount:** `200`
  - **Split:** `By Value`
- **Default cost spread basis:** `Value`
- **Paid to supplier now:** `1000`
- Click the green **`Receive goods now`** button at the bottom right.
- **Verify:**
  - Goods Total = **`2,000`**
  - Landed charges = **`200`** → Landed total = **`2,200`** → **Landed Unit Cost = `22.00`**
  - Stock = **`100`** | Stock Value = **`2,200`**
  - Supplier Payable = **`1,000`**

#### Step 5 — Purchase #2 at New Cost (`Purchases` → `+ New purchase`)
- **Supplier:** `Global Beverage Supply`
- **Destination branch / warehouse:** `Main Branch`
- Product line:
  - **Choose product…:** `Spring Water 500ml (pc)`
  - **Qty:** `100`
  - **Unit price:** `25`
- **MULTI-HEAD LANDED COSTS** section: set **Amount** to `0` (or click `×` to remove)
- **Paid to supplier now:** `2500`
- Click **`Receive goods now`**.
- **Verify on `Dashboard` (what each stat means):**
  - **Stock value = `4,700`** → Purchase #1 landed cost (`2,200`) + Purchase #2 (`2,500`) = **`4,700`** (`200` units total)
  - **You owe suppliers = `1,000`** → Purchase #1 goods (`2,000`) minus paid now (`1,000`) = **`1,000`** owed to `Global Beverage Supply` (Purchase #2 was paid in full)
  - **Cash & bank = `-3,700`** → Starting cash was `0`, and you paid out `1,000` (Supplier #1) + `200` (Freight) + `2,500` (Supplier #2) = **`3,700`** cash. *(If you enter `Opening Cash: 10000` under `Settings → Opening Balances`, this stays positive at `+6,300`; once sales start, cash turns positive immediately.)*

#### Step 6 — Inter-Branch Stock Transfer (`Inventory` → `Transfers` tab → `+ New transfer`)
- **From location:** `Main Branch`
- **To location:** `Central Warehouse`
- **Choose product…:** `Spring Water 500ml`
- **Qty:** `20`
- **Dispatch immediately:** `Ticked (ON)` → click **`Save`**
- Click **`Receive`** on the transfer row to complete receiving at `Central Warehouse`.

#### Step 7 — POS Checkout, FIFO COGS & Real-Time Low-Stock Alert
1. **`Customers` → `+ New customer`:**
   - **Name:** `Liam Walker`
   - **Type:** `retail`
   - **Credit limit (0 = none):** `5000`
   - Click **`Save`**.
2. **`Point of Sale`:**
   - Click **`Open Cash Session`** → **Opening float:** `500`
   - **Customer:** `Liam Walker`
   - **Product:** `Spring Water 500ml` → **Qty:** `150`
   - **Payment method:** `Cash` (or test `Split`)
   - Click the green **`Pay now · 4,950`** button.
3. **Verify:**
   - Subtotal = **`4,500`**
   - Tax (`10%`) = **`450`**
   - **Invoice Total = `4,950`**
   - **COGS (FIFO):** `(100 × 22) + (50 × 25)` = **`3,450`**
   - **Gross Profit = `1,050`**
   - **Closing Stock = `50`** | **Closing Stock Value = `1,250`**
   - Preview both **Thermal Receipt (76mm)** and **A4 Invoice**.
   - **Real-Time Notification:** Stock dropped to `50` (below **Low-stock alert level** `60`) — the header bell increments live without refresh. Click the alert (or **Mark all read**) and verify the badge drops to **`0`**.

#### Step 8 — Credit Sale, Customer Ledger & Payment Collection
1. **`Customers` → `+ New customer`:**
   - **Name:** `Summit Retail Group`
   - **Type:** `wholesale`
   - **Credit limit (0 = none):** `5000`
   - Click **`Save`**.
2. **`Point of Sale`:**
   - **Customer:** `Summit Retail Group`
   - **Product:** `Spring Water 500ml` → **Qty:** `20` (Wholesale price: **`28`**)
   - **Payment method:** `Credit`
   - **Paid:** `200`
   - Click **`Pay now`**.
3. **Verify:**
   - Subtotal = **`560`** | Tax (`10%`) = **`56`** | **Total = `616`**
   - Customer Receivable (`Customers owe you`) = **`416`**
4. In **`Customers`**, click **`Receive`** next to `Summit Retail Group`:
   - **Amount:** `116`
   - **Method:** `Cash`
   - Click **`Save`** → Updated Receivable = **`300`**. Click **`Ledger`** to view the running statement and ageing buckets.

#### Step 9 — Loyalty Rewards & Voucher Redemption (`Loyalty` page)
1. Confirm **`From`** and **`To`** cover today's date → the **`Preview`** table automatically shows:
   - **Verify:** `Liam Walker` qualifying paid sales = **`4,500`** → **Reward (`2%`) = `90.00`** (`Summit Retail Group`'s unpaid credit sale is excluded).
2. Click **`Approve & issue vouchers`** (top right) and copy the voucher code (`BP...`).
3. In **`Point of Sale`**, select `Liam Walker`, add `5` pcs (`165`), enter the code in **`Voucher code`**:
   - **Verify:** Voucher deducts **`90`**, net cash due = **`75`**.

---

### 5B. Bakery — Type 2 Processed Products (`Golden Crust Bakery`)

Sign in as **`Golden Crust Bakery`** (`bakery@test.com` / `Pass@12345`) → go to **`Settings` → `Profile & Tax`** tab → set **`Tax rate % = 0`** → **`Save`**.

#### Step 1 — Create 3 Raw Materials (`Products` → `+ New product`)
For each item, set **Type:** `Raw material` and **Stock unit:** `kg`:
- **Product name:** `Flour` | **Retail price:** `0` | **Wholesale price:** `0` | **Low-stock alert level:** `0`
- **Product name:** `Sugar` | **Retail price:** `0` | **Wholesale price:** `0` | **Low-stock alert level:** `0`
- **Product name:** `Yeast` | **Retail price:** `0` | **Wholesale price:** `0` | **Low-stock alert level:** `0`

#### Step 2 — Create Processed Product (`Products` → `+ New product`)
- **Product name:** `Artisan Sourdough Loaf`
- **Type:** `Processed (made from a recipe)`
- **Stock unit:** `pc`
- **Retail price:** `20`
- **Wholesale price:** `18`
- **Low-stock alert level:** `10`
- Click **`Save`**.

#### Step 3 — Purchase Raw Materials (`Suppliers` → `Millhouse Foods` → `Purchases` → `+ New purchase`)
- **Paid to supplier now:** `2310` → click **`Receive goods now`**.
- Add lines:
  - `Flour` — Qty `100`, Unit cost `15` (`1,500`)
  - `Sugar` — Qty `20`, Unit cost `18` (`360`)
  - `Yeast` — Qty `5`, Unit cost `90` (`450`)
- **Verify:** Total Raw Material Stock Value = **`2,310`**.

#### Step 4 — Create Recipe (`Production` → `Recipes & BOM` tab → `+ New recipe`)
- **Product made:** `Artisan Sourdough Loaf`
- **Quantity it makes:** `100`
- **Ingredient / Sub-assembly 1:** `Flour` → **Quantity:** `40`
- **Ingredient / Sub-assembly 2:** `Sugar` → **Quantity:** `3`
- **Ingredient / Sub-assembly 3:** `Yeast` → **Quantity:** `0.5`
- Click **`Save`** → **Verify:** Material Cost = **`699`**.

#### Step 5 — Run Production Batch (`Production` → `Recipes & BOM` tab → click `Produce` on `Artisan Sourdough Loaf`)
- **Planned quantity:** `100`
- **Good output:** `95`
- **Direct labour:** `120`
- **Fuel / power:** `80`
- **Packaging:** `51`
- Click **`Save`**.
- **Verify:**
  - Total Batch Cost = `699 + 120 + 80 + 51` = **`950`**
  - **Unit Cost = `950 ÷ 95` = `10.00`**
  - Raw Stock reduced to: `Flour: 60`, `Sugar: 17`, `Yeast: 4.5`
  - Finished Stock (`Artisan Sourdough Loaf`) = **`95`** (Value = **`950`**)

---

### 5C. Water Plant — Arvand Water Cost-Building & Net Profit (`PureFlow Water Co.`)

Sign in as **`PureFlow Water Co.`** (`water@test.com` / `Pass@12345`) → **`Settings` → `Profile & Tax`** → set **`Tax rate % = 0`** → **`Save`**.

1. **`Products` → `+ New product` (Raw Material):**
   - **Product name:** `Empty Bottle`
   - **Type:** `Raw material`
   - **Stock unit:** `pc`
   - **Retail price:** `0` | **Wholesale price:** `0` | **Low-stock alert level:** `0`
2. **`Purchases` → `+ New purchase`:**
   - Supplier: `Pack Co` | `Empty Bottle` — Qty `1000`, Unit price `1`, **Paid to supplier now:** `1000` → click **`Receive goods now`**.
3. **`Products` → `+ New product` (Processed):**
   - **Product name:** `Pure Water 1L`
   - **Type:** `Processed (made from a recipe)`
   - **Stock unit:** `pc`
   - **Retail price:** `5` | **Wholesale price:** `4` | **Low-stock alert level:** `50`
4. **`Production` → `Recipes & BOM` → `+ New recipe`:**
   - **Product made:** `Pure Water 1L`
   - **Quantity it makes:** `500`
   - **Ingredient / Sub-assembly 1:** `Empty Bottle` → **Quantity:** `500`
5. **Click `Produce` to run Batch:**
   - **Planned quantity:** `500`
   - **Good output:** `500`
   - **Direct labour:** `300`
   - **Fuel / power:** `200`
   - **Packaging:** `0`
   - **Verify:** Total Batch Cost = **`1,000`** → **Unit Cost = `2.00`**.
6. **`Point of Sale`:**
   - Sell `Pure Water 1L` — **Qty:** `400` @ `5` (`Cash`) → **Sales = `2,000`**, **COGS = `800`**, **Gross Profit = `1,200`**.
7. **`Expenses` → `+ New expense` (add 4 expenses):**
   - **Category:** `Salary` → **Amount:** `400`
   - **Category:** `Power` → **Amount:** `150`
   - **Category:** `Transport` → **Amount:** `100`
   - **Category:** `Miscellaneous` → **Amount:** `50`
8. **Verify Financial Statements (`Reports`):**
   - **Profit & Loss:** Net Sales **`2,000`** − COGS **`800`** = Gross Profit **`1,200`** − Expenses **`700`** = **Net Profit `500`**
   - **Trial Balance:** Net Balance = **`0.00`**
   - **Balance Sheet & Stock Valuation:** `Inventory` = **`700`**

---

### 5D. Restaurant Mode — Made-to-Order & Live KOT (`Harbor Bistro`)

Sign in as **`Harbor Bistro`** (`rest@test.com` / `Pass@12345`) → **`Settings` → `Profile & Tax`** → set **`Tax rate % = 0`** → **`Save`**.

1. Create 3 `Raw material` products (`Stock unit: pc`) and purchase them into stock:
   - `Brioche Bun` — Qty `50`, Unit cost `2`
   - `Chicken Fillet` — Qty `50`, Unit cost `8`
   - `Cheddar Slice` — Qty `50`, Unit cost `3`
2. **`Products` → `+ New product` (Menu Item):**
   - **Product name:** `Grilled Chicken Burger`
   - **Type:** `Processed (made from a recipe)`
   - **Stock unit:** `pc`
   - **Retail price:** `30`
   - **Made to order (restaurant):** `Ticked (ON)`
3. **`Production` → `Recipes & BOM` → `+ New recipe`:**
   - **Product made:** `Grilled Chicken Burger`
   - **Quantity it makes:** `1`
   - Ingredients: `Brioche Bun = 1`, `Chicken Fillet = 1`, `Cheddar Slice = 1` (Material Cost = **`13`**)
4. **`Point of Sale`:**
   - Sell `Grilled Chicken Burger` — **Qty:** `2` (Modifier: `Extra Cheese`)
   - **Verify:**
     - Total = **`60`** | COGS = **`26`** | Gross Profit = **`34`**
     - All 3 raw materials drop to **`48`** automatically
     - Open **`Kitchen`** → advance live **KOT** through `Pending → Preparing → Ready → Served`

---

### 5E. Wholesale — Bulk Units, Credit Limit & Quotations (`Apex Trade Wholesale`)

Sign in as **`Apex Trade Wholesale`** (`whole@test.com` / `Pass@12345`) → **`Settings` → `Profile & Tax`** → set **`Tax rate % = 0`** → **`Save`**.

1. **`Settings` → `Branches & Units`:** Add conversion `ctn` → `pc` (`Factor: 12`).
2. **`Products` → `+ New product`:**
   - **Product name:** `Olive Oil 1L`
   - **Type:** `Finished (resold as is)`
   - **Stock unit:** `pc`
   - **Retail price:** `15`
   - **Wholesale price:** `12`
   - **Low-stock alert level:** `20`
3. **`Purchases` → `+ New purchase`:** Supplier `Mediterranean Imports` → `Olive Oil 1L` Qty `120`, Unit price `8`, **Paid to supplier now:** `960` → click **`Receive goods now`**.
4. **`Customers` → `+ New customer`:**
   - **Name:** `Northstar Grocers`
   - **Type:** `wholesale`
   - **Credit limit (0 = none):** `1000`
5. **`Point of Sale` → `Quote` → `Quotations` → `Load to till` → `Pay now`:**
   - **Customer:** `Northstar Grocers` | **Qty:** `50` @ Wholesale `12` (`600`) | **Method:** `Credit` | **Paid:** `200`
   - **Verify:** Total **`600`**, COGS **`400`**, Gross Profit **`200`**, Receivable **`400`**, Remaining Stock **`70`**.
   - Attempting a second credit sale of `700` (`400 + 700 = 1,100 > 1,000`) is blocked by the credit limit.

---

### 5F. Hybrid (`Bakery & Retail`) — Type 1 + Type 2 on One Invoice (`Sunrise Cafe & Market`)

Sign in as **`Sunrise Cafe & Market`** (`hybrid@test.com` / `Pass@12345`) → **`Settings` → `Profile & Tax`** → set **`Tax rate % = 0`** → **`Save`**.

1. **Type 1 Finished:**
   - `Categories`: `Cold Drinks`
   - `Products`: `Orange Juice 330ml` | Type: `Finished (resold as is)` | Category: `Cold Drinks` | Stock unit: `pc` | Retail price: `6`
   - `Purchases`: Qty `50`, Unit price `3`, **Paid to supplier now:** `150` → click **`Receive goods now`**
2. **Type 2 Processed:**
   - `Categories`: `Fresh Bakery`
   - `Products` (Raw): `Butter Dough` | Type: `Raw material` | Stock unit: `kg` → Purchase `20 kg @ 10` (`200`, **Paid to supplier now:** `200` → click **`Receive goods now`**)
   - `Products` (Processed): `Butter Croissant` | Type: `Processed (made from a recipe)` | Category: `Fresh Bakery` | Stock unit: `pc` | Retail price: `5`
   - `Production → Recipes & BOM`: **Product made:** `Butter Croissant`, **Quantity it makes:** `20`, `Butter Dough = 2`
   - `Produce` Batch: **Planned quantity:** `20`, **Good output:** `20`, **Direct labour:** `20`, **Fuel / power:** `0` → **Unit Cost = `2.00`**
3. **`Point of Sale` (Both items on 1 invoice):**
   - `Orange Juice 330ml` — **Qty:** `10` (`60`) + `Butter Croissant` — **Qty:** `10` (`50`) (`Cash`)
   - **Verify:** Total **`110`**, COGS **`50`** (`30 + 20`), Gross Profit **`60`**.
   - Open **`Reports → Categories`**: `Cold Drinks` (Profit **`30`**) and `Fresh Bakery` (Profit **`30`**) are tracked separately.

---

## Section 6: Enterprise Features & Final Verification Checklist

- [ ] **Strict Multi-Tenant Isolation:** Confirm `Metro Fresh Market` cannot see any products, sales, customers, or reports from `Golden Crust Bakery`, `PureFlow Water Co.`, or `Harbor Bistro`.
- [ ] **Accounting Controls (`Accounting`):** Post a manual journal entry (e.g., Cash → Bank transfer), review Bank Reconciliation, and lock today's date under **Period Close** to confirm locked dates cannot be edited.
- [ ] **Offline POS:** Switch browser Network to `Offline`, complete a cash sale in POS (stored in IndexedDB queue), switch back `Online`, and verify it syncs cleanly with zero duplicates.
- [ ] **Close Cash Session:** Close the till in `Point of Sale` and verify expected vs counted cash variance.
- [ ] **Full Tenant Backup:** Go to **`Settings` → `Hardware & Backups`** tab → click **`Download backup`** and verify a complete JSON export downloads.
- [ ] **Multi-Language & Theme Polish:** Verify Light/Dark themes, subtle header border, dark-green sidebar, logo swap, and RTL language layout.
