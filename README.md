# Rawayi — Stock Management System

Outward (job-work dispatch) and inward (receiving back into the warehouse) inventory, with remaining stock by size.

- **App:** a website hosted free on **GitHub Pages** (`index.html` + `config.js`)
- **Data:** saved in a **Google Sheet** through a Google Apps Script (`apps-script/Code.gs`). Tabs: **Outward**, **Inward**, **Stock** (auto-calculated), **Users**, **Log**.
  Download it as Excel any time from **File → Download → Microsoft Excel (.xlsx)**, or with the **Download Excel** button in the app.
- **Photos:** saved in a Google Drive folder called *Stock Management Photos*.

## Roles

| Role | Can do |
|---|---|
| **Admin** | Everything: add/edit users and roles, delete outward entries, open the Google Sheet |
| **Editor** | Create and edit outward entries, take inward inventory, undo an inward |
| **Viewer** | See stock, details and history, download Excel. Cannot change anything |

---

## Step 1: Create the Google Sheet backend (about 5 minutes)

1. Go to **sheets.google.com** and create a blank sheet. Name it **Rawayi Stock**.
2. In the sheet, open **Extensions → Apps Script**.
3. Delete everything in `Code.gs` and paste in the full contents of `apps-script/Code.gs`. Click **Save** (💾).
4. Next to the **Run** button, pick the function **`setup`** from the dropdown and click **Run**.
   Google asks for permission. Click **Review permissions**, choose your account, then **Advanced → Go to (project) → Allow**.
   The Sheet now has the tabs Outward, Inward, Stock, Users and Log, plus a first user:
   **username `admin`, password `ChangeMe@123`**. You'll be asked to change it at first sign-in.

## Step 2: Publish the backend as a web app

1. In Apps Script, click **Deploy → New deployment**.
2. Click the ⚙ gear next to *Select type* and choose **Web app**.
3. Set **Execute as: Me** and **Who has access: Anyone**. Click **Deploy**.
4. Copy the **Web app URL**. It ends in `/exec`.
5. Open `config.js` and paste the URL between the quotes:
   ```js
   window.STOCK_API_URL = "https://script.google.com/macros/s/AKfy...../exec";
   ```

> "Anyone" only means the app can reach the script. Every request still needs a signed-in user, and the role is checked on the server for every change.

## Step 3: Put the app on GitHub Pages

1. Sign in at **github.com** and click **New repository**. Name it `stock-management-system` and set it to **Public** (Pages is free on public repositories). Click **Create repository**.
2. Click **uploading an existing file** and drag in **`index.html`**, **`config.js`** and **`.nojekyll`**.
   You can also upload `README.md` and the `apps-script` folder for safe-keeping; they're not used by the website.
   Click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**. Click **Save**.
4. After about a minute, your app is live at
   **`https://<your-github-username>.github.io/stock-management-system/`**

The repository holds only the app's code. Your stock data, users and passwords stay in your Google Sheet.

## Step 4: First sign-in and users

1. Open the app and sign in as **admin / ChangeMe@123**. Set a new password.
2. Go to the **Users** tab, then **+ Add user**. Give each person a username, name, role and temporary password.
   They choose their own password the first time they sign in.
3. To change a role, deactivate someone or reset a password, click **Edit** on that user.

---

## Day-to-day

- **+ Outward entry:** photo and/or SKU, then bill no and vendor, then sizes (S–XXL) with their ratio, then consumption per piece plus fabric issued (or total pieces), which splits pieces by size, then the outward date.
- **Inward inventory:** pick the outward entry, enter the pieces received for each size, then save. Remaining stock drops straight away.
- **Stock:** remaining pieces for every lot and size, and how long each lot has been out.
- **History:** every movement and who made it. **Download Excel** exports Stock, Outward and Inward.

## Updating the backend later

If you change `Code.gs`, go to **Deploy → Manage deployments → ✏ Edit → Version: New version → Deploy**. The URL stays the same, so `config.js` doesn't need to change.

## Good to know

- Don't rename the tabs or header cells in the Sheet. Extra columns added at the far right are fine.
- Edit data through the app rather than typing into the Sheet, so the Stock tab and the checks stay correct.
- Sign-ins last 6 hours of inactivity. Five wrong passwords lock that username for 15 minutes.
- Design photos are shared as "anyone with the link can view" so the app can show them. If your Google Workspace blocks link sharing, photos will save but won't display.
