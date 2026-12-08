# ICEC Infotech website

Public site for ICEC Infotech & Common Service Centre, 46 Rajaganj, Etawah.

| | |
|---|---|
| Live site | https://icecinfotech.in |
| Also opens | https://www.icecinfotech.in (forwards to the address above) |
| Older name | https://icec-infotech.in (forwards to https://icecinfotech.in) |
| Hosting | GitHub Pages, free. No Hostinger hosting plan. |
| This repo | https://github.com/icec-infotech/icec-website |
| GitHub account | `icec-infotech` |
| Domain registrar | Hostinger, signed in as `abhi.anandji16@gmail.com` |

The page is one file, `index.html`, plus photos in `assets/`. GitHub Pages publishes the `main` branch from the repository root. `CNAME` must contain exactly:

```
icecinfotech.in
```

HTTPS is turned on in the repo settings (Pages → Custom domain → Enforce HTTPS).

## Change the words or photos

1. Edit `index.html` or replace a file in `assets/`.
2. Commit and push to `main`.
3. Wait about a minute, then refresh https://icecinfotech.in.

```bash
git add -A
git commit -m "Describe the change"
git push origin main
```

## Where the domain is controlled

Buy and renew the name in Hostinger, not in GitHub.

- Account: `abhi.anandji16@gmail.com`
- Domain: `icecinfotech.in` (registered 8 Dec 2026, renews 8 Dec 2027, about ₹899/year plus GST)
- DNS page: hPanel → Domains → `icecinfotech.in` → DNS / Nameservers
- Nameservers stay on Hostinger: `cosmos.dns-parking.com` and `nova.dns-parking.com`
- Do not buy a Hostinger website or email plan for this site. Those are optional extras. A 2-year or 3-year domain offer can attach a free hosting month that later bills monthly. A 1-year domain does not.

These records point the name at GitHub Pages:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `icec-infotech.github.io` |

Leave the TXT and MX rows alone. After a DNS edit, the public internet can take from a few minutes up to a few hours to show it. GitHub then issues the padlock certificate. Until that certificate exists, Pages will refuse “Enforce HTTPS”.

## Move the site to a different domain

1. Register the new name at Hostinger, domain only.
2. Add the same four A records and the `www` CNAME on that new name.
3. Replace the single line in `CNAME` with the new name and push `main`.
4. In GitHub: repo → Settings → Pages → Custom domain, save the new name, then Enforce HTTPS once the certificate is ready.
5. On the old name, either keep the records above and point a small redirect site at it, or set a Hostinger 301 redirect to the new `https://` address.

## The hyphenated name

`icec-infotech.in` was bought first and cannot be renamed. It is a separate Hostinger domain and a separate GitHub repo:

https://github.com/icec-infotech/icec-redirect

That repo is only a one-page forwarder to https://icecinfotech.in. Its `CNAME` file says `icec-infotech.in`. Do not put that name in this repo’s `CNAME`. GitHub allows one custom domain per Pages site.

## Other sites, not this repo

- Clinic sample: https://www.sunitimc.com (also mirrored at https://icec-infotech.github.io/sunitimc/, repo `icec-infotech/sunitimc`)
- Older centre page: https://icec-infotech.github.io/ (repo `icec-infotech/icec-infotech.github.io`)
