# Durban Dispatch & Invoicing Webspace

A self-contained, single-page web application for managing Durban product dispatches, scanning packing list photos or spreadsheets, categorising products, and generating clean, unbranded monthly invoices (`MM-01`, `MM-02`, ...).

## Deploy on GitHub Pages

1. Create a new repository on GitHub (public or private).
2. Upload the files in this folder (`index.html`, `README.md`, `.nojekyll`) to the root of the repository (or push via Git).
3. Open **Settings → Pages** in your repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select **main** and **/(root)**, then click **Save**.
5. After a minute, your webspace will be live at `https://<your-username>.github.io/<repo-name>/`.

## Local Usage

Open `index.html` directly in any modern browser. All invoice history, price updates, and learned confirmation rules are stored locally in your browser (with JSON backup/restore available in the **Invoice History** tab).
