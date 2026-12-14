# attunedcustoms.com

The one-page site for Attuned Customs: Tesla ambient lighting, hybrid floor mats and add-ons, installed in North Jersey. An ORX Design studio.

- `index.html` is the whole site. Styles and script are inline.
- `img/` holds the install photos, resized for the web with location data stripped. Strip metadata from any new photo before adding it.
- `favicon.svg` is the small dial mark. `favicon.png` (192 × 192) and `apple-touch-icon.png` (180 × 180) are PNG copies of it, because Google search results don't show SVG favicons.
- The add-ons list and the "From our garage" gallery are plain HTML, so search engines and AI crawlers can read them. Only the model checker and the booking form use script.
- `img/og-hero.jpg` is the 1200 × 630 share image, cropped from the hero photo.
- `robots.txt` points to `sitemap.xml`, which lists the home page. Update its `lastmod` date when the page changes, and add any new pages to it.
- `404.html` is the page GitHub Pages shows for an address that doesn't exist.
- Both pages load Cloudflare Web Analytics from a snippet just before `</body>`. It's cookieless, so there's no consent banner. Any new page needs the same snippet. The site has no Content-Security-Policy; if one is added, it must allow `static.cloudflareinsights.com` in script-src and `cloudflareinsights.com` in connect-src.
- The JSON-LD block in the head describes the business (AutomotiveBusiness) and its three services. It deliberately has no street address. `areaServed` lists the same 20 towns as the Google Business Profile, and the booking section names them too; change all three together so Google sees one consistent service area. The phone number, (201) 292-7555, and the weekday 9–6 hours in `openingHoursSpecification` also match the profile.
- Booking requests post to the "Attuned Customs booking requests" Google Form in the ORX Google account. Its linked Sheet collects them and the form emails a notice for each one. The entry IDs live in `ENTRY` near the bottom of `index.html`; if a question is added or renamed in the form, check them again.
- Hosted on GitHub Pages from `main`, with the custom domain in `CNAME`.
