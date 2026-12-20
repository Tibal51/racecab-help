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
