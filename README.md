# MECSC Cooperative – Member App (GitHub version)

The same app as the Apps Script link, with the same screens, design and mobile layout, hosted free on **GitHub Pages**.
It also adds a **Loan Calculator** (Loan › Calculator) that uses the straight (add-on) method:

| Term | Interest (whole term) | Example: ₱50,000 |
|---|---|---|
| 6 months | 7.5% | ₱3,750 interest · ₱8,958.33 / month |
| 12 months | 15% | ₱7,500 interest · ₱4,791.67 / month |
| 18 months | 22.5% | ₱11,250 interest · ₱3,402.78 / month |
| 24 months | 30% | ₱15,000 interest · ₱2,708.33 / month |

Formula: interest = amount × rate, then (amount + interest) ÷ months. The interest is charged once on the original amount, so it doesn't go down as the balance is paid.
To change the rates, edit `CALC_TERMS` in `index.html` (search for "LOAN CALCULATOR").

Demo logins (password **1234**): MEM-0001 Member · ADM-0001 Administrator · TRS-0001 Treasurer · CRC-0001 Credit Committee · MGR-0001 General Manager · PTN-0001 Partnerships · MBO-0001 Membership · LEG-0001 Legal.

---

## Two ways to run it

| | **Demo mode** (default) | **Live mode** (optional, Part 2) |
|---|---|---|
| Where data lives | In each phone or computer's browser | Your real "MECSC Cooperative DB" Google Sheet |
| Shared between people? | No. Everyone sees their own copy of the dummy data. | Yes, the same data as the Apps Script link. |
| Setup | Upload the files and turn on Pages | Also add `doPost.gs` to Apps Script and paste the link into `js/config.js` |

---

## Part 1 – Put the app on GitHub (about 10 minutes)

1. **Create a GitHub account.** Go to <https://github.com/signup> and sign up (free). Verify your email.
2. **Create a repository.** Click **+** (top right) › **New repository**.
   - Repository name: `mecsc-coop`
   - Choose **Public** (free GitHub Pages needs a public repository).
   - Leave "Add a README" **unticked**, then click **Create repository**.
3. **Upload the files.** Unzip `mecsc-coop.zip` on your computer.
   On the new repository page, click the link **"uploading an existing file"**.
   Open the unzipped `mecsc-coop` folder, select **everything inside it** (`index.html`, `README.md` and the folders `assets`, `js`, `apps-script`, `tools`) and drag it onto the GitHub page.
   Wait until every file is listed, then click **Commit changes**.
   *Check:* the repository's front page should show `index.html` at the top level, not inside a `mecsc-coop` folder.
4. **Turn on GitHub Pages.** In the repository, open **Settings** › **Pages** (left menu).
   Under **Build and deployment**: Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)** › **Save**.
5. **Open your app.** Wait 1–2 minutes, then refresh the Pages screen. It shows your link:
   `https://YOUR-USERNAME.github.io/mecsc-coop/`
   Open it and sign in with **MEM-0001 / 1234**.
6. **On your phone**, open the link in Chrome (Android) or Safari (iPhone), then choose **Add to Home Screen**. It opens like an app.

### Changing the app later
- **Small edit:** open the file on GitHub, click the **pencil** icon, edit, then **Commit changes**.
- **Replace a file:** **Add file › Upload files**, drop the new version (same name), **Commit changes**.
- Changes go live in about a minute. If you still see the old version, refresh with Ctrl+Shift+R (on a phone, close and reopen the tab).
- **Start the demo data over:** open your link with `?reset` at the end, e.g. `https://YOUR-USERNAME.github.io/mecsc-coop/?reset`.

---

## Part 2 (optional) – Live mode: use your real Google Sheet

This keeps your Apps Script and Google Sheet as the "server", and the GitHub page becomes another front door to the same data.

1. Open your Apps Script project (the one behind the current link).
2. Click **+** next to *Files* › **Script**, name it `doPost`, delete the sample code, paste in everything from `apps-script/doPost.gs`, then **Save**.
3. Click **Deploy › Manage deployments**. Click the **pencil** on your current web app deployment, then set:
   - Version: **New version**
   - Execute as: **Me**
   - Who has access: **Anyone**

   Click **Deploy**. Your `/exec` link stays the same.
4. On GitHub, open `js/config.js` › pencil, then put your link between the quotes:
   ```js
   apiUrl: 'https://script.google.com/macros/s/AKfycbyARp1u0LOEYgQ5zxatHWi_6khTmk64B57tmCecw0mguWzV1fN6oahwEWoLe9LBY5Nc4A/exec'
   ```
   **Commit changes.** After a minute the GitHub app reads and writes the same Google Sheet.

To switch back to demo mode, set `apiUrl: ''` again.
If your Google Workspace doesn't allow "Anyone" access, live mode can't work; use demo mode instead.

---

## What's in the folder

| Path | What it is |
|---|---|
| `index.html` | The app's screens, the same as Index.html plus the Loan Calculator |
| `assets/` | Logo and app icon |
| `js/config.js` | The one setting you might change (`apiUrl`) |
| `js/server.js` | Your `Code.gs`, made to run in the browser for demo mode (generated, don't edit) |
| `js/bridge.js` | Connects the screens to demo mode or live mode |
| `js/shop-images.js` | JARC Shop product photos |
| `apps-script/Code.gs` | Your server code (source for `js/server.js`), plus documentation for the calculator page |
| `apps-script/doPost.gs` | Only for live mode |
| `tools/` | Rebuilds `js/server.js` after `Code.gs` changes: `node tools/build-server.js` |

## Demo mode vs. the Apps Script version
- **Google Sheet / Google Doc buttons** show "created (opens in the deployed app)" because there is no Google account in demo mode. **CSV** downloads still work. Live mode creates real Sheets and Docs.
- **Become a member › Verify with my ID** matches on the typed name; the ID photo isn't read (that uses Google Drive OCR). Live mode reads the photo.
- **Emails** aren't sent; the one-time code is shown on screen (the same as the current demo setting).
- Never put real member data or passwords in `Code.gs`. The repository is public. In live mode, real data stays in your Google Sheet.
