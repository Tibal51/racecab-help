# FAQ Racecab

FAQ Racecab, par rubriques thématiques (français et anglais), construite avec [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) et publié sur GitHub Pages.

## Modifier le contenu

Chaque rubrique de la FAQ est un fichier Markdown dans `docs/fr/` (français) et `docs/en/` (anglais), avec le même nom de fichier dans les deux langues. Une question s'écrit en bloc `??? question "..."`.

L'ancienne version du site (assistant et pages par borne) est archivée dans `archive/site-v1/`. Le menu se règle dans `mkdocs.yml` (section `nav`).
Chaque push sur `main` republie le site automatiquement.

## Aperçu en local

```bash
pip install mkdocs-material mkdocs-static-i18n
mkdocs serve
```

## Avant le lancement

Le site est pour l'instant exclu des moteurs de recherche (balise `noindex` dans `overrides/main.html`). Au lancement, supprime le bloc `extrahead` de ce fichier. Le bandeau « en construction » est le bloc `announce` du même fichier.
