# laravel-hexa-package-pexels

Searches Pexels for stock photos and returns every photo in the same set of fields. It does not download, store or choose photos.

## Identity

- Kind: Laravel package
- Package slug: `pexels`
- Composer name: `hexawebsystems/laravel-hexa-package-pexels`
- PHP namespace: `hexa_package_pexels`
- Version: `2.0.8`
- Installed on: Publish

## Required packages and tools

- PHP `^8.2`: the language, declared in `composer.json`.
- Laravel: routes, views and logging. Not declared in `composer.json`.
- Alpine.js: the buttons and forms on the pages, loaded by the host's layout.
- Hexa Core: credential storage, page layout, sign-in and role checks, sidebar links, package card and the protected web client. Not declared in `composer.json`.

## Features

- **Photo search.** `PexelsService::searchPhotos($query, $perPage = 15, $page = 1)` returns `success`, `message` and `data` with `photos`, `total` and `page`. It asks for 1 to 80 photos a page. Main file: `src/Services/PexelsService.php`.
- **Photo fields.** Every photo has `source`, `id`, `url_thumb`, `url_full`, `url_large`, `source_url`, `alt`, `photographer`, `photographer_url`, `width` and `height`, and also `pexels_url`. `alt` is the description Pexels gives, or empty.
- **Searches in a batch.** A caller that sends several searches at once builds the request with `searchRequest($query, $perPage, $page, $apiKey = null)`, sends it itself and reads the answer with `parseSearchResponse()`. The result has the same fields as `searchPhotos()`.
- **Key test.** `PexelsService::testApiKey($apiKey = null)` makes one request and reports whether the key works. Without an argument it tests the saved key. No page of this package calls it.

## How it is used

Every route needs a signed-in user whose role allows that route name (`web`, `auth`, `locked`, `system_lock`, `two_factor`, `role`).

| Route | Name | What it does |
| --- | --- | --- |
| `GET /raw-pexels` | `pexels.index` | Test page for searches |
| `POST /pexels/search` | `pexels.search` | Searches; needs `query`, takes `per_page` (1 to 80) and `page` |

The package has no commands.

## Settings

- The Pexels key: Hexa Core credential `pexels` / `api_key`, no default. The package only reads it and has no page to save it; the host application saves it.
- `pexels.version` in `config/pexels.php`: the package version.

## Extension points

- `searchRequest()` and `parseSearchResponse()` let a host send the search with its own batch of requests.
- The package offers no events, no contracts and no settings for a host to change.

## What it calls

- Hexa Core: `CredentialService`, `SafeOutboundHttpClient` and `PackageRegistryService`.
- Pexels, at `api.pexels.com`: its photo search, version 1. No redirects, at most 4 MB and 15 seconds (512 KB and 10 seconds for the key test).

## Code layout

- `src/Services/`: the connection to Pexels.
- `src/Http/Controllers/`: the pages and their actions.
- `src/Providers/`: the service provider.
- `config/` and `routes/`: defaults and routes.
- `resources/views/`: the test page.
- `tests/`: the tests.

## Tests

Covered: the search request and its limits, the photo fields, failures without showing the key, the key test, and that the package starts with every route behind sign-in.

Run from the application root: `php scripts/test-packages.php --package=laravel-hexa-package-pexels`
