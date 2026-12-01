# Brod-Ric site blueprint

A single-page design rendering for the Brod-Ric training portfolio site. It is a visual and content reference for building the real site in Wix.

## Files
- `index.html`: the full page (HTML and CSS in one file, no build step)

## Preview on GitHub Pages
1. Create a new repository and upload `index.html` and this README.
2. Go to Settings > Pages.
3. Under "Build and deployment," choose "Deploy from a branch," select `main` and `/ (root)`, then Save.
4. After a minute or two, the page is live at the URL GitHub shows.

## Using it as the Wix blueprint
Wix does not import HTML files as a site. Rebuild each section in the Wix editor, using the `WIX:` comments in `index.html` as a guide:
- Colors: floor `#f1f3f4`, paper `#ffffff`, ink `#111a22`, steel `#56626c`, safety `#f2b705`, dock `#1f4e79`
- Fonts: Barlow Condensed (headings), IBM Plex Sans (body)
- Sections: header, hero, problem, sample work (4 label cards), services, process, about, contact

## Placeholders to replace
- Sample work slots (video embeds, module screenshots, PDF previews)
- Photo and About text
- Calendly link and email address
- Business name and tagline once finalized
