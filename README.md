# Fields of Graphic Design — An Atlas of Applications

An interactive atlas of 275 graphic design applications in 51 disciplines and 10 fields, with a graduation-project compass for students.

Design and code: Efe Alpay, Department of Graphic Design, Bilkent University.

## Views

| Key | View | What it shows |
|---|---|---|
| 1 | Atlas | Zoomable sunburst: field → discipline → application |
| 2 | Constellation | Clustered node graph: *Cluster by*, *Overlay connections*, click a node to centre it with its relations, drag nodes, drop onto the compass shortlist |
| 3 | Threads | Radial bundle linking applications to shared themes; scroll to zoom |
| 4 | Spectrum | Maturity × medium matrix |
| 5 | Index | The full hierarchy as text |
| 6 | Roles | 34 common job titles × the ten fields; click a role to highlight its territory everywhere |
| 7 | Compass | Graduation-project finder: areas, roles, medium matrix, seeds, plan, proposal draft |

Press **P** (or the Present button) for a full-screen presentation mode. The **A A A A** control (or − / +) sets the text size for every view.

## Examples layer

186 verified works (14 from Türkiye) by 181 designers and studios, each linked to the disciplines and roles it illustrates. They appear in discipline, field and role panels ("Who does this well"), as a designer page that shows which disciplines a career spans, as diamond nodes in the Constellation (*Examples layer*: Off / All / Türkiye), and as reference practices in Compass stage E.

Image policy: every example links to its source. Images are shown only for public-domain or CC0 works on Wikimedia Commons, credited on the card. Video plays only through the maker's official player (Eames Office on YouTube, National Film Board of Canada). Work by GRA alumni and students will be added only with each person's permission.

A URL hash opens a view and a selection, e.g. `#constel/a-data-sculptures` or `#compass/root`.

## Files

```
index.html          the whole site: data, styles and code
vendor/d3.min.js    D3 v7.8.5, bundled so the page doesn't depend on a CDN
.nojekyll           tells GitHub Pages to serve files as they are
```

The data lives near the top of the script in `index.html`:

- `FIELDS` — the ten fields, their colours and descriptions
- `CATS` — one line per discipline: field, name, description, skills, formats, source, and its applications as `Name|medium|maturity|themes`
- `SOURCES` — references for the fields added from research
- `FORMATS` — the compass's format scores and scope warnings
- `ROLES_RAW` — job titles: family, where they work, what they do, linked disciplines, other titles, source

Medium codes: `P` print, `D` screen, `M` time-based, `S` space, `X` cross-media. Maturity: `1` established, `2` evolving, `3` emerging.

## Publishing with GitHub Pages

1. In the repository on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`.
2. The site appears at `https://efealpay.github.io/<repo-name>/` within a minute or two.
3. Every push to `main` republishes it.

### Own subdomain (e.g. graphicdesignatlas.efealpay.com)

1. Add a file named `CNAME` to the repository containing only the subdomain, e.g. `graphicdesignatlas.efealpay.com`.
2. In the domain's DNS (GoDaddy): add a **CNAME** record, host `graphicdesignatlas`, pointing to `efealpay.github.io`.
3. In **Settings → Pages**, enter the same custom domain and tick **Enforce HTTPS** once the certificate is issued.

## Showing it on the WordPress site

Link to the subdomain, or embed it on a page with an Avada *Code Block* element:

```html
<iframe src="https://graphicdesignatlas.efealpay.com/" title="Fields of Graphic Design"
        style="width:100%;height:90vh;border:0;border-radius:12px" loading="lazy"></iframe>
```

To open a specific view, add a hash, e.g. `https://graphicdesignatlas.efealpay.com/#compass/root`.

Note: the layout is designed for a full browser window. Embedded below about 900 px wide, it switches to its stacked mobile layout, so a link to the full page usually works better than an iframe.

## Privacy

Compass answers and pins are saved only in the student's own browser (`localStorage`). Nothing is sent anywhere.
