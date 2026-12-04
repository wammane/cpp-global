# CPP Global – public dashboard

A one-page public dashboard of people reached by NPA's Conflict Preparedness and Protection (CPP) and first aid sessions. It reads the public, read-only summary layer that the CPP Global notebooks keep up to date:

https://services1.arcgis.com/9pLtiug18wgR3gBR/arcgis/rest/services/CPP_Global_Public_Summary/FeatureServer/0

Nothing is stored in this repository except the page. Each visitor's browser loads the latest figures from the layer when the page opens, and again every 15 minutes while it stays open. No sign-in, key or token is used.

The time at the top of the page is the sync notebook's last successful run, which the notebook (version 1.0.7 or later) records on the public item even when nothing changed. It is shown in each visitor's own time zone. With an older notebook the page shows when the figures last changed instead.

## What's in the repository

```
index.html            the page
assets/fonts/         Folkehjelp Sans and Space Mono as web fonts (WOFF2)
assets/logos/         the CPP and NPA logos
assets/icons/         NPA icons used beside the section titles
assets/favicon.png    the CPP mark, for the browser tab
```

The look follows NPA's visual identity and the Report 210x170 template: NPA green for the cover, dark and super dark green for text, reflective green only for live data and buttons, neutral 1 for the fact box, and the report's graph colours for charts.

**Font licence:** on a public site the font files can be downloaded by anyone. Space Mono is free to use (SIL Open Font License, included). Folkehjelp Sans is NPA's own typeface: check that NPA's licence covers use on a website before publishing. If it doesn't, delete the five `Folkehjelp*.woff2` files and the page falls back to the system font.

## Publish it with GitHub Pages

1. Create a repository (for example `cpp-global`) and add `index.html` and the `assets` folder at its root, keeping the folder structure.
2. Go to **Settings → Pages**, choose the main branch and the root folder, and save.
3. Make sure the Pages site is visible to the public, not only to members of the organization.
4. The site appears at the address shown on the Pages screen after a minute or two.

To preview before publishing, open `index.html` from your computer in a browser. If the fonts or figures don't show that way, preview it after publishing instead; some browsers block fonts on pages opened from disk.

## If the figures don't load on the site

The page shows "The data could not be loaded" with the reason. Check that:

* *CPP Global - Public summary* is still shared with **Everyone** in ArcGIS Online.
* Your ArcGIS Online organization doesn't restrict cross-origin requests. If it keeps a list of allowed origins, add the GitHub Pages address (for example `https://npa.github.io`).

## Changing the page

* **Texts**: the introduction is in `<header>`, and "About these figures" is in the `notes` section near the end of the HTML.
* **Settings**: `CFG` at the top of the script holds the layer address and how often the page reloads the data.
* **Links to a filtered view**: filters are kept in the address, so a link such as `?country=Yemen&year=2025|2026&month=1|2|3` opens the page with those filters set. Every filter accepts several values, separated by `|`. Regions use their P-codes, for example `?region=UA63`.

The map is drawn with the ArcGIS Maps SDK for JavaScript 5.1 (loaded from js.arcgis.com, no sign-in needed): one circle per region sized by people reached, a choice of Esri basemaps, colour by country or implementation, and a pop-up per region. The visitor's basemap and colour choice are remembered in their browser. Below the map, a bar chart shows people reached in each region of the selected countries. Regions can be filtered three ways: the Region filter, a bar in that chart, or the filter button in a region's pop-up on the map; every figure on the page then follows the selection. Regions follow OCHA's COD-AB boundaries, as assigned by the sync notebook.

The donor chart, the implementing partners table and the projects table show the 10 largest first, with a button to show them all (the limit is `limit = 10` in `renderDonors`, `renderPartners` and `renderProjects`). In the table of people reached by country and year, the country column stays in view when the table is scrolled sideways on a small screen, and the total column stands out: each country's total comes with a small bar and the share of all people reached, and the grand total for all countries is highlighted.
