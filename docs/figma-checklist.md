---
title: Checklist Figma
layout: default
nav_order: 6
parent: Docs
---

# Checklist Figma

À valider avant de commencer l'intégration d'une maquette.

---

## Variables

- [ ] Toutes les couleurs sont en variables (`color/primary`, etc.)
- [ ] Toutes les tailles de police sont en variables (`font/size/md`, etc.)
- [ ] Tous les espacements sont en variables (`spacing/md`, etc.)
- [ ] Aucune valeur en dur dans les layers

## Composants

- [ ] Tous les éléments répétés sont des composants
- [ ] Nommage en anglais avec hiérarchie (`Button/Primary`)
- [ ] Aucun layer nommé `Frame xxx`, `Rectangle`, `Group`
- [ ] Les variantes sont définies dans le panel Variants

## Layout

- [ ] Auto-layout sur tous les composants
- [ ] Pas de positionnement absolu sauf exception justifiée
- [ ] Les gaps et paddings utilisent les variables d'espacement

## Responsive

- [ ] Maquette desktop (1440px) livrée
- [ ] Maquette mobile (375px) livrée
- [ ] Grille définie pour les deux breakpoints

## Assets

- [ ] Icônes en SVG, nommées en kebab-case
- [ ] Images en placeholder ou livrées séparément
- [ ] Fonts disponibles (Google Fonts ou fichiers fournis)

## Dev Mode

- [ ] Dev Mode activé sur le fichier
- [ ] Accès partagé avec le développeur
- [ ] Annotations sur les interactions si nécessaire
