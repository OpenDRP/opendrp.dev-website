# OpenDRP website

## Licensing and distribution

Keep the site's licensing unchanged. Elastic License 2.0 (ELv2, SPDX
`Elastic-2.0`) in product copy and `SoftwareApplication.license` describes the
covered software at the verified release. Check the site source, design,
branding, logos, images, fonts, scripts and other assets under their own terms.
Verify redistribution rights separately for any product code served here.
Preserve earlier grants and third-party terms. Never apply ELv2 to others' work.

### Before editing

For each new or changed file, snippet, fixture, template, font or image, record
its source, exact revision or hash, author, known rights holder, license and
permission for the intended use and delivery. Check original terms and any
permissions needed for material from issues, forks and generators. Public
access, missing headers, AI output and blank scanner fields prove no rights.

Check MIT, BSD, ISC, Apache-2.0, SIL OFL, CC BY and other terms against the
actual material. Assess compatibility case by case. For GPL, AGPL, LGPL, MPL
and similar obligations, examine how parts are combined, modified, distributed
and used over a network. Check source availability, change notices and rights
to replace or debug libraries where applicable.

### AI assistance

On first use or a material change in terms, check the service, plan and model
terms for the task. Distinguish tool use, shipping tool components and rights
in each output. Keep private data and third-party inputs within authorized
boundaries. For routine edits, record the tool's role and review at task or
diff level. No transcript, per-line model log or repeat review of unchanged
terms is needed.

Inspect the diff and built files for significant inputs, dependencies,
templates, recognizable fragments, icons, images and fonts. Generation
confers no presumption of exclusive rights. Reproduced material retains its
terms. Investigate matches or restriction signals at the original source.
Preserve required texts and credits or propose a cleared replacement. Check
mandatory service disclosures and shipped components separately. Tool use
alone does not warrant an entry in third-party notices.

### Checks by change

| Change | Verify | Hold delivery if |
| --- | --- | --- |
| Original copy edited with AI | Read the actual diff and check claims and links. | A claim is misleading or borrowed content is unresolved. |
| Borrowed MIT SVG | Match the original path and license. Retain the copyright and permission notice. | The notice is missing from the delivered site. |
| Recognizable template of uncertain origin | Identify the source and obtain permission or replace it. | Rights remain unclear. |
| Dependency, lockfile, base image, packaging script or delivery channel | Compare actual contents before and after, including transitive, embedded and native parts. Separate build tools from shipped assets. | Contents differ without explanation or required materials are missing. |
| Product release or asset change | Check affected outputs and published references below. | Version, rights, links or artifacts disagree. |

For a documentation-only correction with unchanged rights and contents,
review the diff, affected facts and links. Rebuild only affected outputs.
Update the component inventory in [website notices](notices.html), the
[full texts](assets/licenses/), attribution and required modification notices
together with the change.

For CSS or packaging changes, run from the site root in a clean copy.

```sh
npm ci --no-audit --no-fund
npm run build:css
```

Check `package.json`, `package-lock.json`, `src/input.css` and
`tailwind.config.js` against `assets/styles.css` and the files actually served.
Verify local WOFF2 metadata, authors and OFL texts, icon and CSS credits,
logos, embedded resources and required sources. Test `index.html` and
`notices.html` at desktop and narrow widths. Follow footer links to the full
texts and check anonymous access. GitHub Pages builds and deploys the site.
Run these content and license checks manually.

Before delivery, verify the public stable release, publication date, source
access and known limitations. Match the title, Open Graph and Twitter fields,
actual versioned PNG, JSON-LD, header, footer, install commands and product
links to the verified tag. Distinguish source builds from published images.
Verify SDK and connector releases independently, including approval and data
rights. Recheck the Pages source and target revision before any authorized
publication.

### When to stop

Hold the affected delivery for unresolved material provenance, incompatible
rights, missing required texts, unavailable required sources or failed checks.
Identify the component, artifact, evidence and remedy. Continue independent
checks. Never disable checks, overwrite a reference hash to hide a mismatch
or count a skipped check as a pass.

End the Codex report with one line covering applicable licenses, notices
updated, checks performed and remaining risks.
