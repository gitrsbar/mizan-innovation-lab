# Mizan | Professional Portfolio

A bilingual, responsive static portfolio for Rao Sharmizan bin Abdul Rahman. US English is the default; the top-right switch opens Bahasa Melayu on the corresponding page. Forest green, olive, ivory, and Arial (bold Arial for titles). The four studios use original templates, synthetic data, and browser-side generation. They are independent demonstrations, not live enterprise AI systems.

## Preview locally

Extract the entire ZIP to a folder, preserving all files and the vendor directory. Double-click `index.html` in a desktop browser. Do not open it directly from inside the ZIP. You can also run `python3 -m http.server 8000` from the extracted directory and visit `http://localhost:8000/` (recommended for clipboard functionality). Stop the server with Ctrl+C. A network connection is needed for the pinned Chart.js CDN; a local canvas fallback is included. The bundled PPTX and ZIP libraries are local.

## Publish on GitHub Pages

1. Sign in to your personal GitHub account. Create a public repository, for example `mizan-portfolio`, at https://github.com/new. Do not use a corporate repository.
2. Extract this ZIP. Upload its contents to the repository root, including `vendor/` and its licenses, `index.html`, `ms.html`, `style.css`, `app.js`, `app-ms.js`, `README.md`, and `.nojekyll`. If the browser omits the hidden `.nojekyll` file, create an empty file with that name at the root. Commit to `main`.
3. In Settings > Pages, select Deploy from a branch, `main`, `/(root)`, then Save. Use the actual HTTPS address shown after deployment succeeds. Example only: `https://YOUR-USERNAME.github.io/mizan-portfolio/`.
4. Open the real address as a signed-out visitor and verify all navigation, both languages, demos, and file downloads before adding the site to your portfolio.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Embed in Google Sites

The recommended approach is to embed the complete hosted site as a full-page embed so the bilingual navigation, exact visual system, and browser-based demos are preserved. Google Sites itself is a separate editing interface; it does not import this ZIP as native pages.

1. Open https://sites.google.com/new and create a blank site. Name it Mizan | Professional Portfolio.
2. Select Pages > + > Full page embed. Name the page Portfolio and paste the verified GitHub Pages root URL. If desired, make it the homepage or add a link to it from your native Home page. Minimize duplicate Google Sites navigation where the editor permits it.
3. Alternatively create individual full-page embeds or use Insert > Embed > By URL on native pages. Append the suffixes below to the verified root URL. The language switch remains within the embedded site, not the Google Sites outer navigation. Add an Open in new tab link to the hosted site for any iframe download or clipboard restrictions.

| Page | English suffix | Bahasa Melayu suffix |
|---|---|---|
| Home | `?demo=home&lang=en` | `ms.html?demo=home&lang=ms` |
| Career | `?demo=career&lang=en` | `ms.html?demo=career&lang=ms` |
| AI & Automation | `?demo=work&lang=en` | `ms.html?demo=work&lang=ms` |
| Publishing | `?demo=publishing&lang=en` | `ms.html?demo=publishing&lang=ms` |
| Skills | `?demo=skills&lang=en` | `ms.html?demo=skills&lang=ms` |
| Innovation Lab | `?demo=lab&lang=en` | `ms.html?demo=lab&lang=ms` |
| Contact | `?demo=contact&lang=en` | `ms.html?demo=contact&lang=ms` |
| PowerPoint Studio | `?demo=ppt&lang=en` | `ms.html?demo=ppt&lang=ms` |
| Chart Studio | `?demo=chart&lang=en` | `ms.html?demo=chart&lang=ms` |
| Content Studio | `?demo=content&lang=en` | `ms.html?demo=content&lang=ms` |
| Editorial Studio | `?demo=editorial&lang=en` | `ms.html?demo=editorial&lang=ms` |

4. Preview desktop and mobile, publish after approval, and confirm signed-out access, language navigation, chart rendering, and downloads inside and outside the embed.

Official help: https://support.google.com/sites/answer/90569 and https://support.google.com/sites/answer/6372880

## Demonstrations

- PowerPoint: three original green/ivory themes; four editable widescreen slides from a structured brief; native PptxGenJS 4.0.0 output. No LLM.
- Chart: column, line, doughnut; CSV data, optional comparison series, PNG/CSV/JSON exports and native editable PowerPoint chart objects. Chart.js 4.4.9 is requested from a pinned CDN; fallback works offline.
- Content: deterministic modular routing, DOCX, PPTX, XLSX (two worksheets and SUM formula), and standalone SVG. Does not execute the private Claude skills or Copilot harness.
- Editorial: English-language rule-based review, visible deletions and insertions, notes, revised text, report export, and clipboard copy where supported. The Malay interface explains English editing rules; it does not imply Malay-language proofreading or Word tracked changes.

Each studio includes sample input, reset, validation, a new-tab link, and a disclaimer. Language switching loads the corresponding localized sample and resets unsaved input. Users' inputs are not uploaded to any server. No API keys or private enterprise code are included.

## Publication review

Career information comes from the supplied CV and project descriptions. Confirm permission to publish the self-reported metrics (25%, 28%, 32%) and internal project descriptions. Remove them if approval is not obtained. The original CV, personal email, phone, references, and internal skills are not part of this public package. Contact uses the supplied public LinkedIn URL. The editorial samples and layout illustrations are original, not employer deliverables. Completed work, work in development, and solution designs are clearly distinguished.

## QA status

See `TEST-RESULTS.txt`. This revision was checked through isolated Chromium HTML rendering because local navigation and browser-managed downloads were blocked by the execution environment. The source was loaded into isolated pages, with route selection supplied by the test harness. File blobs generated by actual button handlers were captured before browser download. All 11 views in both languages passed 1440px and 375px width checks; no uncaught JavaScript exceptions occurred. The language switch target was checked, not a full real navigation. Office ZIP/XML parsing and native chart object presence were checked; actual Microsoft Office rendering and editing are still to be verified. Chart.js CDN retrieval, browser clipboard, HTTPS hosting, signed-out viewing, and Google Sites iframe behavior have not been verified. No website was published from this session.

## Files

`index.html` / `ms.html`: English and Bahasa Melayu site pages; `style.css`: shared styling; `app.js` / `app-ms.js`: localized demo logic; `vendor/`: original library bundles and licenses; `.nojekyll`: static hosting; `README.md`: setup; `TEST-RESULTS.txt`: QA evidence.

## Enhanced PowerPoint Studio

The dedicated PowerPoint Studio generates eight wide-format slides, including two native editable charts (column and line), an editable PowerPoint table, embedded PNG icons, and an original raster illustration. An optional local PNG or JPEG upload replaces the illustration (maximum 8 MB). Both charts and the table use the same validated 2–6-row dataset. Eight presentation palettes use Arial; the portfolio itself retains its original forest-green visual identity. Sample data is synthetic; the browser preview is approximate. Content Studio retains its separate four-slide export. No LLM or external image service is required.

## Homepage and document visual upgrade

The home page includes animated career counters, a seven-example continuously moving carousel with automatic hover/focus pauses, reduced-motion support, and an interactive workflow explorer. Carousel previews are illustrative original designs using synthetic data; they are not screenshots of actual Office output or client work. Deep links select the appropriate template, chart type/accent, or content format. PPTX Studio now offers eight color palettes. Each palette applies to slides, native charts and table headers, PNG icons, and the default illustration. The Word export now contains three logical sections: a branded briefing with embedded action icons, an editable native table, and a visual section with embedded PNG chart and process infographic. The data table remains editable; the PNG graphics are raster objects and their data cannot be edited directly in Word. The public demo uses no customer APIs or remote image search. Customer integration notes describe Pexels/Openverse and authorized internal asset APIs, subject to rights, limits, secure credentials, and approval. Mocked document-package checks are not a substitute for opening the actual exported files in desktop Office.

## Editorial visual refinement

The site uses forest green, ivory, metallic gold, and near-black, with square corners throughout the web UI. The home gallery moves continuously from left to right, pauses automatically during hover, focus, touch, or background tabs, and becomes a manually scrollable gallery when reduced motion is enabled. No playback or navigation buttons are shown. All seven gallery examples use illustrative business scenarios and synthetic data; the gallery previews are original mock deliverables, not customer work. The revenue and operating margin cards open corresponding editable chart datasets. The other cards open the relevant studio and format/template, not a reproduction of the exact mock preview.

### Stock photography credits

- Nataliya Vaitkevich, [A Notebook beside a Laptop with Graphs](https://www.pexels.com/photo/a-notebook-beside-a-laptop-with-graphs-6120209/), used in the homepage information-design section.
- Ann poan, [Opened magazine on desk near cup and plant leaves](https://www.pexels.com/photo/opened-magazine-on-desk-near-cup-and-plant-leaves-5797993/), used on the publishing page.

Both photos are used under the [Pexels License](https://www.pexels.com/license/). The site references the Pexels-hosted JPEGs with width parameters and visible credits. Network access to the external image host is required. No photo depicts the portfolio owner or their actual workspace.
