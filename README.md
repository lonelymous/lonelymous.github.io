# lonelymous.github.io
Portfolio website

## Quality checks

Measured 2026-12-14 against the live site with Lighthouse 13.8.0 (headless Chrome, default mobile emulation and `--preset=desktop`).

| Site | View | Performance | Accessibility | Best practices | SEO | LCP | CLS | TBT |
|---|---|---|---|---|---|---|---|---|
| lonelymous.github.io | mobile | 96 | 93 | 96 | 91 | 2.1 s | 0 | 0 ms |
| lonelymous.github.io | desktop | 99 | 92 | 96 | 91 | 0.7 s | 0.037 | 0 ms |

**npm audit** (lockfile on `development`, 2026-12-14):
- all dependencies: no npm dependencies (static site)
- runtime only (`--omit=dev`): no npm dependencies (static site)

Notes:
- Open Lighthouse findings: `link-name`, `errors-in-console`, `meta-description`.

To re-run:

```sh
npx lighthouse@latest https://lonelymous.github.io/ --view
npx lighthouse@latest https://lonelymous.github.io/ --preset=desktop --view
npm audit --omit=dev
```
