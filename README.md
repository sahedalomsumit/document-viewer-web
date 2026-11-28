# Document Viewer website

A responsive, static three-page website for the Document Viewer Android app. Built with HTML, CSS, and JavaScript; no build tools or dependencies required.

## Pages

- `index.html` — supported formats, app features, all six screenshots, feature graphic, FAQs, and Google Play links.
- `privacy-policy.html` — app-specific privacy policy and separate website privacy information.
- `data-deletion.html` — instructions for clearing private recent-file copies and deleting originals and exported PDFs.

Open `index.html` in a browser, or serve this directory with any static web server. Publish the directory contents at **https://document-viewer.sahedalomsumit.com/**. `sitemap.xml` and `robots.txt` use that production URL.

## App alignment

Content follows the Android app’s README, listing copy, manifest, and recent-file implementation. On Android 7.0+, the app reads PDFs and opens Word (.doc/.docx), PowerPoint (.ppt/.pptx), and Excel (.xls/.xlsx) as simplified offline previews. It supports copying text, annotating pages, reopening up to 12 privately retained recent documents, and exporting a flattened PDF copy. Legal pages distinguish the app’s private copies and reading history from originals, exported PDFs, and hosting-provider records.

The palette uses the app’s emerald, dark surfaces, and muted text, with a light-green call to action inspired by its screenshots. All eight supplied `img/` images are displayed. DM Sans is loaded through Google Fonts on all three pages; no local font files are used.

JavaScript adds a mobile navigation toggle, screenshot gallery controls, and the current footer year. Content and links remain usable without JavaScript. Reduced-motion preferences and keyboard navigation are supported.
