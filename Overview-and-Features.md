https://www.kontentdesign.com

https://atomic.kontentdesign.com

Atomic is a flexible, open-source template for Joomla 4, 5, and 6. It serves both novice Joomla users who need a straightforward website and developers who want a clean starting point for custom builds. The design philosophy is minimal custom styling, relying on Bootstrap 5 for layout and responsiveness. Performance is a top priority. The template installs through Joomla's standard extension installer as a package that includes the template and an optional sample data plugin.

## Template and Module Positions

Atomic defines the following module positions:

| Position | Description |
|----------|-------------|
| `mobilemenu` | Mobile device menu (offcanvas slide-in panel, supports multiple modules) |
| `alert` | Top-of-page alert bar |
| `header` | Left/primary header area (logo, title, search) |
| `header-center` | Center header column (3-column layouts) |
| `header-right` | Right header area (menus, icons, theme switcher) |
| `topmenu` | Horizontal navigation menu below the header |
| `hero` | Full-width hero area below the header |
| `leftbody` | Left sidebar column |
| `breadcrumbs` | Breadcrumb navigation |
| `main-top` | Above main content area |
| `abovebody` | Horizontal row above the component |
| `belowbody` | Horizontal row below the component |
| `main-bottom` | Below main content area |
| `rightbody` | Right sidebar column |
| `footer` | Footer left column |
| `footer-center` | Footer center column |
| `footer-right` | Footer right column |
| `sidebar-menu` | Optional Bootstrap offcanvas sidebar menu |
| `error-403` | Custom 403 error page content |
| `error-404` | Custom 404 error page content |
| `debug` | Joomla debug position |

The layout automatically adjusts when positions have no content assigned. Columns collapse and rows disappear to keep the page clean.

### Cassiopeia Compatibility

Enabling the Cassiopeia positions setting maps the standard Cassiopeia positions to their Atomic equivalents: `topbar`, `below-top`, `banner`, `top-a`, `top-b`, `sidebar-left`, `sidebar-right`, `bottom-a`, `bottom-b`, and `menu`. This allows a seamless switch from Cassiopeia without reassigning modules.

## Module Chrome Options

Atomic provides custom module chrome styles:

| Chrome | Description |
|--------|-------------|
| `default` | Standard card-style wrapper with header and body |
| `card` | Bootstrap card component |
| `column` | Minimal wrapper for column layouts |
| `row` | Minimal wrapper for row layouts |
| `none` | Raw module content with no wrapper |
| `mobilemenu` | Offcanvas panel for mobile menu display |
| `mobilemenupanel` | Offcanvas panel (alias for mobilemenu) |

## Configurable Settings

All settings are organized into tabbed groups in the Joomla template manager.

### Joomla Settings

- **Remove generator meta tag** — Strip the Joomla version meta tag from the page source
- **Cassiopeia positions** — Enable Cassiopeia-compatible module positions
- **Hide frontend edit buttons** — Remove edit icons for logged-in users
- **Beta update channel** — Opt in to pre-release updates

### CSS

- **Bootstrap source** — Choose the Bootstrap build: Joomla's built-in version, CDN, custom URL, or a Bootswatch theme (Cerulean, Cosmo, Cyborg, Darkly, Flatly, Journal, Litera, Lumen, Lux, Materia, Minty, Morph, Pulse, Quartz, Sandstone, Simplex, Sketchy, Slate, Solar, Spacelab, Superhero, Vapor, Yeti, Zephyr)
- **Load Atomic CSS** — Core layout and Bootstrap/Joomla compatibility fixes
- **Load Atomic Styles** — Optional decorative styles (glassmorphism, gradients, typography)
- **Load RTL CSS** — Right-to-left language support
- **Fluid layout** — Full-width container vs. fixed-width Bootstrap container
- **Custom CSS file** — Load `templates/atomic/css/template.css` for user overrides
- **Body menu alias** — Append or replace the body tag class/ID with the current menu alias for page-specific CSS targeting
- **Theme switcher** — Enable a light/dark/auto theme toggle in the header
- **Bootstrap theme** — Default Bootstrap color theme (light, dark, or custom `data-bs-theme` value)
- **Custom data-theme attribute** — Set a custom `data-theme` attribute on the HTML element

### JavaScript

- **jQuery** — Load an alternative jQuery version (Joomla default, CDN, or custom)
- **Load Atomic JS** — Load `media/templates/site/atomic/js/atomic.js`
- **Custom JS file** — Load `templates/atomic/js/template.js` for user scripts

### Fonts

- **Header font** — Choose from: None, Google Fonts link, or custom CSS font-face
- **Header font family** — The CSS `font-family` value for headings
- **Body font** — Same options as header font
- **Body font family** — The CSS `font-family` value for body text

### Icons

- **Font Awesome** — Version-aware options: Joomla's built-in version, Font Awesome 7 CSS/JS CDN, or custom
- **Bootstrap Icons** — Load Bootstrap Icons from CDN
- **Favicons** — Load the default favicon set from the template media folder

### Layout

- **Header columns** — One, two, or three-column header with configurable grid ratios
- **Logo** — Header logo image
- **Site title** — Text title displayed in the header
- **Site description** — Subtitle/tagline below the site title
- **Sticky header** — Fix the header to the top of the viewport on scroll
- **Header background color** — RGBA color picker for the header background
- **Body columns** — Three-column grid ratio for left sidebar, content, and right sidebar
- **Footer columns** — One, two, or three-column footer layout
- **Copyright** — Footer copyright notice (automatic year, custom text, or hidden)
- **Sidebar menu** — Enable the Bootstrap offcanvas sidebar menu using the `sidebar-menu` position

### Features

- **Google Analytics** — Enter a GA4 measurement ID (e.g., `G-XXXXXXXXXX`)
- **ScrollReveal** — Load the ScrollReveal animation library for scroll-triggered effects
- **Error page search** — Show a search form on 403/404 error pages
- **User group data attribute** — Add a `data-user-group` attribute to the body for group-specific styling

### Social Media / Metadata

- **OpenGraph and Twitter/X title** — Add social sharing title meta tags
- **OpenGraph and Twitter/X description** — Add social sharing description meta tags
- **OpenGraph and Twitter/X URL** — Add canonical URL meta tags
- **Google/Schema preview image** — 1080 x 1080px recommended
- **Facebook/OpenGraph/LinkedIn preview image** — 1200 x 630px recommended
- **Twitter/X preview image** — 1200 x 675px recommended

### Custom Code Injection

Insert arbitrary code at four hook points in the page:

- After opening `<head>` tag
- Before closing `</head>` tag
- After opening `<body>` tag
- Before closing `</body>` tag

### Menu Assignment

Standard Joomla menu assignment for applying the template to specific pages.

## Mobile Menu

The `mobilemenu` position renders an offcanvas slide-in panel from the left side of the screen. A hamburger icon button appears in the header at the small Bootstrap breakpoint (< 576px). Multiple menu modules can be assigned to this position and they stack vertically inside a single offcanvas panel.

## Component-Only View

A `component.php` file provides a stripped-down rendering of just the component output along with Joomla's core styles and any configured CSS/JS. No header, footer, or module positions are rendered. Useful for modal content, print views, and embedded pages.

## Responsive Design

The template uses Bootstrap 5 breakpoints for responsive behavior across all device sizes. The horizontal navigation menu is hidden below 576px and replaced with the mobile menu. Module positions and columns collapse gracefully at narrower viewports.

## CSS Architecture

Atomic's CSS is split into two layers:

- **`atomic.css`** — Core layout rules, Joomla/Bootstrap compatibility fixes, dropdown hover behavior, and responsive breakpoints. Always loaded unless explicitly disabled.
- **`atomicstyles.css`** — Decorative styles including glassmorphism, gradient accents, theme-aware navigation, and typography. Optional; controlled by the "Load Atomic Styles" setting.

Both files have minified versions (`atomic.min.css`, `atomicstyles.min.css`) that are loaded in production.

## Theme Switcher

When enabled, a light/dark/auto toggle icon appears in the header. The user's preference is saved to `localStorage` and applied via Bootstrap's `data-bs-theme` attribute. The "auto" option follows the operating system's preferred color scheme. The icon updates dynamically to reflect the current mode.

## Favicons

A default favicon set is included in the template's `media/favicons/` directory covering Android, Apple, Microsoft, and standard browser icons. Users can replace these files with their own branding.

## Update System

The template integrates with Joomla's built-in update mechanism. Update definitions are hosted on GitHub in the `docs/` directory. A beta update channel is available through the template settings.

## Sidebar Menu

An optional Bootstrap offcanvas sidebar menu can be enabled in the template settings. It uses the `sidebar-menu` module position and provides a collapsible side panel with a toggle button.

## Sample Data Plugin

The package includes a sample data plugin (`plg_sampledata_atomic`) that pre-populates the site with example content, menus, and module assignments to demonstrate the template's capabilities. Install the package and activate the sample data from **System → Sample Data** in the Joomla admin.


## Module Positions
<img width="963" height="742" alt="module-positions" src="https://github.com/user-attachments/assets/d1e7c905-26ea-49cb-81fb-c236991a0787" />
