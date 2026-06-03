---
title: Setup WordPress
layout: default
nav_order: 5
parent: Docs
---

# Setup WordPress

Environnement local et structure du thème starter.

---

## Environnement local

**Option recommandée : Local by Flywheel**
- Télécharger sur [localwp.com](https://localwp.com)
- Créer un nouveau site en quelques clics
- PHP + MySQL + SSL local inclus

**Alternative : Docker**
```bash
# docker-compose.yml minimal
version: '3'
services:
  wordpress:
    image: wordpress
    ports: ["8080:80"]
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: root
  db:
    image: mysql:5.7
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_ROOT_PASSWORD: root
```

---

## Structure du thème starter

```
mon-theme/
├── src/
│   └── scss/
│       ├── abstracts/
│       ├── base/
│       ├── components/
│       └── main.scss
├── dist/
│   └── style.css
├── assets/
│   ├── images/
│   ├── fonts/
│   └── icons/
├── template-parts/
│   ├── content.php
│   └── content-page.php
├── functions.php
├── header.php
├── footer.php
├── index.php
├── page.php
├── single.php
├── archive.php
├── 404.php
├── style.css          # en-tête WP obligatoire
└── package.json
```

---

## style.css — en-tête obligatoire

```css
/*
Theme Name: Mon Theme
Theme URI: https://monsite.fr
Author: Paul Stilhart — althart
Author URI: https://althart.fr
Description: Thème custom
Version: 1.0.0
License: GNU General Public License v2 or later
Text Domain: mon-theme
*/
```

---

## functions.php — base

```php
<?php

// Enqueue styles et scripts
function mon_theme_enqueue() {
  wp_enqueue_style(
    'mon-theme-style',
    get_template_directory_uri() . '/dist/style.css',
    [],
    '1.0.0'
  );

  wp_enqueue_script(
    'mon-theme-script',
    get_template_directory_uri() . '/assets/js/main.js',
    [],
    '1.0.0',
    true
  );
}
add_action('wp_enqueue_scripts', 'mon_theme_enqueue');

// Supports WP
function mon_theme_setup() {
  add_theme_support('title-tag');
  add_theme_support('post-thumbnails');
  add_theme_support('html5', ['search-form', 'comment-form', 'gallery']);

  register_nav_menus([
    'primary' => 'Menu principal',
    'footer'  => 'Menu footer',
  ]);
}
add_action('after_setup_theme', 'mon_theme_setup');
```

---

## Correspondance Eleventy → WordPress

| Eleventy | WordPress |
|---|---|
| `_includes/header.html` | `header.php` |
| `_includes/footer.html` | `footer.php` |
| `_layouts/base.html` | `index.php` |
| `{{ title }}` | `<?php the_title() ?>` |
| `{{ content }}` | `<?php the_content() ?>` |
| Données JSON/Markdown | Base de données WP |

---

## Compilation SCSS

```bash
# package.json
{
  "scripts": {
    "watch": "sass --watch src/scss/main.scss:dist/style.css",
    "build": "sass src/scss/main.scss dist/style.css --style=compressed"
  }
}
```

---

## Déploiement

1. Exporter la BDD locale (phpMyAdmin ou WP CLI)
2. Uploader les fichiers du thème via FTP ou Git
3. Importer la BDD sur le serveur
4. Mettre à jour `wp-config.php` avec les infos de la BDD de prod
5. Mettre à jour les URLs via WP CLI : `wp search-replace 'localhost:10000' 'monsite.fr'`
