# iron-code-privacy

This folder is a **standalone, publish-ready GitHub Pages site** whose
only purpose is to host the Iron Code privacy policy at a public URL
(required by Microsoft Partner Center).

It contains only:
- `index.html` — the privacy policy (no app source code here)
- `.nojekyll` — tells GitHub Pages to serve the file as-is

Publishing this does **not** expose your application source code.

---

GitHub account: **ironcodepeps**

## Publish steps

> The local git repository in this folder has already been
> initialized and committed for you (branch `main`, remote `origin`
> set to `https://github.com/ironcodepeps/iron-code-privacy.git`).
> You only need to do steps 1 and 2 below.

### 1. Create an empty public repository
On GitHub (signed in as **ironcodepeps**): **New repository**
- Repository name: `iron-code-privacy`  (must match exactly)
- Visibility: **Public**
- Do **not** add a README, .gitignore, or license (keep it empty)
- Click **Create repository**

### 2. Push (run from inside this folder)

```
cd "C:\Users\KyleBeck\PeptideApp-Desktop\gh-pages-privacy"
git push -u origin main
```

When prompted to sign in, use the browser/credential prompt (or a
Personal Access Token as the password).

### 3. Enable GitHub Pages
In the repo: **Settings → Pages**
- **Source:** Deploy from a branch
- **Branch:** `main`  •  **Folder:** `/ (root)`
- **Save**

Wait ~1–2 minutes for the first build.

### 4. Your public privacy policy URL

```
https://ironcodepeps.github.io/iron-code-privacy/
```

Use this URL:
- In **Partner Center** → your app → Properties / Store listing →
  **Privacy policy URL**
- Optionally linked from the app's disclaimer screen later

---

## Updating later

If `PRIVACY.md` / `privacy.html` change in the main project, copy the
updated `privacy.html` over `index.html` here, then:

```
git add index.html
git commit -m "Update privacy policy"
git push
```

GitHub Pages redeploys automatically within a minute or two.
