# portfolio

Personal portfolio of **Carlos Javier Torres Pensa** — Android
developer, founder of [Pensa Software](https://pensa.ar).

Live at [pensa.com.ar](https://pensa.com.ar).

## Layout

```
.
├── index.html       The portfolio page
├── favicon.svg      Primary favicon (vector)
├── favicon.ico      Browser-compatible favicon
├── favicon.png      PNG fallback
├── linkedin.jpg     Profile photo (used in OpenGraph shares)
├── robots.txt       Crawler directives
└── sitemap.xml      Sitemap
```

## Deploy workflow

Files in this repo ARE the live website — the working tree IS
`/var/www/pensa.com.ar/html/`. Editing here changes what nginx
serves immediately.

To pull changes onto the running server:

```bash
ssh orion
cd /var/www/pensa.com.ar/html
git pull
```

## License

Apache License 2.0 — see [LICENSE](./LICENSE).

Copyright 2026 Carlos Javier Torres Pensa
