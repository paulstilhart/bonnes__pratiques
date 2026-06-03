---
title: Workflow Git
layout: default
nav_order: 4
parent: Docs
---

# Workflow Git

Conventions de branches, commits et nommage utilisées sur tous les projets.

---

## Branches

```
main          # production — jamais de commit direct
develop       # branche de travail principale
feature/xxx   # nouvelle fonctionnalité
fix/xxx       # correction de bug
chore/xxx     # maintenance, mise à jour de dépendances
```

---

## Commits

Format : `type(scope): description courte`

```bash
feat(button): add secondary variant
fix(nav): correct mobile dropdown z-index
chore(deps): update sass to 1.77
style(card): fix spacing on mobile
refactor(form): extract input mixin
docs(readme): update setup instructions
```

**Types**

| Type | Usage |
|---|---|
| `feat` | nouvelle fonctionnalité |
| `fix` | correction de bug |
| `style` | CSS/SCSS sans impact fonctionnel |
| `refactor` | réécriture sans changement de comportement |
| `chore` | maintenance, dépendances |
| `docs` | documentation uniquement |

---

## Workflow type

```bash
# Partir de develop
git checkout develop
git pull

# Créer une branche
git checkout -b feature/card-component

# Travailler, commiter
git add .
git commit -m "feat(card): add card component with featured variant"

# Merger dans develop
git checkout develop
git merge feature/card-component

# Supprimer la branche
git branch -d feature/card-component
```

---

## Corrections courantes

```bash
# Modifier le dernier commit (message ou fichiers oubliés)
git commit --amend

# Annuler les dernières modifs non commitées
git checkout -- .

# Revenir à un commit précédent (sans perdre les fichiers)
git reset --soft HEAD~1

# Stash — mettre de côté des modifs en cours
git stash
git stash pop
```
