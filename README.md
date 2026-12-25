# ThriftyWayz website

One-page marketing site for the ThriftyWayz iPhone app, plus the Privacy, Terms and Support
pages App Store Connect asks for. Static HTML, no build step: `index.html`, `privacy.html`,
`terms.html`, `support.html` and `img/`. Deployed on Netlify (publish directory is the repo root).

## Two things still to do by hand

1. **Contact email.** `terms.html` and `support.html` contain the literal text
   `[ADD YOUR CONTACT EMAIL HERE]`. Replace it in both. App Store Connect needs a real
   support contact, and `privacy.html` has no contact section yet either.
2. **Screenshots.** All five app screenshots were deleted on 2026-12-24 because every one
   showed the app as it was in early November: a Sales tab in the tab bar (that feature was
   removed on 2026-11-14), yellow buttons, the three count tiles and the "Closing Soon"
   section (all removed 2026-12-03). The page is text-led until replacements exist. To put
   them back, capture these from Expo Go on a 390pt-wide iPhone and drop them in `img/`:
   `thrift.png`, `map.png`, `profit.png`, `hauls.png`. The old files are in git history
   before that date.

## Keep it honest

The app and this site drift apart easily. Before changing the app's features, check whether
this page still describes them. As of 2026-12-24 the app's tabs are **Thrift · Map · Profit ·
Hauls**, and the Profit tab covers **8** marketplaces (eBay, eBay Live, Whatnot, Mercari,
Poshmark, Depop, Vinted, TikTok Shop).

Foursquare's licence requires the attribution "Contains data from Foursquare Open Source
Places" wherever its listings are shown. `privacy.html` carries it; keep it there.
