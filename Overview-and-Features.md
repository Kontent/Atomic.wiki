https://www.kontentdesign.com

https://atomic.kontentdesign.com

Atomic is a flexible, open-source template for Joomla 4, 5, and 6. It provides a minimal, Bootstrap 5-based starting point with extensive configuration options — no code editing required for most customizations.

- **Demo:** [atomic.kontentdesign.com](https://atomic.kontentdesign.com)
- **Repository:** [github.com/Kontent/Atomic](https://github.com/Kontent/Atomic)
- **License:** GNU General Public License v2+

## Module Positions

Atomic provides 24 native positions plus 9 Cassiopeia-compatible positions for easy migration. Positions automatically collapse when no modules are assigned.

### Atomic Positions

| Position | Location |
|---|---|
| `alert` | System message area (top of page) |
| `header` | Header left/single column |
| `header-center` | Header center (2- and 3-column layouts) |
| `header-right` | Header right (2- and 3-column layouts) |
| `mobilemenu` | Off-canvas mobile menu panel |
| `topmenu` | Horizontal navigation bar above content |
| `menu` | Primary navigation |
| `hero` | Full-width hero area below navigation |
| `breadcrumbs` | Breadcrumb trail |
| `abovebody` | Full-width area above the main content row |
| `main-top` | Inside main column, above component output |
| `leftbody` | Left sidebar column |
| `rightbody` | Right sidebar column |
| `main-bottom` | Inside main column, below component output |
| `belowbody` | Full-width area below the main content row |
| `footer` | Footer left/single column |
| `footer-center` | Footer center (3-column layout) |
| `footer-right` | Footer right (2- and 3-column layouts) |
| `error-403` | Custom content on 403 error page |
| `error-404` | Custom content on 404 error page |
| `debug` | Debug output area |

### Cassiopeia-Compatible Positions

These map to standard Cassiopeia positions so modules can be migrated without reassignment:

| Cassiopeia Position | Atomic Equivalent |
|---|---|
| `topbar` | Rendered above header |
| `banner` | Rendered above header |
| `below-top` | Rendered below header |
| `top-a` | Maps to `abovebody` area |
| `top-b` | Maps to `abovebody` area |
| `sidebar-left` | Maps to `leftbody` |
| `sidebar-right` | Maps to `rightbody` |
| `bottom-a` | Maps to `belowbody` area |
| `bottom-b` | Maps to `belowbody` area |

Cassiopeia positions must be enabled via the **Use Cassiopeia Positions** setting in the Joomla Settings tab. To see the template structure and comparison, visit:

https://kontent.github.io/Atomic/atomic-positions.html


## Module Chrome Styles

Six module chrome styles are available:

| Style | Description |
|---|---|
| `default` | Wraps module in a card-like container with optional title |
| `card` | Bootstrap card component with card-header and card-body |
| `column` | Wraps module in a responsive column (`col-md`) |
| `row` | Wraps module in a Bootstrap row |
| `none` | Raw module output with no wrapper |
| `mobilemenupanel` | Off-canvas panel wrapper for mobile menu modules |

## Configuration Settings

All settings are accessible from **System > Site Templates > Atomic** in the Joomla admin. Settings are organized into tabs:

### Joomla Settings

| Setting | Description |
|---|---|
| Kill Generator Tag | Remove the Joomla generator meta tag from page source |
| Use Cassiopeia Positions | Enable the 9 Cassiopeia-compatible module positions |
| Hide Edit Buttons | Hide frontend editing buttons (pencil icons) for logged-in editors |
| Receive Beta Updates | Switch the update channel from stable to beta |

### CSS Settings

#### CSS

| Setting | Description |
|---|---|
| Bootstrap Source | Choose how Bootstrap CSS/JS is loaded: None, Joomla 4, CDN, Joomla 5, Joomla 6, Custom, or a Bootswatch theme |
| Custom Bootstrap Snippet | Paste custom Bootstrap CDN tags (shown when Source = Custom) |
| Atomic CSS | Load `atomic.css` — core layout styles and Joomla/Bootstrap fixes |
| Atomic Styles | Load `atomicstyles.css` — optional decorative styles (glassmorphism, color schemes) |
| Custom CSS File | Load `template.css` from the template's CSS folder for user customizations |

#### Themes

| Setting | Description |
|---|---|
| Body Menu Alias | Add or replace body CSS class/ID based on active menu alias (7 options) |
| Bootstrap Themes | Enable the theme switcher dropdown in the header |
| Bootstrap Theme | Set the default `data-bs-theme` attribute: None, Light (Bootstrap 5.3.8), Dark (Bootstrap 5.3.8), Auto (system preference), or Custom |
| Custom Theme Value | Custom value for `data-bs-theme` when set to Custom |
| Custom Theme Attribute | Additional custom data attribute on the `<html>` tag |
| Group Data Attribute | Add user group name as a `data-group` attribute on `<body>` |

### JavaScript Settings

| Setting | Description |
|---|---|
| jQuery Source | Default (Joomla's), jQuery 3, jQuery Slim 3, Custom, or None |
| Custom jQuery Snippet | Paste custom jQuery CDN tags (shown when Source = Custom) |
| Atomic JS | Load `atomic.js` — template JavaScript |
| Custom Template JS | Load `template.js` from the template's JS folder for user scripts |

### Fonts & Icons

#### Fonts

| Setting | Description |
|---|---|
| Header Font | Font for h1-h6 elements: Bootstrap default, Google Font (custom or preset), or None |
| Body Font | Font for body text: Bootstrap default, Google Font (custom or preset), or None |

Preset Google Fonts include: Inter, Lato, Montserrat, Open Sans, Roboto, Fraunces, Libre Baskerville, Merriweather, Noto Serif, and Unna.

When a font is set to "None", no CSS variable is output — the browser's default font stack applies.

#### Icons

| Setting | Description |
|---|---|
| Font Awesome | None, Joomla 4 (FA 5.15.4), Joomla 5/6 (FA 6.7.2), FA 7 CSS CDN, FA 7 JS CDN, Custom CSS, or Custom JS |
| Custom Font Awesome URL | Paste custom FA CDN tags (shown for Custom options) |
| Bootstrap Icons | Load Bootstrap Icons v1.13.1 from CDN |
| Favicons | Load the template favicon set from the `favicons/` folder |

### Layout Settings

#### Page

| Setting | Description |
|---|---|
| Container Width | Fixed (`container`) or Fluid (`container-fluid`) |

#### Header

| Setting | Description |
|---|---|
| Header Columns | 1 column (12), 2 columns (6-6), or 3 columns (4-4-4) |
| Logo | Select a logo image from the Media Manager |
| Site Title | Text displayed in the header (shown when no logo is set, or alongside logo) |
| Site Description | Subtitle text below the site title |
| Sticky Header | Make the header stick to the top of the viewport on scroll |
| Header Background Color | RGBA color picker for the header background |

The theme switcher icon appears in the header regardless of column layout when Bootstrap Themes is enabled.

#### Body

| Setting | Description |
|---|---|
| Body Columns | Controls the main content area layout |

Body column options:

- **12** — Single column, full width (sidebars hidden)
- **2-10, 4-8** — Left sidebar + content (right sidebar hidden)
- **8-4, 10-2** — Content + right sidebar (left sidebar hidden)
- **2-6-4, 2-7-3, 2-8-2, 3-6-3, 4-4-4** — Left sidebar + content + right sidebar

Sidebars collapse on screens below the `lg` breakpoint (992px).

#### Footer

| Setting | Description |
|---|---|
| Footer Columns | 1 column (12), 2 columns (6-6), or 3 columns (4-4-4) |
| Copyright | None, Year & site name, Year & custom text, or fully custom text |
| Copyright Text | Custom copyright text (shown for relevant options) |

### Features

| Setting | Description |
|---|---|
| Google Analytics | Enter a GA4 measurement ID (e.g. `G-TAGID12345`) |
| Scroll Reveal | Enable scroll-triggered reveal animations via ScrollReveal.js |
| Error Page Search | Show a search box on 403/404 error pages |

### Social Metadata

| Setting | Description |
|---|---|
| Social Titles | Add Open Graph and Twitter Card title meta tags |
| Social Descriptions | Add Open Graph and Twitter Card description meta tags |
| Social URLs | Add canonical URL meta tags |
| Google/Schema Image | Preview image for Google (recommended: 1200x630px) |
| Facebook/OpenGraph Image | Preview image for Facebook (recommended: 1200x630px) |
| Twitter/X Image | Preview image for Twitter/X (recommended: 1200x600px) |

### Custom Code

Four injection points for adding custom HTML, CSS, or JavaScript:

| Setting | Location |
|---|---|
| Code After `<head>` | Inserted immediately after the opening `<head>` tag |
| Code Before `</head>` | Inserted immediately before the closing `</head>` tag |
| Code After `<body>` | Inserted immediately after the opening `<body>` tag |
| Code Before `</body>` | Inserted immediately before the closing `</body>` tag |

## Mobile Menu

The mobile menu uses a Bootstrap off-canvas panel that slides in from the left. It appears below the `sm` breakpoint (576px), replacing the horizontal navigation. All modules assigned to the `mobilemenu` position are rendered inside a single shared off-canvas panel.

The hamburger toggle button appears in the header area on small screens.

## CSS Architecture

Atomic's CSS is split into two files:

| File | Purpose |
|---|---|
| `atomic.css` | Core layout, Joomla/Bootstrap fixes, responsive breakpoints. Required for proper template function. |
| `atomicstyles.css` | Decorative styles — glassmorphism effects, color schemes, visual enhancements. Optional. |

Both have minified versions (`atomic.min.css`, `atomicstyles.min.css`). The template loads the minified versions by default.

Custom user styles go in `template.css` (enabled via the Custom CSS File setting). This file is loaded last, making it easy to override any template styles.

## Theme Switcher

When Bootstrap Themes is enabled, a dropdown icon appears in the upper-right corner of the header. Users can switch between light, dark, and auto (system preference) themes. The selection is saved to `localStorage` and persists across page loads.

The default theme is set via the Bootstrap Theme setting. When set to "None (Default)", no `data-bs-theme` attribute is rendered on the `<html>` tag.

## Bootswatch Themes

Atomic supports loading [Bootswatch](https://bootswatch.com/) themes as the Bootstrap source. Available themes:

**Light:** Cosmo, Flatly, Minty, Spacelab, Yeti

**Dark:** Cyborg, Darkly, Slate, Superhero

## Update System

Atomic includes an integrated update system with two channels (stable and beta). See [UPDATER.md](UPDATER.md) for details on publishing updates.

## Sample Data Plugin

The `plg_sampledata_atomic` plugin provides one-click sample content installation, creating demo articles, menus, and module assignments that showcase the template's features. Available from the Joomla Sample Data dashboard after installation.

## Module Positions

<img width="963" height="742" alt="module-positions" src="https://github.com/user-attachments/assets/d1e7c905-26ea-49cb-81fb-c236991a0787" />
