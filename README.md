[Chrome Web Store Extension Intelligence](https://apify.com/taroyamada/chrome-web-store-extension-intelligence?fpr=data)

Extract public Chrome Web Store extension metadata from listing and search pages. The actor normalizes extension title, ID, publisher website, rating, review count, user count, category, version, manifest permissions, and last-update hints from HTML that is publicly available without authentication.

## What it returns

- Extension rows with `extensionId`, `name`, `description`, `category`, `rating`, `reviewCount`, `users`, `version`, `permissionsHints`, `hostPermissionsHints`, `websiteUrl`, `privacyPolicyUrl`, `lastUpdatedAt`, and `searchTerm`.
- Meta diagnostics for search coverage and public-surface limitations.

## Input

- `extensionUrls`
- `searchTerms`
- `maxSearchResults`
- `delivery`, `webhookUrl`, `dryRun`

## Notes

- Works from the public `chromewebstore.google.com` HTML only.
- Search terms scrape the first search page and normalize visible result cards.
- Some fields, especially permissions and version, are only available on detail pages.