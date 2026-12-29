# Genus Proximity Finder for iNaturalist (Browser Extension)

When you’re viewing an observation on **iNaturalist**, this extension adds a button that helps you quickly find **other nearby observations from the same genus** (or the closest taxonomic level available).

It’s handy for:
- Seeing what similar observations nearby have been identified as
- Checking if an ID suggestion makes sense in that area
- Exploring related species around an observation

---

## What you’ll see / what it does

On an iNaturalist observation page, the extension adds a green button:

**🔍 Find Nearby**

When you click it:
1. The extension looks at the observation’s identification (genus if possible).
2. It opens a **new iNaturalist search tab** showing other observations of that same group **within 10 km**.

If the observation is identified more finely than genus (species, subspecies, complex, section, subgenus, hybrid…), the search uses its genus. If it is only identified to a higher group (family/order/etc.), the search uses that group.

If the observation’s location is **obscured**, iNaturalist shows it at a random point near the real one, so the search widens to **32 km** and the panel tells you so.

Below the main button are three smaller buttons:
- **day** — Same as Find Nearby (including the wider radius for obscured locations), but only shows observations from the same day.
- **Obs** — Same genus within 32 km, filtered to the same month. The larger radius accounts for iNaturalist coordinate obscuration (~0.2° randomization), so obscured observations made at the same real location can still be found.
- **big** — Same genus within 1000 km.

The panel stays out of the way when you expand an observation photo: the enlarged photo covers it. You can also hide the panel with the **×** in its corner; it comes back when you reload the page.

---

## Before you start (important)

This extension is **not** installed from the Chrome Web Store or Firefox Add-ons store.  
That means you install it manually, one time.

You will need:
- A computer (Windows / Mac / Linux)
- Chrome (or a Chrome-based browser) **or** Firefox
- For Chrome, the extension folder on your computer (downloaded from GitHub or provided as a ZIP)

**Using Firefox?** Skip to Step 3. You only need the files from Step 1 for a temporary install.

---

## Step 1 — Get the extension files onto your computer

### Option A: Download as a ZIP (easiest)
1. Download the project as a ZIP file.
2. Unzip it (extract it) somewhere you can find again, like your Desktop.

✅ **You should end up with a folder** that contains a subfolder named:

`browser-extension`

---

## Step 2 — Install in Chrome (or Edge / Brave)

1. Open Chrome.
2. In the address bar, type:  
   `chrome://extensions`  
   and press **Enter**.
3. Turn on **Developer mode** (top-right switch).
4. Click **Load unpacked**.
5. Select the folder named **`browser-extension`**.

✅ **You should now see the extension appear in your extensions list.**  
If it worked, it will have a name and an “Enabled” toggle.

### If Chrome says it can’t load it
- Make sure you selected the **`browser-extension`** folder itself (not the parent folder).
- Make sure the folder contains a `manifest.json` file inside it.

---

## Step 3 — Install in Firefox

Firefox needs version **140 or newer**.

### Permanent install

1. Open the [latest release](https://github.com/AlanRockefeller/inat.nearbyobservations.py/releases/latest) in Firefox.
2. Under **Assets**, click the file ending in **`.xpi`**.
3. When Firefox asks, allow the site to install it and click **Add**.

✅ **You should see the extension listed at `about:addons`.** Mozilla has signed it, so it stays installed when Firefox restarts.

If Firefox downloads the file instead of installing it, go to `about:addons`, click the gear icon, choose **Install Add-on From File…**, and select the `.xpi`.

Firefox doesn't update this extension automatically. To get a newer version, install the `.xpi` from the latest release again.

### Temporary install (for trying out your own changes)

Firefox removes the extension when it restarts, so you'll need to load it again each time.

1. Get the extension files (Step 1).
2. In the address bar, type `about:debugging#/runtime/this-firefox` and press **Enter**.
3. Click **Load Temporary Add-on…**
4. Open the **`browser-extension`** folder and select the file named **`manifest.json`**.

---

## How to use it

1. Go to any iNaturalist observation page. Example:  
   https://www.inaturalist.org/observations/313200882
2. Look near the top of the page for a green button:  
   **🔍 Find Nearby**
3. Click it.
4. A new tab opens with a search for nearby observations of the same genus (or nearest taxon).

✅ If a new iNaturalist search tab opens, it’s working.

---

## Troubleshooting (quick fixes)

**I don’t see the green button**
- Refresh the iNaturalist page (Ctrl+R / Cmd+R)
- Make sure the extension is **enabled**
- Open an observation page on `https://www.inaturalist.org/observations/...` (it won’t appear on other sites)

**It installed, but nothing happens when I click**
- Check if your browser blocked popups from iNaturalist (allow popups for the site)
- Look for a message inside the green panel — problems such as an observation with no location are reported there
- Try a different observation page

---

## For developers

After changing anything in `browser-extension/`, run `./build-zip.sh` from the top of the project to rebuild `browser-extension.zip`.

---

—Alan Rockefeller  
December 28, 2026
