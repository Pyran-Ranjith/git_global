# set customer color other than bootstrap colors like bg-danger

You can use a **custom color** with inline CSS or a custom class. Here are several ways:

## Method 1: Inline Style (Quickest)

```html
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #6f42c1;">
```

## Method 2: Custom CSS Class (Recommended)

```html
<style>
    .navbar-custom {
        background-color: #6f42c1 !important; /* Purple */
    }
</style>

<nav class="navbar navbar-expand-lg navbar-dark navbar-custom rounded-3 shadow">
```

## Method 3: CSS Variable (Modern)

```html
<style>
    .navbar-custom {
        --bs-navbar-bg: #6f42c1;
        background-color: var(--bs-navbar-bg) !important;
    }
</style>

<nav class="navbar navbar-expand-lg navbar-dark navbar-custom rounded-3 shadow">
```

## Popular Custom Color Examples:

```html
<!-- Purple -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #6f42c1;">

<!-- Teal -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #20c997;">

<!-- Orange -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #fd7e14;">

<!-- Maroon -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #800000;">

<!-- Navy -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #001f3f;">

<!-- Custom Brand Color -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #2c3e50;">
```

## Method 4: With Gradient (Nice Look)

```html
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" 
     style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">
```

## Method 5: Using Hex, RGB, or HSL

```html
<!-- Hex -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: #4a90d9;">

<!-- RGB -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: rgb(74, 144, 217);">

<!-- RGBA (with transparency) -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: rgba(74, 144, 217, 0.9);">

<!-- HSL -->
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" style="background-color: hsl(210, 65%, 57%);">
```

## Method 6: Complete Header with Custom Color

```html
<?php
global $conn;
require_once __DIR__ . '/config.php';
?>
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Dashboard</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

    <style>
        /* Custom navbar color */
        .navbar-custom {
            background-color: #2c3e50 !important; /* Custom dark blue-gray */
        }
        .navbar-custom .nav-link {
            color: #ecf0f1 !important;
        }
        .navbar-custom .nav-link:hover {
            color: #3498db !important;
        }
        .navbar-custom .navbar-brand {
            color: #ecf0f1 !important;
        }
    </style>
</head>
<body>

<div class="container mt-3" id="top">
    <nav class="navbar navbar-expand-lg navbar-dark navbar-custom rounded-3 shadow">
        <div class="container-fluid">
            <a class="navbar-brand" href="<?= $base_url_root ?>/dashboard.php">
                <i class="fas fa-database"></i> Root - Dashboard
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item">
                        <a class="nav-link" href="<?= $base_url_root ?>/dashboard.php">
                            <i class="fas fa-home"></i> Home
                        </a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>
</div>
```

## Method 7: External CSS File (Best for Large Projects)

**styles.css:**
```css
.navbar-custom {
    background-color: #6f42c1 !important;
}

.navbar-custom .nav-link {
    color: #ffffff !important;
}

.navbar-custom .nav-link:hover {
    color: #ffd700 !important;
}
```

**header.php:**
```html
<link rel="stylesheet" href="<?= $base_url_root ?>/assets/css/styles.css">
<nav class="navbar navbar-expand-lg navbar-dark navbar-custom rounded-3 shadow">
```

## ⚠️ Important: Why `!important`?

Bootstrap classes like `bg-danger` have high specificity, so `!important` ensures your custom color overrides them:

```css
/* ❌ Without !important - may not work */
.navbar-custom {
    background-color: #6f42c1;
}

/* ✅ With !important - always works */
.navbar-custom {
    background-color: #6f42c1 !important;
}
```

## Recommended Color Palette:

| Color Name | Hex Code | Preview |
|------------|----------|---------|
| Purple | `#6f42c1` | 🟣 |
| Teal | `#20c997` | 🟢 |
| Orange | `#fd7e14` | 🟠 |
| Navy | `#001f3f` | 🔵 |
| Maroon | `#800000` | 🔴 |
| Dark Green | `#1e5631` | 🟢 |
| Slate | `#2c3e50` | ⬛ |
| Indigo | `#4b0082` | 🟣 |
| Crimson | `#dc143c` | 🔴 |
| Gold | `#d4af37` | 🟡 |

## Quick Copy-Paste for Your Code:

```html
<nav class="navbar navbar-expand-lg navbar-dark rounded-3 shadow" 
     style="background-color: #2c3e50;">
```

**Replace `#2c3e50`** with any hex color you want! 🎨

## Test Colors Online:
- https://coolors.co/
- https://colorhunt.co/
- https://www.color-hex.com/

**Bottom line:** Remove `bg-danger` and use either `style="background-color: #yourcolor;"` or a custom CSS class with `!important`.