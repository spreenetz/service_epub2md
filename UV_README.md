# Aktualisierung der `pyproject.toml` für `epub2md`

Diese Anleitung beschreibt, wie du die `pyproject.toml` (inklusive Lockfile und virtueller Umgebung) für das Projekt **epub2md** aktualisierst – mit **`uv`**, manuell sowie im CI-Workflow.

## 1. Workflow mit `uv`

`pip` schreibt Änderungen nicht selbst in die `pyproject.toml` zurück. Mit `uv` bleiben Deklaration (`pyproject.toml`), Lockfile (`uv.lock`) und Umgebung (`.venv`) synchron.

### Abhängigkeiten hinzufügen oder entfernen

```bash
# Laufzeit-Abhängigkeiten ergänzen
uv add ebooklib beautifulsoup4 markdownify

# Dev-Tools in eine eigene Gruppe aufnehmen
uv add --dev pytest ruff

# Paket wieder entfernen
uv remove markdownify
```

### Versionen aktualisieren

```bash
# Lockfile auf neuere zulässige Versionen anheben
uv lock --upgrade

# Umgebung (.venv) und Paket mit dem Lockfile abgleichen
uv sync
```

### Einzelnes Paket aktualisieren

```bash
uv lock --upgrade-package ebooklib
uv sync
```

## 2. Manuelle Anpassungen an der `pyproject.toml`

Folgende Abschnitte werden typischerweise direkt gepflegt:

- `[project.scripts]`: Entrypoint `epub2md = "epub2md.cli:main"`
- `[tool.setuptools.packages.find]`: Bei `src/`-Layout `where = ["src"]` und `include = ["epub2md*"]`
- `[project]`: `requires-python` sowie Versionsangaben/Metadaten

Nach manuellen Änderungen immer neu synchronisieren:

```bash
uv sync
```

## 3. Referenz-Konfiguration

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "epub2md"
version = "0.2.0"
description = "Liest EPUB-E-Books programmatisch aus und konvertiert sie nach Markdown."
readme = "README.md"
requires-python = ">=3.10"
dependencies = [
    "ebooklib>=0.18",
    "beautifulsoup4>=4.12",
    "markdownify>=0.12",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0",
    "ruff>=0.4",
]

[project.scripts]
epub2md = "epub2md.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
include = ["epub2md*"]
```

## 4. Prüfung nach dem Update

```bash
uv run epub2md --help
uv run ruff check src
uv run pytest
```

## 5. CI und Automatisierung

- In CI-Pipelines reproduzierbar synchronisieren:

```bash
uv sync --frozen
```

- Für automatische Dependency-PRs im Repository Dependabot oder Renovate einsetzen.
