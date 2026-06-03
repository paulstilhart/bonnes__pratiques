---
title: Brief designeuse
layout: default
nav_order: 2
parent: Docs
---

# Brief designeuse

Ce brief est à partager à chaque début de projet avec la designeuse. Il garantit que le fichier Figma livré est directement exploitable pour l'intégration via MCP Figma.

---

## 1. Variables de design

Toutes les valeurs récurrentes doivent être définies en **variables Figma** — pas de valeurs en dur dans les layers.

**Couleurs**
```
color/primary
color/secondary
color/text
color/text-light
color/background
color/border
```

**Typographie**
```
font/size/xs   → 12px
font/size/sm   → 14px
font/size/md   → 16px
font/size/lg   → 20px
font/size/xl   → 24px
font/size/2xl  → 32px

font/weight/regular → 400
font/weight/medium  → 500
font/weight/bold    → 700
```

**Espacements**
```
spacing/xs  → 4px
spacing/sm  → 8px
spacing/md  → 16px
spacing/lg  → 24px
spacing/xl  → 32px
spacing/2xl → 48px
```

---

## 2. Composants

Tous les éléments répétés doivent être des **composants Figma**, nommés en anglais avec une hiérarchie claire :

```
Button/Primary
Button/Secondary
Button/Ghost

Card/Default
Card/Featured
Card/Horizontal

Nav/Desktop
Nav/Mobile

Form/Input
Form/Textarea
Form/Checkbox
```

La convention `Composant/Variante` est importante — elle se traduit directement en classes BEM.

**À éviter :** layers nommés `Frame 247`, `Rectangle 3`, `Group`

---

## 3. Auto-layout

Utilise l'**auto-layout sur tous les composants** — pas de positionnement absolu sauf cas exceptionnel.

| Figma | CSS généré |
|---|---|
| Auto-layout horizontal | `display: flex; flex-direction: row` |
| Auto-layout vertical | `display: flex; flex-direction: column` |
| Gap | `gap` |
| Padding | `padding` |

---

## 4. Nommage des layers

Dans chaque composant, nomme les layers de manière sémantique :

```
✅ icon, label, wrapper, image, title, description, badge
❌ Frame 12, Group 4, Rectangle
```

---

## 5. Grille et breakpoints

| | Mobile | Desktop |
|---|---|---|
| Largeur | 375px | 1440px |
| Colonnes | 4 | 12 |
| Gouttière | 16px | 24px |
| Marges | 16px | 80px |

---

## 6. Assets

- **Icônes** → SVG, nommées en kebab-case (`arrow-right`, `close`, `menu`)
- **Images** → placeholders suffisent dans Figma
- **Illustrations** → SVG de préférence, PNG si complexe

---

## 7. Livrables attendus

- Fichier Figma en **Dev Mode** activé
- Maquettes **desktop + mobile** pour chaque page
- Un **composant par usage** (pas de duplication manuelle)
- Variables renseignées avant livraison
