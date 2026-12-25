# 🎄 Merry Christmas & Happy New Year ❤️

A generic Christmas card for everyone — fireworks pop up when the page opens, and the **Send Love ❤️** button bursts hearts (plus a bonus firework).

> May the magic of Christmas fill your heart with love, your home with peace, and your days with endless joy. Wishing you a beautiful Christmas and a wonderful New Year!

## Files

- `index.html` — the card page
- `images/christmas-tree.jpg` — Christmas tree & fireplace photo (web-optimised, location data removed)

## View locally

Open `index.html` in a browser, or run:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Put this on GitHub (new repository)

### Easiest: upload in the browser

1. On GitHub, create a **new repository** (e.g. `merry-christmas-for-everyone`)
2. Click **uploading an existing file** (or **Add file → Upload files**)
3. Upload `index.html` and `README.md`, then commit
4. Create the `images` folder: **Add file → Create new file**, name it `images/placeholder.txt`, type `folder`, commit
5. Go inside the `images` folder → **Add file → Upload files** → upload `christmas-tree.jpg` → commit
   *(the final path must be `images/christmas-tree.jpg`)*
6. Optional: delete `images/placeholder.txt`

### Or push with git

```bash
git init
git add .
git commit -m "Merry Christmas card for everyone"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

### Turn on the shareable link (GitHub Pages)

In the repo: **Settings → Pages → Deploy from a branch → `main` / (root) → Save**

Your card will be live at: `https://YOUR-USERNAME.github.io/YOUR-REPO/`

> ⚠️ Free GitHub Pages needs a **public** repository — anyone with the link can see it. If you'd rather keep it private, send the files directly instead of a Pages link.

## Edit the message

Open `index.html` and look for the `<p class="message-text">` block. The fireworks timing is in the `<script>` at the bottom (`burstTimes`).
