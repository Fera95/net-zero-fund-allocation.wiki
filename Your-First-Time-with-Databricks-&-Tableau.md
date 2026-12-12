# Getting Started: Databricks & Tableau (First-Timer Guide)

Step-by-step setup for someone who has never used either tool before. Databricks is needed from **Day 2**, Tableau from **Day 4** of the execution plan.

## Databricks (needed from Day 2)

1. **Sign up.** Go to the Databricks Free Edition signup page and choose email, Google, or Microsoft sign-in — no credit card required. A workspace is created for you automatically; there's nothing to configure.
2. **Find the workspace.** You land in a browser-based workspace. The left sidebar has **Workspace** (your files/notebooks), **Catalog** (your data), and **Compute**.
3. **Create your first notebook.** Click **New → Notebook**, and choose **Python** as the default language.
4. **Attach compute.** At the top of the notebook, click the compute dropdown and attach the **serverless** compute. Free Edition only offers serverless, so this is the only option — and it starts in seconds, with no cluster to configure.
5. **Upload your files.** Don't try to download URLs from inside a notebook — Free Edition restricts outbound internet. Instead:
   - Use **Catalog → + → Add data → Upload files to volume**, or
   - Drag files directly into the workspace file browser

   Then reference that path in your code.
6. **Run your first cell.**

   ```python
   print("hello")
   ```

   Press **Shift+Enter**. Once that works, you're ready to:
   - Read an uploaded CSV: `spark.read.csv(...)`
   - Write it out as Delta: `.write.format("delta").saveAsTable(...)`
7. **Watch the compute quota.** Free Edition pauses your compute once you hit the daily quota; it resumes the next day. If that happens mid-session, switch to writing/reviewing code — or move to a Tableau or documentation task — rather than waiting it out.

## Tableau (needed from Day 4)

1. **Sign up for Tableau Public.** Go to the Tableau Public site, select **Download the app**, fill in the short registration form, then select **Download the app** again on the form — that triggers the installer download.
2. **Install and open.** Run the installer, then open **Tableau Desktop Public Edition**. It will ask you to sign in with the account you just created.
3. **Connect to data.** On the start screen, under **Connect → To a File**, choose **Text file** (or **Excel**) and point it at your Gold-layer export (or the `.hyper` file, if you built one).
4. **Build your first sheet.** Tableau opens to a blank sheet with your fields listed on the left — **Dimensions** on top, **Measures** below.
   - Drag a dimension (e.g. local authority) to **Rows**
   - Drag a measure (e.g. priority score) to **Columns**

   A bar chart appears. This drag-and-drop pattern is how every later view gets built — no code involved.
5. **Add a map.** Drag a geographic field onto the canvas, or use **Show Me** (top right) and pick the map icon once a geographic + measure field are selected.
6. **Assemble the dashboard.** Use **Dashboard → New Dashboard**, then drag your finished sheets onto it as panels.
7. **Publish.**

   ```
   File → Save to Tableau Public As...
   ```

   This is a manual step — there's no API for it, just this menu action, which uploads the workbook and gives you a public link.

## If You're Running Behind

Cut in this order — each one protects the core answer (the four questions the recommendation must answer) at the expense of polish, not substance:

1. **Drop the optional extension dataset first.** It's explicitly extra credit in the brief — skipping it costs nothing structural.
2. **Simplify the dashboard to 2 views** (executive summary + map), and note the trend/comparison view as "future work" in the Written Summary rather than building it under time pressure.
3. **Shorten the Senior Addendum's trade-offs section to exactly 2** — the brief's minimum — rather than cutting architecture or QA content.

**Never cut:**
- The priority index itself
- The QC gate
- The AI-usage disclosure

These three are the parts most directly and explicitly scored.
