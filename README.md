<!-- Replace this path after adding your own banner image -->
<img src="Visuals/PangolinGlassBanner.png" alt="Pangolin Glass banner for Jellyfin">

# 🐾 Pangolin Glass

Pangolin Glass is a custom CSS theme for Jellyfin based on [GlassFin](https://github.com/KBH-Reeper/GlassFin), with selected features and ideas from [ElegantFin](https://github.com/lscambo13/ElegantFin).

The theme keeps the glass-style look of GlassFin while changing the layout, navigation, media presentation, and other UI elements to better match how I want Jellyfin to look and work. This is a personal customization project and will continue to change as I test new ideas.

<div align="center" style="display: flex; gap: 5px; justify-content: center;">
  <a href="https://github.com/NickR240/Pangolin-Glass/releases/latest">
    <img src="https://img.shields.io/github/v/release/NickR240/Pangolin-Glass?label=Latest%20Release&labelColor=555555&style=for-the-badge" alt="Latest Release">
  </a>
  <a href="https://github.com/NickR240/Pangolin-Glass/stargazers">
    <img src="https://img.shields.io/github/stars/NickR240/Pangolin-Glass?label=Stars&labelColor=555555&style=for-the-badge" alt="GitHub Stars">
  </a>
</div>

## Credits

Pangolin Glass is based on work from the following projects:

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

Pangolin Glass is currently a work in progress. Some sections may still use GlassFin defaults while other parts are replaced or adjusted.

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
| Login | <img src="Visuals/Desktop/Login.png" alt="Pangolin Glass login page"> |
| Home | <img src="Visuals/Desktop/Home.png" alt="Pangolin Glass home screen"> |
| Navigation | <img src="Visuals/Desktop/Navigation.png" alt="Pangolin Glass navigation menu"> |
| Movies | <img src="Visuals/Desktop/Movies.png" alt="Pangolin Glass movies page"> |
| TV Shows | <img src="Visuals/Desktop/TVShows.png" alt="Pangolin Glass TV shows page"> |
| Item Details | <img src="Visuals/Desktop/ItemDetails.png" alt="Pangolin Glass item details page"> |

</details>

### Mobile Screenshots

Add updated screenshots to `Visuals/Mobile/` and replace the placeholder paths below.

<details>
  <summary>📱 <i>Mobile</i></summary>

| Page | Preview |
| --- | --- |
| Login | <img src="Visuals/Mobile/Login.jpg" alt="Pangolin Glass mobile login page"> |
| Home | <img src="Visuals/Mobile/Home.jpg" alt="Pangolin Glass mobile home screen"> |
| Navigation | <img src="Visuals/Mobile/Navigation.jpg" alt="Pangolin Glass mobile navigation menu"> |
| Movies | <img src="Visuals/Mobile/Movies.jpg" alt="Pangolin Glass mobile movies page"> |
| Item Details | <img src="Visuals/Mobile/ItemDetails.jpg" alt="Pangolin Glass mobile item details page"> |
| Active Stream | <img src="Visuals/Mobile/ActiveStream.jpg" alt="Pangolin Glass mobile active stream"> |

</details>

---

## Installation

### Development Version



```css
@import url("https://cdn.jsdelivr.net/gh/NickR240/Pangolin-Glass@main/Theme/Pangolin-Glass.css");
```

### Latest Release

Use this after releases and versioned theme files are set up.

```css
@import url("https://cdn.jsdelivr.net/gh/NickR240/Pangolin-Glass@latest/Theme/Pangolin-Glass.css");
```

### Install in Jellyfin

1. Open the Jellyfin dashboard.
2. Select **Branding** from the dashboard menu.
3. Paste the import line into the **Custom CSS code** box.
4. Click **Save**.
5. Refresh Jellyfin. A browser cache clear may be needed after larger updates.

### Remove the Theme

Remove the Pangolin Glass import line from the Jellyfin Custom CSS box and save the changes.

---

## Plugin Styling

### Media Bar

Requires the [Media Bar plugin](https://github.com/IAmParadox27/jellyfin-plugin-media-bar).

Media Bar styling may be included in the main theme or kept in a separate file depending on how the project develops.

```css
@import url("https://cdn.jsdelivr.net/gh/NickR240/Pangolin-Glass@main/Theme/Plugins/MediaBar.css");
```

Remove this import line to disable only the Media Bar styling.

### Jellyfin Enhanced

Pangolin Glass is intended to be used with selected Jellyfin Enhanced features. Styling for those features will be added as needed.

The Jellyfin Enhanced plugin is available from [n00bcodr/Jellyfin-Enhanced](https://github.com/n00bcodr/Jellyfin-Enhanced).

---

## Optional Customizations

Optional modules can be placed in separate CSS files so features can be enabled or disabled without editing the main theme.

Suggested structure:

```text
Theme/
├── Pangolin-Glass.css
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
@import url("https://cdn.jsdelivr.net/gh/NickR240/Pangolin-Glass@main/Theme/Options/PosterButtons.css");
```

---

## Tested On

- Jellyfin Server 10.11.x
- Google Chrome
- Jellyfin mobile applications

More clients and versions will be added after testing.

---

## Notes

- Pangolin Glass is not an official Jellyfin theme.
- This project is mainly made for my own Jellyfin setup, but others can use or modify it.
- Some styling may depend on Jellyfin plugins or specific plugin settings.
- Jellyfin updates can change CSS selectors and temporarily break parts of the theme.
- Development versions may contain unfinished or inconsistent styling.

---

## License and Attribution

Before publishing, review the licenses used by GlassFin, ElegantFin, and any other projects whose code is included. Keep their copyright notices, license files, and attribution where required.
