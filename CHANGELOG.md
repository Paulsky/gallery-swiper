# Changelog
All notable changes to the Product Gallery Swiper for WooCommerce plugin will be documented in this file.

## [1.9.1] - 2026-12-13
### Updated
- Tested WordPress 7.2

## [1.9.0] - 2026-10-24
### Updated
- Updated Swiper from 12.2.0 to 14.3.0
- Updated browser requirements to Chrome/Edge 110+, Firefox 110+, and Safari/iOS 16.4+

## [1.8.0] - 2026-10-20
### Added
- Option to limit the total number of images per product slider, including the main product image and enabled variation images
- GitHub Actions workflow to build and attach the plugin zip when a version tag is pushed
### Updated
- Build `product-gallery-swiper-for-woocommerce.zip` with only plugin files, excluding Markdown documentation

## [1.7.3] - 2026-10-15
### Updated
- Fixed product gallery sliders not initializing after XStore Elementor AJAX pagination
- Fixed product gallery sliders not initializing after WooCommerce Product Collection pagination
- Fixed WooCommerce HPOS compatibility declaration for the installed plugin directory
- Tested WordPress 7.1.3
- Tested WooCommerce 11.2.1

## [1.7.2] - 2026-08-23
### Updated
- Raised minimum required PHP version to 8.0
- Tested WordPress 7.1
- Tested WooCommerce 11.0.1

## [1.7.1] - 2026-07-14
### Added
- Added `blueprint.json` for an interactive WordPress Playground demo
### Updated
- Tested WordPress 7.0.1
- Tested WooCommerce 10.9.4

## [1.7.0] - 2026-06-22
### Added
- Filters for reusing compatible Swiper assets registered by another plugin or theme
### Updated
- Improved compatibility with third-party Swiper instances by limiting initialization to plugin galleries
- Renamed the internal `swiper-js` and `swiper-css` asset handles to `wdevs-gallery-swiper-swiper`
- Updated Swiper to 12.2.0
- Tested WooCommerce 10.8.1

## [1.6.3] - 2026-05-23
### Added
- Compatibility for FiboFilters
### Updated
- Tested WordPress 7.0
- Tested WooCommerce 10.7.0

## [1.6.2] - 2026-02-04
### Updated
- Fixed a bug where the WooCommerce ProductImage block context was not passed correctly during rendering

## [1.6.1] - 2025-12-05
### Updated
- Tested WordPress 6.9
- Tested WooCommerce 10.3.6

## [1.6.0] - 2025-08-17
### Added
- Compatibility for Woodmart theme
### Updated
- Refactored theme/plugin compatibility scripts into single file
- Tested WooCommerce 10.1.0

## [1.5.10] - 2025-08-01
### Updated
- Improved compatibility for XStore theme

## [1.5.9] - 2025-07-25
### Added
- WooCommerce ProductImage block integration

## [1.5.8] - 2025-07-24
### Added
- New rendering filters/actions for third party compatibility adjustments
- Helper functions for cleaner code organization and better maintainability
### Updated  
- Code structure with better method organization and documentation
- Theme compatibility handling with more modular approach

## [1.5.7] - 2025-07-23
### Added
- Option to enable/disable hover functionality when slider is disabled above breakpoint
### Updated
- Breakpoint functionality to work properly with mobile-first approach

## [1.5.6] - 2025-07-23
### Added
- Compatibility for GeneratePress Premium

## [1.5.5] - 2025-07-19
### Removed
- Load_plugin_textdomain() because it has been discouraged since WordPress version 4.6.
### Updated
- Tested WooCommerce 10.0.2

## [1.5.4] - 2025-06-27
### Added
- Compatibility for XStore theme 

## [1.5.3] - 2025-06-18
### Updated
- Tested WooCommerce 9.9.4
- Added settings link

## [1.5.2] - 2025-04-22
### Added
- Option to display variation images

## [1.5.1] - 2025-04-16
### Updated
- Tested WordPress 6.8.0
- Tested WooCommerce 9.8.1

## [1.5.0] - 2025-04-09
### Added
- Compatibility for Product Filter by WBW
### Updated
- Small improvement for YITH Infinite Scrolling
- Tested WordPress 6.7.2
- Tested WooCommerce 9.7.1

## [1.4.1] - 2025-02-04
### Updated
- Tested WooCommerce 9.6.0

## [1.4.0] - 2025-01-04
### Added
- Compatibility for Blocksy theme
- Color setting for Swiper buttons and pagination
### Updated
- Possible breaking change: only render the Swiper HTML if the slider can be displayed
- Possible breaking change: Render the default theme featured image HTML in the first slide
- Updated Swiper from 11.1.9 to 11.2.0

## [1.3.0] - 2024-09-24
### Updated
- Renamed 'Gallery Slider for WooCommerce' to 'Gallery Swiper for WooCommerce'

## [1.2.0] - 2024-08-23
### Added
- Declared WooCommerce HPOS compatibility
- CHANGELOG.md (this file)

## [1.1.0] - 2024-08-17
### Added
- CHANGELOG.md (this file)
### Updated
- Renamed 'Woo Swiper' to 'Gallery Slider for WooCommerce'
- Updated Swiper from 11.0.6 to 11.1.9
- Changed Licence from MIT to GPL-2.0+

## [1.0.0] - 2024-02-24
- Initial release
