# Regex Search Feature Implementation

All done. Here's a summary of the 7 files changed across the new `feature/regex-search-filter` branch:

## Core (`org.rssowl.core`)

- **[SearchSpecifier.java](org.rssowl.core/src/org/rssowl/core/persist/SearchSpecifier.java)** — `MATCHES_REGEX` and `MATCHES_REGEX_NOT` enum values; `getName()` cases; `isNegation()` updated
- **[Messages.java](org.rssowl.core/src/org/rssowl/core/persist/Messages.java)** + **[messages.properties](org.rssowl.core/src/org/rssowl/core/persist/messages.properties)** — `"matches regex"` / `"doesn't match regex"` strings
- **[ModelSearchImpl.java](org.rssowl.core/src/org/rssowl/core/internal/persist/search/ModelSearchImpl.java)** — `doSearchNews` now splits conditions; regex ones bypass Lucene (using `MatchAllDocsQuery` when they're the only conditions) and are applied via `applyRegexFilter()` / `getFieldTextForRegex()` after Lucene returns its hits

## UI (`org.rssowl.ui`)

- **[SearchConditionItem.java](org.rssowl.ui/src/org/rssowl/ui/internal/search/SearchConditionItem.java)** — regex specifiers added to the dropdown for text fields; `getSpecifierTooltip()` shows a regex syntax hint; the `SWT.Modify` text listener validates the pattern live and shows a `DEC_ERROR` decoration on bad syntax
- **[Messages.java](org.rssowl.ui/src/org/rssowl/ui/internal/search/Messages.java)** + **[messages.properties](org.rssowl.ui/src/org/rssowl/ui/internal/search/messages.properties)** — error and tooltip strings
