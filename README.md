# Mabel Portfolio

A simple single-page portfolio built from my CV.

## Live site (recommended)

Publish this repository as a normal website using **GitHub Pages**:

1. Go to **GitHub repo → Settings → Pages**
2. **Source**: Deploy from a branch
3. **Branch**: `main`
4. **Folder**: `/ (root)`
5. Save and wait ~1–3 minutes

Your site URL will be:

- `https://mabelsitumorang.github.io/Mabel-Portofolio/`

## Custom domain (so it’s not a “github.io” link)

If you want a link like `https://mabelsitumorang.com` or `https://portfolio.mabelsitumorang.com`, you need a domain and DNS.

1. Buy a domain (any registrar).
2. In **GitHub repo → Settings → Pages**, set **Custom domain** (example: `portfolio.yourdomain.com`).
3. Update your domain DNS:

### Option A: Subdomain (recommended)

For `portfolio.yourdomain.com` add a **CNAME** record:

- Name/Host: `portfolio`
- Type: `CNAME`
- Value: `mabelsitumorang.github.io`

### Option B: Apex/root domain

For `yourdomain.com` add **A** records to GitHub Pages:

- `185.199.108.153`
- `185.199.109.153`
- `185.199.110.153`
- `185.199.111.153`

Then (optional but recommended) add a **CNAME** record:

- Name/Host: `www`
- Type: `CNAME`
- Value: `yourdomain.com`

Finally, in GitHub Pages settings, enable **Enforce HTTPS** once it becomes available.

## Run locally

Open the file directly:

- Open [index.html](index.html) in Chrome

Or use a local web server (recommended):

- VS Code extension **Live Server** → right-click [index.html](index.html) → *Open with Live Server*

## Update the site

1. Edit [index.html](index.html)
2. Commit and push:

- `git add index.html`
- `git commit -m "Update portfolio"`
- `git push`
