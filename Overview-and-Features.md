https://www.kontentdesign.com

https://atomic.kontentdesign.com


The template should be as flexible as possible for both novice Joomla users who just want a basic website as well as developers who want more flexibility with common open source libraries. The template is open source and available on GitHub. It’s fully responsive and includes a separate menu formatted for mobile devices. Generally, the amount of custom styles and customization should be kept to a minimum, including leveraging existing Bootstrap features for layout and responsiveness. The only CSS and JavaScript included are just to fix or override Joomla styles that may not work or appear correctly with Bootstrap. There are no fonts included with the template.

The template should be user-installable via the extension installer in Joomla. Performance of the template is a top priority so decisions should be made with this in mind.

## Template & Module Positions

See the example template for how the module positions are set up. The following are Atomic positions:

* mobilemenu - displays the menu for mobile devices
* alert - displays an alert at the top of the page
* header - The page header, containing the top menu, logo, title, search
* topmenu - The main menu in the header.
* search - The search field in the header, if applicable
* leftbody - The vertical column on the left side of the page body
* breadcrumbs - The current path of the page located above the page body
* abovebody - The horizontal row above the page body
* belowbody - The horizontal row below the page body
* rightbody - The vertical column on the left side of the page body
* footer - The footer on the bottom of the page also containing a meno or copyright
* debug - A debug position for Joomla, usually at the end of the page

If the user doesn’t have content in any of these positions, the layout should adjust and be responsive. Following are the supported Cassiopeia positions:

* topbar
* below-top
* menu
* search
* banner
* sidebar-left
* breadcrumbs
* main-top
* main-bottom
* sidebar-right
* bottom-a
* bottom-b
* top-a
* top-b
* footer
* debug

Each position corresponds to an Atomic module position.

## Module Chrome
There are a few module chrome options:

* **Default:** A simple chrome similar to what Joomla uses as the default, which shows the header, body, etc.
* **Column:** A minimal chrome that can be used when displaying content in a column.
* **Row:** A minimal chrome that can be used when displaying content in a row..
* **Mobile Menu:** Menus displayed in the mobile menu position should use this chrome to correctly display the menu.

## Configurable Settings
There is a working version of the template that supports Joomla 4.x. It hasn’t been tested with Joomla 5.x yet, but the final template should be compatible with both versions of Joomla. There are currently 8 tabs to configure the template settings.

### Joomla Settings

* Remove Joomla generator meta tag: Remove the generator meta tag Joomla adds to every page.
* Use Cassiopeia positions: Use the module positions from Cassiopeia (in Joomla 4 and 5) instead of the module positions defined in the Atomic template.
* Hide edit buttons: Hide the edit buttons on the frontend of the website.

## CSS
* Load Bootstrap: Load Bootstrap from different sources or the Joomla default version. Also select a Bootswatch theme if preferred.
* Load Bootstrap 5 fixes: This CSS file fixes incompatibilities between Bootstrap 5 structures and Joomla outputs. Don't disable this unless you know what you're doing.
* Fluid or Fixed Width: Choose a fixed width or a fluid width for Bootstrap depending on browser width.
* Load custom CSS file : Load the custom.css file in the Atomic template folder. Add your customizations to this file.
* Add Menu Alias to Body: To enable page-specific styling, automatically add the current menu item alias to the body as a class, ID, or both.
* Enable Theme Switcher: Show the Bootstrap 5 style switcher for light/dark modes.
* Default Bootstrap Theme: Use a value to set themes based on Bootstrap. Use 'dark' for night mode. (https://getbootstrap.com/docs/5.3/customize/color-modes/#adding-theme-colors)
* Custom Theme Attribute: Add a value here to set a custom attribute for 'data-theme' on the html element. Useful for theming other than Bootstrap.

## JavaScript
* Load jQuery source: Choose a version other than the default loaded by Joomla. If you load Bootstrap, you should choose the version that supports the version you have enabled. Be very careful with this option.
* Load custom JavaScript: Load the custom custom.js file in the Atomic template folder at the bottom of the head. Add your customizations to this file.

## Fonts
* Header font (H1-H6): Choose a font library for Google for header fonts. If you choose Custom, you must enter the font snippet and name.
* Header font family name: Enter the font family name for the library you've chosen. If using the default (Bootstrap), leave it blank.
* Body font: Choose a font library for the body font. If you choose Custom, you must enter the font snippet and name.
* Body font family name: Enter the font family name for the library you've chosen (e.g. Work Sans). If using the default (Bootstrap), leave it blank.

## Icons
* Load FontAwesome icons: You can load the Joomla default version of FontAwesome, a custom version, or none.
* Load Bootstrap Icons: Load the Bootstrap icon library from the CDN.
* Load template favicons: Either load the Atomic favicons or use the default Joomla favicon. Customize these in the template media folder.

## Layout
* Header logo: Select and image to display in the top left corner of the header.
* Title of the website: Add a title to be displayed in the header of your website.
* Site description: Add a subheader or description to be displayed under the title.
* Make header sticky: Enable to keep the header fixed at the top when scrolling.
* Header background color: Add a custom background color for the header.
* Bootstrap columns: If using a three-column layout, choose the size/ratio of the three columns.
* Show copyright footer: Show or hide the copyright in the footer.
* Footer copyright notice: Add a custom copyright notice to the page footer. If left blank, the site name will be used.
* Sidebar menu: Enable a sidebar menu on the left side. Use the 'sidebar-menu' position to add items.

## Features
* Google Analytics code: Enter the code provided by Google Analytics to activate GA for your site.
* Use Scroll Reveal: Use ScrollReveal to animate in images and other elements. Add your ScrollReveal().reveal calls before the closing body tags. More info at scrollrevealjs.org
* Use Instant.page: Use Instant.page to speed up your site. More info at instant.page
* Group Data Attribute: Enable a 'data-user' attribute on the body with the group name of the logged in user. Allows for custom styling or other features.

### Metadata
* Add site titles: Add OpenGraph and Twitter/X page descriptions based on Joomla's page description.
* Add site descriptions: Add OpenGraph and Twitter/X page descriptions based on Joomla's page description.
* Add site URLs: Add OpenGraph and Twitter/X URLs based on Joomla's page titles.
* Preview image (Google/Schema): Specify a thumbnail image (1080px x 1080px recommended) to display in metadata and when your site is shared on social media.
* Preview image (Facebook/OpenGraph/LI): Specify a thumbnail image (1200px x 630px recommended) to display in metadata and when your site is shared on social media.
* Preview image (Twitter/X): Specify a thumbnail image (1200px x 675px recommended) to display in metadata and when your site is shared on social media.

### Custom Code
* After opening `<head>` tag: Add code here to appear after the opening <head> tag.
* Before closing `</head>` tag: Add code here to appear before the closing </head> tag.
* After opening `<body>` tag: Add code here to appear after the opening <body> tag.
* Before closing `</body>` tag: Add code here to appear before the closing </body> tag.

### Menu Assignment
Use the existing Joomla settings to assign the template to one or more menu items.

## Mobile Menu
There is a separate module position to display a menu for mobile devices. It behaves like a left sidebar to display a scrolling content area (for long menus/lists). 

## Component-only View
The component-only view is a simplified version of the main template that only shows the basic component along with any customizations done in the Joomla style settings.

## Favicons
There is a default set of favicons included in the temple which users can exchange for their preferred images. 

## Responsive
The template should work on the same breakpoints used by Bootstrap 5.

## Update System
The template uses the Joomla update system and is hosted on GitHub for download. Current users of Joomla 1-3.x and Atomic will need to be notified that their version is deprecated and they will need to migrate to the new version. The new version will need to follow the same system for updating as past versions.

## Sidebar Menu
Add a sidebar menu (Bootstrap) that can be enabled in the template settings (example).


## Module Positions
![module-positions](https://github.com/user-attachments/assets/9d8a08c6-3ca8-428a-ab0a-93b2ec899d98)

