# Bastiaan theme

Custom Shopify Online Store 2.0 theme for Bastiaan bath oils, built on
[Shopify's Skeleton theme](https://github.com/Shopify/skeleton-theme) (MIT).

## Brand tokens

| Token | Value |
| --- | --- |
| Ink | `#1F1F1F` |
| Cream (background) | `#F3EFE7` |
| Stone (panels) | `#DDD5C7` |
| Amber / brass (details) | `#7A4318` / `#B39B63` |
| Olive accent / text | `#89925D` / `#1F1F1F` |
| Beige accent / text | `#E8E1D2` / `#51563A` |

Tokens are theme settings (`config/settings_schema.json`) exposed as CSS
variables in `snippets/css-variables.liquid`.

## Develop

```sh
npm install -g @shopify/cli
shopify theme dev --store <your-store>.myshopify.com   # live preview with hot reload
shopify theme push --unpublished                       # upload as a new draft theme
```

## Content setup in the Shopify admin

- Products with the handles `orange-cedar` and `smoked-pine` (the homepage and
  cross-sell look them up by handle).
- Label color: tag a product `label-olive` or `label-beige`. Without a tag,
  Smoked Pine is beige and everything else olive.
- Scent notes: product metafields `custom.top_notes`, `custom.heart_notes`,
  `custom.base_notes` (single-line text) override the placeholder notes in the
  locale files. `custom.number` overrides the No. 01 / No. 02 label number.
- Navigation menus `main-menu` (header) and `footer` (footer).
- Pages: create About, FAQ and Contact in Online Store > Pages and pick the
  templates `page.about`, `page.faq` and `page.contact`. A page with the handle
  `about` also enables the link under the homepage brand statement. FAQ
  questions live in the locale files.
- Store copy lives in `locales/en.default.json` and `locales/nl.json`, editable
  in the admin under Online Store > Themes > Edit default theme content.

## Fonts

Headings use Cormorant Garamond (SIL Open Font License, see
`licenses/`), self-hosted as Latin-subset WOFF2 in `assets/`. The body font
is picked in theme settings.

## Status

- [x] Skeleton scaffold, brand color tokens, logo asset
- [x] Heading font, header with wordmark and language switch, footer with newsletter
- [x] Homepage, product page, cart, generic page
- [x] Dutch and English locale files (draft copy)
- [x] About, FAQ and Contact templates, 404 and search styling
- [ ] Real photography and final copy
