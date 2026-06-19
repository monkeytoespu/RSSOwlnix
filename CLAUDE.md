# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

RSSOwlnix is a fork of RSSOwl — a desktop RSS/Atom/RDF feed reader built as an Eclipse RCP application. It runs on Windows, macOS, and Linux. The product is distributed as a standalone app; there is no server component.

## Build System

The project uses **Maven + Tycho** (Eclipse plugin build toolchain). The root `pom.xml` delegates to `releng/configuration/pom.xml` as parent.

```bash
# Full build (all platforms)
mvn clean package

# Build only bundles (faster, skips product packaging)
mvn clean package -pl bundles

# Skip tests during build
mvn clean package -DskipTests

# Build for a specific OS (reduces output artifacts)
mvn clean package -Dos=win32 -Dws=win32 -Darch=x86_64
```

The built product lands in `releng/product/target/products/`.

### Target Platform

The Eclipse target platform is defined in `releng/target_platform/`. On a fresh checkout, Maven resolves it from the configured P2 repositories automatically. If the IDE shows missing dependencies, use **Window → Preferences → Plug-in Development → Target Platform** and activate the `.target` file.

## Running Tests

Tests live in `org.rssowl.core.tests/` (referenced from `tests/pom.xml`). They are Eclipse plugin tests that require an OSGi runtime — they cannot be run as plain JUnit from the command line.

```bash
# Run all tests via Maven/Tycho
mvn clean verify -pl tests,org.rssowl.core.tests

# Run tests for just the core bundle
mvn clean verify -pl org.rssowl.core.tests
```

From the IDE, use the provided **"Launch RSSOwl Tests.launch"** file (`org.rssowl.core.tests/Launch RSSOwl Tests.launch`) or run individual test classes as **JUnit Plug-in Tests** (not plain JUnit).

Test suites:
- `AllTests` → `CoreTests` + `UITests` + `StartupShutdownTests`
- `CoreTests` → model, interpreter, controller, connection, importer, persist, util tests
- `UITests` → SWT/JFace-dependent tests (require display)
- `LocalTests` / `NetworkTests` / `PerformanceTests` — run subsets

Search-related tests are in `org.rssowl.core.tests/src/.../model/ModelSearchTest1–4.java`, all extending `AbstractModelSearchTest`.

## Architecture

### Bundle Layout

```
bundles/
  org.rssowl.core          ← domain model, persistence, feed parsing, search
  org.rssowl.ui            ← Eclipse RCP UI (SWT/JFace)
  org.rssowl.lib.db4o      ← embedded object database (db4o)
  org.rssowl.lib.lucene    ← Apache Lucene 2.3.2 (search index)
  org.rssowl.lib.httpclient← Apache HttpClient 5.x (feed fetching)
  org.rssowl.lib.jdom      ← XML parsing
features/                  ← Eclipse feature descriptors
tests/
  org.rssowl.core.tests    ← JUnit plugin tests
releng/                    ← build configuration, target platform, product
```

### Core Bundle (`org.rssowl.core`)

Everything domain-related goes here. Key sub-packages:

- **`org.rssowl.core.persist`** — the public model interfaces (`INews`, `IFeed`, `IBookMark`, `IFolder`, `ISearchCondition`, `SearchSpecifier`, etc.). Changes to these interfaces affect the entire app.
- **`org.rssowl.core.internal.persist`** — db4o-backed implementations. `DBManager` owns the database lifecycle. `PersistenceServiceImpl` is the OSGi service implementation.
- **`org.rssowl.core.internal.persist.search`** — Lucene search layer. `ModelSearchImpl` executes searches; `ModelSearchQueries` builds Lucene `Query` objects from `ISearchCondition`s; `Indexer` / `NewsDocument` manage the index. Fields are indexed with `Store.NO`, so raw text is not stored in the index — post-filtering that needs field text must resolve `NewsReference → INews` from the DB.
- **`org.rssowl.core.internal.interpreter`** — feed format parsers. Each format (RSS, Atom, RDF, JSON, OPML, …) is an `IFormatInterpreter` registered via `plugin.xml` extension point.
- **`org.rssowl.core.connection`** — HTTP feed fetching via Apache HttpClient.

The static entry point to all core services is `org.rssowl.core.Owl` — e.g. `Owl.getPersistenceService()`, `Owl.getModelFactory()`.

### UI Bundle (`org.rssowl.ui`)

Standard Eclipse RCP structure. Key areas:

- **`org.rssowl.ui.internal.dialogs`** — modal dialogs including `SearchNewsDialog` (the Search News screen).
- **`org.rssowl.ui.internal.search`** — reusable search condition UI widgets: `SearchConditionList`, `SearchConditionItem` (one row of field + specifier + value), `LocationControl`, `StateConditionControl`.
- **`org.rssowl.ui.internal.editors`** — the main feed browser and news list editors.
- **`org.rssowl.ui.internal.views`** — sidebar tree view of feeds/folders.

### Search Pipeline

1. User builds conditions via `SearchConditionItem` (field combo → specifier combo → value input).
2. `SearchNewsDialog.onSearch()` collects `ISearchCondition`s and calls `IModelSearch.searchNews()`.
3. `ModelSearchImpl.doSearchNews()` splits conditions: Lucene-compatible ones go to `ModelSearchQueries.createQuery()`, `MATCHES_REGEX`/`MATCHES_REGEX_NOT` conditions are held back.
4. Lucene executes the query; results come back as `SearchHit<NewsReference>` (IDs only, no text).
5. Regex conditions are applied as a Java post-filter: each `NewsReference` is resolved to a full `INews` from db4o, then `java.util.regex.Pattern` is applied.
6. The same `IModelSearch.searchNews()` path is used for saved searches (news bin filter rules).

### Extension Points

New feed formats, protocol handlers, news actions, and share providers are registered via `plugin.xml` — not via Java SPI. Look at `org.rssowl.core/plugin.xml` for the full list of extension points.

### Localization

String constants follow the Eclipse NLS pattern: a `Messages.java` with `public static String` fields + a sibling `messages.properties`. There are separate `Messages` classes per package (e.g. `org.rssowl.core.persist.Messages`, `org.rssowl.ui.internal.search.Messages`). When adding a new user-visible string, add it to both files.
