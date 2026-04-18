# Deploying `byos.shinythings.space`

This repo is a **static site** (root [`index.html`](index.html)). Point DNS at whichever host serves that file.

## 1. Choose a static host

Examples: **Vercel**, **Cloudflare Pages**, **Netlify**, or **GitHub Pages** connected to this repository.

## 2. Add the custom domain in the host

In the host’s dashboard, add **`byos.shinythings.space`** as a custom domain for this project and follow its instructions until the host reports the domain as active (it will provision HTTPS).

## 3. DNS at `shinythings.space`

Wherever DNS for **shinythings.space** is managed (registrar or Cloudflare):

- Create a **CNAME** record:
  - **Name / host:** `byos`
  - **Target / value:** the hostname your provider shows (for example `cname.vercel-dns.com` on Vercel, or `username.github.io` for GitHub Pages).

Use the **exact** target your host gives you; do not guess.

## 4. Optional: social preview image

Add an image (for example `og.png`, ~1200×630) at the site root and extend [`index.html`](index.html) with `og:image` and `twitter:image` absolute URLs once the domain resolves.

## Note on Supabase

Supabase does **not** replace this step for a marketing subdomain. Use Supabase later only if you add a backend (e.g. storing submissions), not for DNS to the static landing page.
