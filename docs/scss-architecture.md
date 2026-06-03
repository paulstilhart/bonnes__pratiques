---
title: Architecture SCSS
layout: default
nav_order: 3
parent: Docs
---

# Architecture SCSS

Convention BEM + structure de fichiers utilisée sur tous les projets.

---

## Structure des fichiers

```
src/
└── scss/
    ├── abstracts/
    │   ├── _tokens.scss      # variables (couleurs, typo, espacements)
    │   ├── _mixins.scss      # mixins réutilisables
    │   └── _functions.scss   # fonctions SCSS
    ├── base/
    │   ├── _reset.scss       # reset CSS
    │   └── _typography.scss  # styles typographiques globaux
    ├── components/
    │   ├── _button.scss
    │   ├── _card.scss
    │   └── _form.scss
    ├── layout/
    │   ├── _header.scss
    │   ├── _footer.scss
    │   └── _grid.scss
    └── main.scss             # point d'entrée, imports uniquement
```

---

## Conventions BEM

```scss
// Bloc
.card { }

// Élément
.card__title { }
.card__image { }
.card__body { }

// Modificateur
.card--featured { }
.card--horizontal { }

// Élément d'un modificateur — on ne chaîne pas
// ❌ .card--featured__title
// ✅ .card--featured .card__title
```

---

## Tokens

```scss
// _tokens.scss
// Couleurs
$color-primary:     #3D5AF1;
$color-secondary:   #F15A3D;
$color-text:        #1A1A1A;
$color-text-light:  #6B7280;
$color-background:  #FFFFFF;
$color-border:      #E5E7EB;

// Typographie
$font-size-xs:   12px;
$font-size-sm:   14px;
$font-size-md:   16px;
$font-size-lg:   20px;
$font-size-xl:   24px;
$font-size-2xl:  32px;

// Espacements
$spacing-xs:   4px;
$spacing-sm:   8px;
$spacing-md:   16px;
$spacing-lg:   24px;
$spacing-xl:   32px;
$spacing-2xl:  48px;

// Breakpoints
$bp-mobile:   375px;
$bp-tablet:   768px;
$bp-desktop:  1440px;
```

---

## Mixin responsive

```scss
// _mixins.scss
@mixin mobile {
  @media (max-width: 767px) { @content; }
}

@mixin tablet {
  @media (min-width: 768px) and (max-width: 1199px) { @content; }
}

@mixin desktop {
  @media (min-width: 1200px) { @content; }
}

// Usage
.card {
  padding: $spacing-md;

  @include desktop {
    padding: $spacing-lg;
  }
}
```

---

## Compilation

```bash
# Watch
sass --watch src/scss/main.scss:dist/style.css

# Build
sass src/scss/main.scss dist/style.css --style=compressed
```

Ou via Vite si le projet le justifie.
