<!-- Replace this path after adding your own banner image -->
<img src="Visuals/PangolinPrimeBanner.png" alt="Pangolin Prime banner for Jellyfin">

# 🐾 Pangolin Prime

Pangolin Prime is a custom CSS theme for Jellyfin based on [GlassFin](https://github.com/KBH-Reeper/GlassFin), with selected features and ideas from [ElegantFin](https://github.com/lscambo13/ElegantFin).

The theme keeps the glass-style look of GlassFin while changing the layout, navigation, media presentation, and other UI elements to better match how I want Jellyfin to look and work. This is a personal customization project and will continue to change as I test new ideas.

<div align="center" style="display: flex; gap: 5px; justify-content: center;">
  <!-- Replace YOUR-GITHUB-USERNAME and Pangolin-Prime after creating the repository -->
  <a href="https://github.com/YOUR-GITHUB-USERNAME/Pangolin-Prime/releases/latest">
    <img src="https://img.shields.io/github/v/release/YOUR-GITHUB-USERNAME/Pangolin-Prime?label=Latest%20Release&labelColor=555555&style=for-the-badge" alt="Latest Release">
  </a>
  <a href="https://github.com/YOUR-GITHUB-USERNAME/Pangolin-Prime/stargazers">
    <img src="https://img.shields.io/github/stars/YOUR-GITHUB-USERNAME/Pangolin-Prime?label=Stars&labelColor=555555&style=for-the-badge" alt="GitHub Stars">
  </a>
</div>

## Credits

Pangolin Prime is based on work from the following projects:

- [GlassFin](https://github.com/KBH-Reeper/GlassFin), created by [KBH-Reeper](https://github.com/KBH-Reeper)
- [ElegantFin](https://github.com/lscambo13/ElegantFin), created by [lscambo13](https://github.com/lscambo13)

Additional code, styling, or ideas taken from these projects remain credited to their original creators and contributors.

## Optimized For

<img src="https://img.shields.io/badge/Jellyfin%20Version-10.11.x-AA5CC3?logo=jellyfin&logoColor=00A4DC&labelColor=black" alt="Jellyfin Version">

> Compatibility may change while the theme is being developed.

---

## Features

- Glass-style interface based on GlassFin
- Selected layout and UI ideas from ElegantFin
- Customized home screen and media presentation
- Cleaner navigation and menus
- Updated buttons, hover effects, shadows, and animations
- Reduced unnecessary screen clutter
- Styling for desktop and mobile layouts
- Optional styling for supported Jellyfin plugins
- Additional changes based on my own Jellyfin setup and preferences

---

## Current Status

Pangolin Prime is currently a work in progress. Some sections may still use GlassFin defaults while other parts are replaced or adjusted.

Changes may include:

- Reworking the home screen layout
- Adjusting poster and card sizing
- Changing navigation placement and behavior
- Updating item detail pages
- Improving Media Bar integration
- Adjusting spacing, transparency, blur, and shadows
- Removing elements I do not use
- Adding selected ElegantFin features where they fit the design
- Improving consistency between desktop and mobile

---

## Theme Demonstration

**Jellyfin Version:** 10.11.x

### Plugins Used With This Setup

- [Media Bar](https://github.com/IAmParadox27/jellyfin-plugin-media-bar) by IAmParadox27
- [Jellyfin Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced) by n00bcodr

Other plugins may be added as the project develops.

### Desktop Screenshots

Add updated screenshots to `Visuals/Desktop/` and replace the placeholder paths below.

<details>
  <summary>🖥️ <i>Desktop</i></summary>

| Page | Preview |
| --- | --- |
| Login | <img src="Visuals/Desktop/Login.png" alt="Pangolin Prime login page"> |
| Home | <img src="Visuals/Desktop/Home.png" alt="Pangolin Prime home screen"> |
| Navigation | <img src="Visuals/Desktop/Navigation.png" alt="Pangolin Prime navigation menu"> |
| Movies | <img src="Visuals/Desktop/Movies.png" alt="Pangolin Prime movies page"> |
| TV Shows | <img src="Visuals/Desktop/TVShows.png" alt="Pangolin Prime TV shows page"> |
| Item Details | <img src="Visuals/Desktop/ItemDetails.png" alt="Pangolin Prime item details page"> |

</details>

### Mobile Screenshots

Add updated screenshots to `Visuals/Mobile/` and replace the placeholder paths below.

<details>
  <summary>📱 <i>Mobile</i></summary>

| Page | Preview |
| --- | --- |
| Login | <img src="Visuals/Mobile/Login.jpg" alt="Pangolin Prime mobile login page"> |
| Home | <img src="Visuals/Mobile/Home.jpg" alt="Pangolin Prime mobile home screen"> |
| Navigation | <img src="Visuals/Mobile/Navigation.jpg" alt="Pangolin Prime mobile navigation menu"> |
| Movies | <img src="Visuals/Mobile/Movies.jpg" alt="Pangolin Prime mobile movies page"> |
| Item Details | <img src="Visuals/Mobile/ItemDetails.jpg" alt="Pangolin Prime mobile item details page"> |
| Active Stream | <img src="Visuals/Mobile/ActiveStream.jpg" alt="Pangolin Prime mobile active stream"> |

</details>

---

## Installation

### Development Version

Replace `YOUR-GITHUB-USERNAME` with your GitHub username after the repository is created.

```css
@import url("https://cdn.jsdelivr.net/gh/YOUR-GITHUB-USERNAME/Pangolin-Prime@main/Theme/Pangolin-Prime.css");
```

### Latest Release

Use this after releases and versioned theme files are set up.

```css
@import url("https://cdn.jsdelivr.net/gh/YOUR-GITHUB-USERNAME/Pangolin-Prime@latest/Theme/Pangolin-Prime.css");
```

### Install in Jellyfin

1. Open the Jellyfin dashboard.
2. Select **Branding** from the dashboard menu.
3. Paste the import line into the **Custom CSS code** box.
4. Click **Save**.
5. Refresh Jellyfin. A browser cache clear may be needed after larger updates.

### Remove the Theme

Remove the Pangolin Prime import line from the Jellyfin Custom CSS box and save the changes.

---

## Plugin Styling

### Media Bar

Requires the [Media Bar plugin](https://github.com/IAmParadox27/jellyfin-plugin-media-bar).

Media Bar styling may be included in the main theme or kept in a separate file depending on how the project develops.

```css
@import url("https://cdn.jsdelivr.net/gh/YOUR-GITHUB-USERNAME/Pangolin-Prime@main/Theme/Plugins/MediaBar.css");
```

Remove this import line to disable only the Media Bar styling.

### Jellyfin Enhanced

Pangolin Prime is intended to be used with selected Jellyfin Enhanced features. Styling for those features will be added as needed.

The Jellyfin Enhanced plugin is available from [n00bcodr/Jellyfin-Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced).

---

## Optional Customizations

Optional modules can be placed in separate CSS files so features can be enabled or disabled without editing the main theme.

Suggested structure:

```text
Theme/
├── Pangolin-Prime.css
├── Plugins/
│   ├── MediaBar.css
│   └── JellyfinEnhanced.css
└── Options/
    ├── PosterButtons.css
    ├── Badges.css
    ├── SquareActorPosters.css
    └── CompactLayout.css
```

Example optional import:

```css
@import url("https://cdn.jsdelivr.net/gh/YOUR-GITHUB-USERNAME/Pangolin-Prime@main/Theme/Options/PosterButtons.css");
```

---

## Tested On

- Jellyfin Server 10.11.x
- Google Chrome
- Jellyfin mobile applications

More clients and versions will be added after testing.

---

## Notes

- Pangolin Prime is not an official Jellyfin theme.
- This project is mainly made for my own Jellyfin setup, but others can use or modify it.
- Some styling may depend on Jellyfin plugins or specific plugin settings.
- Jellyfin updates can change CSS selectors and temporarily break parts of the theme.
- Development versions may contain unfinished or inconsistent styling.

---

## License and Attribution

Before publishing, review the licenses used by GlassFin, ElegantFin, and any other projects whose code is included. Keep their copyright notices, license files, and attribution where required.
