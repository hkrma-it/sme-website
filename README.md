# sme.hkrma.org

Static website of the HKRMA SME Support programme (中小企支援).

- `public/` is the website. Cloudflare Pages publishes it as it is; there is no build step.
- `public/b5/` holds the pages. A page address has no `.html` ending, e.g. `/b5/home/home`.
- `public/_redirects` keeps the old `.php` addresses working.
- `public/files/publication/booklet3/` and `public/uploadfile/ebook-2011/` are the e-books: one picture per page in `pages/`.

## How to change the site

1. Create a branch and edit the files in `public/`.
2. Open a pull request. Cloudflare Pages builds a preview at `https://<branch>.<project>.pages.dev`.
3. After approval the change is merged into `main` and published automatically.

This repository is public. Do not add personal data, passwords or internal documents.
