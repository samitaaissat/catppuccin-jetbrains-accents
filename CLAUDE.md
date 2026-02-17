# CLAUDE.md

## Project Overview

Catppuccin Theme for JetBrains IDEs — a community-driven pastel theme plugin providing 4 flavor palettes (Latte, Frappe, Macchiato, Mocha) with both UI themes and editor color schemes. This is a **theme-only plugin with no Kotlin/Java source code**. All theme files are generated from Tera templates using [Whiskers](https://whiskers.catppuccin.com/).

- **Plugin ID:** `com.github.catppuccin.jetbrains`
- **Current version:** 3.5.3
- **Supported IDEs:** IntelliJ Platform builds 231–261.* (IntelliJ Community Edition)
- **License:** MIT

## Repository Structure

```
├── templates/                     # Whiskers Tera templates (the actual source of truth)
│   ├── ui.theme.tera              # UI theme template → generates .theme.json per flavor
│   └── editor.tera                # Editor color scheme → generates .xml per flavor × variant
├── src/main/resources/
│   ├── META-INF/
│   │   ├── plugin.xml             # Plugin metadata, theme/scheme registrations
│   │   └── pluginIcon.svg         # Plugin icon
│   └── themes/                    # GENERATED (gitignored) — do not edit directly
├── .github/workflows/
│   ├── build.yml                  # CI build on push/PR to main
│   └── publish.yml                # Publish to JetBrains Marketplace on tag push
├── .run/                          # IntelliJ run configurations
├── assets/                        # Preview images and documentation screenshots
├── build.gradle.kts               # Gradle build config (Kotlin DSL)
├── settings.gradle.kts            # Root project name
├── gradle.properties              # Plugin version, IDE compatibility, Java version
├── CHANGELOG.md                   # Release notes (keep-a-changelog format)
├── CONTRIBUTING.md                # Contributor guide
└── renovate.json                  # Automated dependency updates
```

### Key directories

- **`templates/`** — The main source files. All theme customization happens here.
- **`src/main/resources/themes/`** — Generated output (gitignored). Never edit these files; they are rebuilt from templates.
- **`.run/`** — Pre-configured IntelliJ run tasks for generation, build, and test.

## Build System

**Gradle 9.3.1** (via wrapper) with Kotlin DSL. Java 21 required.

### Gradle plugins

| Plugin | Version | Purpose |
|--------|---------|---------|
| `org.jetbrains.kotlin.jvm` | 2.3.10 | Kotlin support |
| `org.jetbrains.intellij.platform` | 2.11.0 | IntelliJ plugin development |
| `org.jetbrains.changelog` | 2.5.0 | Changelog management |

### Essential commands

```bash
# Generate all theme flavors from templates (requires Whiskers installed)
whiskers templates/ui.theme.tera && whiskers templates/editor.tera

# Build the plugin JAR (does NOT generate themes — run Whiskers first)
./gradlew buildPlugin

# Run the plugin in a sandboxed IDE instance
./gradlew runIde

# Verify plugin compatibility
./gradlew verifyPlugin

# Get changelog content
./gradlew getChangelog --unreleased --no-header --console=plain -q
```

### Full build workflow

1. Generate themes: `whiskers templates/ui.theme.tera && whiskers templates/editor.tera`
2. Build: `./gradlew buildPlugin`
3. Output JAR: `build/libs/*.jar`

### Prerequisites

- **Java 21** (Zulu distribution recommended)
- **[Whiskers](https://whiskers.catppuccin.com/getting-started/installation/)** ≥ 2.5.1 — Catppuccin's templating engine

## Theme Architecture

### Flavors and variants

The plugin provides **4 flavors**, each with **1 UI theme** and **2 editor color schemes**:

| Flavor | Type | Files generated |
|--------|------|----------------|
| Latte | Light | `latte.theme.json`, `latte.xml`, `latte-no-italics.xml` |
| Frappe | Dark | `frappe.theme.json`, `frappe.xml`, `frappe-no-italics.xml` |
| Macchiato | Dark | `macchiato.theme.json`, `macchiato.xml`, `macchiato-no-italics.xml` |
| Mocha | Dark | `mocha.theme.json`, `mocha.xml`, `mocha-no-italics.xml` |

### Template details

- **`ui.theme.tera`** — Generates UI theme JSON. Uses `mauve` as accent color, `yellow` as secondary accent. Matrix: iterates over flavors.
- **`editor.tera`** — Generates editor color scheme XML. Matrix: iterates over flavors × variants (`""` for italics, `"-no-italics"`). Parent scheme is `Default` for Latte (light), `Darcula` for dark flavors.

### How to make theme changes

1. Edit the relevant `.tera` template in `templates/`
2. Run `whiskers templates/ui.theme.tera && whiskers templates/editor.tera`
3. Run `./gradlew runIde` to test in a sandbox IDE
4. Verify changes visually
5. Update `CHANGELOG.md` under the `[Unreleased]` section
6. Commit the template changes only (generated files are gitignored)

## Conventions

### Commit messages

Uses [Conventional Commits](https://www.conventionalcommits.org/) with scopes:

```
<type>(<scope>): <description>
```

Common patterns from history:
- `docs: update changelog`
- `chore: bump version to v3.5.3`
- `chore(deps): update <dependency>`
- `build: add support for IntelliJ 2026.1`
- `fix(ui): description of UI fix`
- `ci(build): description of CI change`

### Code style

Defined in `.editorconfig`:
- UTF-8, LF line endings
- 2-space indentation (default)
- Trim trailing whitespace (except markdown)
- Insert final newline

### Changelog format

Uses [keep-a-changelog](https://keepachangelog.com/) style in `CHANGELOG.md`:
- Categories: Added, Changed, Deprecated, Removed, Fixed, Security
- Item prefix: `-`
- Version header regex: `\d\.\d+\.\d+`
- Unreleased section: `[Unreleased]`

### Versioning

Semantic versioning (`MAJOR.MINOR.PATCH`). Version is defined in `gradle.properties` as `pluginVersion`.

## CI/CD

### Build workflow (`.github/workflows/build.yml`)

Runs on: push to `main` or PRs (filtered to `src/`, `templates/`, `gradle.properties`, `*.gradle.kts`).

Steps: Setup Java 21 + Whiskers → Generate themes → Build plugin → Upload JAR artifact.

### Publish workflow (`.github/workflows/publish.yml`)

Triggered by: push of tags matching `v*`.

Steps: Generate themes → Patch changelog → Build → Publish to JetBrains Marketplace → Create GitHub draft release → Auto-commit changelog update to main.

Required secrets: `JETBRAINS_MARKETPLACE_TOKEN`, `CERTIFICATE_CHAIN`, `PRIVATE_KEY`, `PRIVATE_KEY_PASSWORD`.

## Important Notes for AI Assistants

1. **Do not edit files in `src/main/resources/themes/`** — they are generated and gitignored. Edit `templates/*.tera` instead.
2. **No Kotlin/Java source code exists** — this is purely a theme plugin defined by templates and metadata.
3. **Whiskers must be installed** to generate themes. Without it, you cannot build the full plugin.
4. **`plugin.xml`** registers all theme providers and color schemes — update it if adding new flavors or variants.
5. **`gradle.properties`** is the single source for version, IDE compatibility range, and platform configuration.
6. **Template syntax** uses Tera (Jinja2-like) with Whiskers extensions for color manipulation (`mix`, `mod`, `get`).
7. **Latte is the only light flavor** — template logic branches on `flavor.light` for contrast adjustments.
8. **Accent color is `mauve`** throughout both templates.
