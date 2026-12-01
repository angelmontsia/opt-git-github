# Git i GitHub: treball en equip i CI/CD

Materials de pràctiques de Git i GitHub per a 1r de GS d'Informàtica. Comencen pel treball en equip amb branques i *pull requests* i acaben automatitzant les proves i la publicació d'una web amb **GitHub Actions**.

## Pràctiques i guies

| # | Document | Tipus | De què va |
|---|----------|-------|-----------|
| 1 | [Guia de GitHub en equip](guia_github_equip.md) | Pràctica guiada | Repositori compartit, col·laboradors, branques, commits, conflictes, *pull requests* i *merge*. Inclou un exemple d'equip de 3 persones que desenvolupa una web. |
| 2 | [Què vol dir rebasar una branca](explicacio_rebase.md) | Material de suport | Com llegir els esquemes de commits, diferències entre *merge*, *rebase* i *fast-forward*, i què fer quan Git diu que les branques han divergit. |
| 3 | [Manual tècnic de CI/CD](Manual%20t%C3%A8cnic%20de%20CI%20CD.md) | Pràctica avaluable | Pipeline amb GitHub Actions que passa els tests (Jest), fa el *build* i desplega una web a GitHub Pages. Inclou checklist de lliurament i rúbrica. |

Ordre recomanat: **1 → 2 → 3**. La pràctica de CI/CD dona per fet que ja saps treballar amb branques i *pull requests*.

## Què necessites

- Un compte a [GitHub](https://github.com).
- [Git](https://git-scm.com/downloads) instal·lat i configurat (`git config --global user.name` i `user.email`).
- Un editor de codi, per exemple VS Code.
- Per a la pràctica de CI/CD, també [Node.js](https://nodejs.org) (versió 22 o superior).

Recomanat: que les branques noves es diguin `main` per defecte.

```bash
git config --global init.defaultBranch main
```

## Lliurament de la pràctica de CI/CD

Cal lliurar:

1. L'**URL de GitHub Pages** de la vostra web (`https://USUARI.github.io/NOM-DEL-REPO/`).
2. L'**enllaç al *pull request*** final, amb la CI en verd i la revisió feta.

La checklist completa i la rúbrica són a les seccions 9 i 10 del [manual](Manual%20t%C3%A8cnic%20de%20CI%20CD.md).

## Si alguna cosa no funciona

- Problemes amb `git pull` o branques divergents: [explicació del rebase](explicacio_rebase.md).
- El pipeline no s'executa o surt vermell: secció 7 del [manual de CI/CD](Manual%20t%C3%A8cnic%20de%20CI%20CD.md#7-verificació-ràpida--troubleshooting).
