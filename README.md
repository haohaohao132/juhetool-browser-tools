# Juhetool Browser Tools — Open-Source Client-Side Demos

Single-file, zero-dependency demos of the client-side tools running on [Juhetool](https://juhetool.cn) — a free online toolbox where every tool runs **entirely in your browser**. No backend, no upload, no sign-up.

Each folder under [`tools/`](tools/) is **one self-contained `index.html`**: open it in any browser (even offline, even via `file://`) and it just works. The markup and JavaScript are extracted from Juhetool's production engines, so what you read here is what powers the live site.

| Tool | Demo | Live version |
|------|------|--------------|
| JSON Formatter & Validator | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/json-formatter/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-json-formatter/) |
| Base64 Encoder / Decoder | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/base64-codec/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-base64-codec/) |
| URL Encoder / Decoder | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/url-codec/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-url-codec/) |
| Hash Generator (MD5 / SHA) | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/hash-generator/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-hash-generator/) |
| Regex Tester | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/regex-tester/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-regex-tester/) |
| JWT Decoder | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/jwt-decoder/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-jwt-decoder/) |
| UUID Generator | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/uuid-generator/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-uuid-generator/) |
| Unix Timestamp Converter | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/timestamp-converter/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-timestamp-converter/) |
| Number Base Converter | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/number-base-converter/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-number-base-converter/) |
| Markdown Previewer | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/markdown-preview/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-markdown-preview/) |
| Text Diff Checker | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/diff-checker/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-diff-checker/) |
| SQL Formatter | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/sql-formatter/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-sql-formatter/) |
| CSV ⇄ JSON Converter | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/csv-to-json/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-csv-to-json/) |
| Password Generator | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/password-generator/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-password-generator/) |
| Cron Expression Generator | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/cron-generator/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-cron-generator/) |
| QR Code Generator | [demo](https://haohaohao132.github.io/juhetool-browser-tools/tools/qr-generator/) | [juhetool.cn](https://juhetool.cn/tools/run/tool-qr-generator/) |

## Why open-source these?

- **Privacy by construction** — every demo does its work with plain browser APIs (Web Crypto, Canvas, Blob, FileReader). Nothing ever leaves your machine, which makes these patterns easy to trust, study and reuse.
- **Copy-paste friendly** — one file, inline CSS and JS, no build step, no framework. Paste an `index.html` into any static host (GitHub Pages, Netlify, S3, an intranet) and you have a working tool.
- **Learnable** — the demos double as small, readable references: how to validate JSON with helpful error positions, how to diff two texts in vanilla JS, how to build a QR canvas, how to stream a regex highlighter.

## Usage

Clone and open any tool directly:

```bash
git clone https://github.com/haohaohao132/juhetool-browser-tools.git
# then open e.g. tools/json-formatter/index.html in your browser
```

Or browse the hosted demos at `https://haohaohao132.github.io/juhetool-browser-tools/`.

## Notes on the code

- The demos are generated from Juhetool's production tool engines (PHP-registered render + script closures, extracted with the site's English locale), so they include the same i18n bootstrap and UI kit the live site uses.
- Shared styles are inlined from the theme's design tokens; each file is ~50–75 KB and fully offline-capable.
- The live versions on [juhetool.cn](https://juhetool.cn/tools/) go further: batch processing, more formats, collections and step-by-step workflows built from these tools.

## Contributing

Issues and PRs are welcome — fixes to the vanilla JS implementations benefit both this repo and the live site.

## License

[MIT](LICENSE) © 2026 Juhetool
