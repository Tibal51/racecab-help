# Aide Racecab

Site d'aide et wiki de Racecab, construit avec [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) et publié sur GitHub Pages.

## Modifier le contenu

Les pages sont des fichiers Markdown dans `docs/fr/` (français) et `docs/en/` (anglais). Le menu se règle dans `mkdocs.yml` (section `nav`).
Chaque push sur `main` republie le site automatiquement.

## Aperçu en local

```bash
pip install mkdocs-material mkdocs-static-i18n
mkdocs serve
```

## Avant le lancement

Le site est pour l'instant exclu des moteurs de recherche (balise `noindex` dans `overrides/main.html`). Au lancement, supprime le bloc `extrahead` de ce fichier. Le bandeau « en construction » est le bloc `announce` du même fichier.
