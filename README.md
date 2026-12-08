# Bastiaan theme

Custom Shopify Online Store 2.0 theme for Bastiaan bath oils, built on
[Shopify's Skeleton theme](https://github.com/Shopify/skeleton-theme) (MIT).

## Brand tokens

| Token | Value |
| --- | --- |
| Ink | `#1F1F1F` |
| Paper | `#F7F4EE` (placeholder, confirm) |
| Olive label / text | `#89925D` / `#1F1F1F` |
| Beige label / text | `#E8E1D2` / `#51563A` |

Tokens are theme settings (`config/settings_schema.json`) exposed as CSS
variables in `snippets/css-variables.liquid`.

## Develop

```sh
npm install -g @shopify/cli
shopify theme dev --store <your-store>.myshopify.com   # live preview with hot reload
shopify theme push --unpublished                       # upload as a new draft theme
```

## Status

- [x] Skeleton scaffold, brand color tokens, logo asset
- [ ] Heading font (self-hosted serif), header with wordmark
- [ ] Homepage, product, About, FAQ, contact templates
- [ ] Dutch and English locale files
