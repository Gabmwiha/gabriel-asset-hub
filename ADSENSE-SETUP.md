# AdSense for GitHub Pages — 3-step activation

## Step 1 — Get your publisher ID
AdSense → Account → Settings → Account information → **ca-pub-XXXXXXXXXXXXXXXX**

## Step 2 — Uncomment the script in docs/index.html
Replace every `CA-PUB-XXXXXXXXXXXXXXXX` placeholder with your real ID and
remove the `<!-- -->` comment wrappers around the AdSense script tag in the `<head>`.

## Step 3 — Create docs/ads.txt
Copy `docs/ads.txt.template` to `docs/ads.txt` and paste your real publisher ID.
Example: `google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0`

Then: repo **Settings → Pages** → main branch → `/docs` folder → Save.
Once the site is live at your GitHub Pages URL, go back to AdSense,
add that URL as a site, and tap **Request review**.
