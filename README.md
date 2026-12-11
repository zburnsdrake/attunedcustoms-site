# attunedcustoms.com

The one-page site for Attuned Customs: Tesla ambient lighting, hybrid floor mats and add-ons, installed in North Jersey. An ORX Design studio.

- `index.html` is the whole site. Styles and script are inline.
- `img/` holds the install photos, resized for the web with location data stripped. Strip metadata from any new photo before adding it.
- `favicon.svg` is the small dial mark.
- Booking requests post to the "Attuned Customs booking requests" Google Form in the ORX Google account. Its linked Sheet collects them and the form emails a notice for each one. The entry IDs live in `ENTRY` near the bottom of `index.html`; if a question is added or renamed in the form, check them again.
- Hosted on GitHub Pages from `main`, with the custom domain in `CNAME`.
