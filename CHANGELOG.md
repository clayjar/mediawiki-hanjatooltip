# Changelog

## [1.2.0] - 2026-12-08

### Added

- `HanjaTooltipApiAllowedOrigins` lists origins that may call `action=hanja` from another site. The module answers an allowed cross-site call with `Access-Control-Allow-Origin`, so a browser on that site can read the response. Calls from other sites stay rejected.

## [1.1.1] - 2026-11-27

### Fixed

- The tooltip posts the dictionary lookup. A GET left `action=hanja` in the query string, and the edge challenge answered that URL with a block page for a mobile user agent, which the tooltip showed as "Not found".
- The tooltip uses `width: max-content`, so a short entry beside the right edge no longer collapses to a few characters.

## [1.1.0] - 2026-11-13

### Changed

- `action=hanja` accepts a request only when it comes from the wiki that installed the extension. A cross-site call is rejected.
- Lookup responses are cached privately, so a shared cache cannot skip that check.

## [1.0.0] - 2026-11-07

### Added

- `action=hanja` looks up one character in the external `hanja` table with a prepared statement. Database credentials come from LocalSettings.
- Parsed pages wrap each Han ideograph in `span.hanja-word`, leaving link labels and script, style, and textarea blocks unchanged.
- A click or finger tap opens a tooltip with that character's definition.
- `maintenance/loadHanja.php` loads the libhangul hanja list into MySQL.
