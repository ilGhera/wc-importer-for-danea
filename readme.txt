=== ilGhera Danea Importer for WooCommerce ===
Contributors: ghera74
Tags: e-invoicing, Danea Easyfatt, management software, customers, import
Version: 1.4.14
Stable tag: 1.4.14
Requires at least: 6.0
Tested up to: 7.2
WC tested up to: 11.4.2
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Import Danea Easyfatt customers and suppliers into your WooCommerce store, updating existing users. The Premium version also supports products and orders.


== Description ==

If you've built your online store with WooCommerce and you use Danea Easyfatt as your management software, ilGhera Danea Importer for WooCommerce is for you.
With this free version you can import customers and suppliers; with the Premium version you can also import products and orders.


SOME AVAILABLE TOOLS:

* Import customers and suppliers from a Danea Easyfatt CSV file
* Customers and suppliers import supports the fiscal fields coming from the Exporter plugin and other supported checkout plugins
* (Premium) Avoid product name update with a dedicated option
* (Premium) Avoid product URL update with a dedicated option
* (Premium) Import Producer from Danea and add it to the product as an attribute
* (Premium) Option to show the Producer on the front end or not
* (Premium) Import Danea custom fields and add them to the product as attributes
* (Premium) Assign a name to the custom fields coming from Danea
* (Premium) Option to show the custom fields on the front end or not

https://youtu.be/LZ6urO531OE


== External services ==

This plugin connects to the following external services, only when you open its options page in the WordPress admin area (**WooCommerce > Danea Importer for WC**). Nothing is loaded on the front end of your site.

= ilGhera website (ilghera.com) =

The options page shows a sidebar whose content is hosted on the author's website (https://www.ilghera.com/). When the page is opened, the browser of the logged-in administrator requests that content, so ilghera.com receives the usual technical data of a web request (IP address, browser user agent, referring page). The plugin does not send any customer, supplier, order or product data.

The "Premium" labels shown next to the Premium-only options are links to the plugin's page on https://www.ilghera.com/. They are opened only if you click them, and their address includes campaign parameters that tell the author which plugin page the visit comes from. The page language (Italian or English) follows the language of the logged-in user.

Service provider: ilGhera - https://www.ilghera.com/
The website's privacy policy is available on https://www.ilghera.com/

= Google Fonts =

The stylesheet of the options page loads the "Raleway" font from https://fonts.googleapis.com/ (the font files are served by Google). When the page is opened, the administrator's browser requests the font from Google, which receives the usual technical data of a web request (for example the IP address).

Service provider: Google LLC
Terms of service: https://policies.google.com/terms
Privacy policy: https://policies.google.com/privacy
Google Fonts privacy FAQ: https://developers.google.com/fonts/faq/privacy


== Installation ==

To install **ilGhera Danea Importer for WooCommerce**, you can follow two methods, depending on whether you install it directly from the WordPress dashboard or via manual download:

#### 1. Installation via WordPress Dashboard (Recommended Method)

    1.  From your WordPress Dashboard, navigate to Plugins > Add New.
    2.  Search for "ilGhera Danea Importer for WooCommerce".
    3.  Click "Install Now" and then "Activate".

#### 2. Manual Installation from WordPress.org (via FTP/SFTP)

    1.  Download the ilGhera Danea Importer for WooCommerce zip file from WordPress.org.
    2.  Unzip the file on your computer.
    3.  Upload the plugin folder (the unzipped folder) to your `/wp-content/plugins/` directory on your server, using your favorite FTP/SFTP client.
    4.  Once the upload is complete, go to the Plugins page in your WordPress Dashboard.
    5.  Locate "ilGhera Danea Importer for WooCommerce" and click "Activate".

Once activated, you'll find the plugin options in your WordPress dashboard under **WooCommerce > Danea Importer for WC**.


== Screenshots ==

1. Choose the user role and import your Danea Easyfatt suppliers list
2. Products import - General settings (Premium)
3. Products import - Custom fields (Premium)
4. Products import - Remote (Premium)
5. Products import - File (Premium)
6. Choose the user role and import your Danea Easyfatt customers list
7. Import orders in WooCommerce (Premium)
8. WooCommerce Role Based Price support (Premium)


== Changelog ==

= 1.4.14 =
Release Date: 24 December 2026

* Enhancement: WooCommerce 11.4.1 compatibility


= 1.4.13 =
Release Date: 17 December 2026

* Bug fix: importing and sending from Danea work again on WordPress sites installed on Windows


= 1.4.12 =
Release Date: 10 December 2026

* Enhancement: WordPress 7.2 compatibility


= 1.4.11 =
Release Date: 26 November 2026

* Enhancement: WooCommerce 11.3.1 compatibility
* Bug fix: link to the Premium version in the user's language, with campaign parameters


= 1.4.10 =
Release Date: 12 November 2026

* Enhancement: WooCommerce 11.3.0 compatibility


= 1.4.9 =
Release Date: 5 November 2026

* Enhancement: WooCommerce 11.2.2 compatibility


= 1.4.8 =
Release Date: 15 October 2026

* Enhancement: WooCommerce 11.2.1 compatibility
* Bug fix: the free version deactivates itself if the Premium version is already active


= 1.4.7 =
Release Date: 8 October 2026

* Enhancement: WooCommerce 11.2.0 compatibility


= 1.4.6 =
Release Date: 24 September 2026

* Enhancement: WooCommerce 11.1.2 compatibility
* Bug fix: delete_orphan_sku now also cleans wc_product_meta_lookup
* Refactor: removed the inert "Deleted products" option


= 1.4.5 =
Release Date: 10 September 2026

* Enhancement: WooCommerce 11.1.0 compatibility


= 1.4.4 =
Release Date: 20 August 2026

* Enhancement: WordPress 7.1 compatibility


= 1.4.3 =
Release Date: 14 August 2026

* Enhancement: product variations support in the orders import
* Enhancement: new option to import the EAN code from Danea
* Bug fix: use Danea totals to avoid rounding differences
* Bug fix: fix VAT calculation when importing orders from XML files
* Enhancement: add tax calculation and checks for fiscal code and VAT number
* Bug fix: remove duplicated logic for first and last name
* Bug fix: handle the fiscal code as a string and return null
* Refactor: pass counters by reference in import_single_order and add_order_item
* Enhancement: better handling of users and names in the orders import
* Enhancement: add logging for uploads and attachment creation
* Refactor: better search and logging for duplicate images


= 1.4.2 =
Release Date: 8 March 2026

* Enhancement: (Premium) New option to import the EAN/GTIN barcode from Danea (only valid numeric codes).
* Enhancement: (Premium) Orders import now supports product variations (size/color).
* Enhancement: (Premium) Automatic creation of variable products with variations during the orders import.
* Enhancement: (Premium) Tax calculation in the orders import now uses Danea totals to avoid rounding differences.
* Enhancement: WordPress 6.9 support
* Enhancement: WooCommerce 10 support
* Update: (Premium) ilghera-notice library to v1.2.0.
* Update: (Premium) Plugin Update Checker.
* Update: Translations.


= 1.4.1 =
Release Date: 29 September 2025

* Enhancement: Plugin renamed
* Enhancement: New plugin images
* Enhancement: WooCommerce 10 support

= 1.4.0 =
Release Date: 13 June 2025

* Enhancement: Added full compatibility with WooCommerce High-Performance Order Storage (HPOS) for improved order management and database efficiency.
* Enhancement: Optimized plugin loading performance and stability by refining class instantiation timing, ensuring smoother plugin initialization.
* Enhancement: (Premium) Introduced comprehensive options for Action Scheduler task cleanup, allowing administrators to define retention days for completed, failed, and canceled tasks, improving database hygiene.
* Enhancement: (Premium) Implemented CRUD (Create, Read, Update, Delete) methods for products and orders, providing more robust and efficient data management capabilities.
* Enhancement: (Premium) Enhanced product attribute synchronization; if a product attribute is removed in Danea, the plugin now automatically deletes any dependent WooCommerce product variations during synchronization, ensuring data consistency.
* Enhancement: (Premium) Action Scheduler is now used for CSV product imports, significantly improving performance and enabling the seamless import of thousands of products.
* Enhancement: (Premium) Improved product image synchronization, ensuring more reliable and efficient handling of images during imports and updates.
* Enhancement: Adhered to WordPress Coding Standards for improved code quality, readability, and future maintainability.
* Enhancement: (Premium) Enhanced custom field handling: implemented robust logic for Danea Easyfatt custom fields (CustomField1-4).
* Enhancement: (Premium) Conditional tag appending: product tags are now cleared before import unless at least one custom field configured as a 'tag' explicitly has the 'append' option enabled. This ensures precise control over existing tags.
* Enhancement: (Premium) Optimized saving: product attributes and tags are now saved only once at the end of the `danea_custom_fields` method, improving performance and data consistency.
* Enhancement: (Premium) Detailed synchronization logging: added comprehensive information about the synchronization process to the plugin's log for better monitoring and troubleshooting.
* Enhancement: (Premium) Progress bar enhancements: the progress bar now accurately reflects the advancement of product deletion during synchronization, providing a clearer overview of the import process.
* Update: (Premium) Action Scheduler
* Update: (Premium) Plugin Update Checker
* Update: Translations

= 1.3.2 =
Release Date: 7 October 2024

* Enhancement: Plugin renamed
* Enhancement: New plugin images
* Enhancement: WordPress 6.6 support
* Enhancement: WooCommerce 9.3.3 support


= 1.3.1 =
Release Date: 18 September 2023

* Enhancement: (Premium) Progress bar on products import
* Enhancement: WordPress translation system
* Update: (Premium) Action Scheduler
* Update: (Premium) Plugin Update Checker
* Update: (Premium) ilGhera admin notice
* Update: Translations
* Bug fix: Unencoded characters in the plugin's options page
* Bug fix: (Premium) Unencoded characters in Danea's error message
* Bug fix: (Premium) New product attributes not created during the import


= 1.3.0 =
Release Date: 1 August 2023

* Enhancement: (Premium) Danea Notes field as short product description
* Enhancement: (Premium) Import Danea custom fields as product tags
* Enhancement: (Premium) Split Danea custom fields values by commas and create tags/attributes
* Enhancement: (Premium) Option to append tags when importing Danea custom fields
* Enhancement: Better user interface
* Enhancement: WordPress Coding Standards
* Enhancement: (Premium) More details in the log file in case of products/variations not imported/updated
* Update: (Premium) Action Scheduler
* Update: (Premium) Plugin Update Checker
* Update: Translations
* Bug fix: (Premium) Custom label not assigned to imported Danea custom fields


= 1.2.1 =
Release Date: 16 March 2023

* Update: (Premium) Action Scheduler
* Update: (Premium) Plugin Update Checker
* Update: (Premium) License notice
* Bug fix: Error importing users from a CSV file with contents on multiple lines


= 1.2.0 =
Release Date: 7 October 2021

* Enhancement: Replace all WooCommerce products in case of a full update coming from Danea Easyfatt
* Enhancement: The content of the Danea "Notes" field can now be used in place of "HTML description" if missing
* Bug fix: Special characters not allowed in the product title.


= 1.1.3 =
Release Date: 5 March 2021

* Enhancement: (Premium) Import and display on the front end the supplier name
* Enhancement: (Premium) Import and display on the front end the supplier product code
* Bug fix: (Premium) Import of variable products with no SKU via CSV
* Bug fix: (Premium) No update of variations based on custom attributes previously imported via CSV


= 1.1.2 =
Release Date: 10 February 2021

* Enhancement: (Premium) Exclude new products that are out of stock from the import
* Enhancement: (Premium) Exclude variations prices from products update


= 1.1.1 =
Release Date: 19 April 2020

* Enhancement: (Premium) The Action Scheduler library is now used to synchronize products
* Enhancement: (Premium) Exclude the product URL from updates


= 1.1.0 =
Release Date: 5 February 2020

* Enhancement: Import customers
* Enhancement: Customers and suppliers import now supports the fiscal fields coming from the Exporter plugin.
* Enhancement: New product sub-menu for a better navigation
* Enhancement: (Premium) Avoid product name update with a dedicated option
* Enhancement: (Premium) Import Producer from Danea and add it to the product as an attribute
* Enhancement: (Premium) Option to show the Producer on the front end or not
* Enhancement: (Premium) Import Danea custom fields and add them to the product as attributes
* Enhancement: (Premium) Assign a name to the custom fields coming from Danea
* Enhancement: (Premium) Option to show the custom fields on the front end or not


= 1.0.0 =
Release Date: 24 January 2018

* Enhancement: Update imported users if they already exist.
* Enhancement: (Premium) Danea tax classes imported during synchronization.
* Enhancement: (Premium) Choose which Danea price list to use for the WooCommerce regular price, and a second one for the sale price.
* Enhancement: (Premium) Import the product weight and dimensions from Danea, gross or net.
* Enhancement: (Premium) Use part of the Danea product description as the short description in WooCommerce.
* Enhancement: (Premium) Exclude the product description in update synchronizations.
* Enhancement: (Premium) Newly imported products can now be published directly.
* Enhancement: (Premium) New Plugin Update Checker.
* Bug fix: PHP notices


= 0.9.4 =
Release Date: 11 April 2016

* Enhancement: The shop manager can now handle the plugin options.
* Enhancement: Better tab navigation.
* Enhancement: (Premium) You can now import/update products directly from Danea (Ctrl+P)
* Enhancement: (Premium) Danea sizes and colors are now imported as WooCommerce variations.
* Enhancement: (Premium) Choose whether to import product images as well.
* Enhancement: (Premium) WooCommerce variations previously exported are now imported correctly linked to the parent product.
* Enhancement: (Premium) Subcategories are now imported too.
* Enhancement: (Premium) Using the supplier as the post author is now an option.


= 0.9.1 =
Release Date: 6 November 2016

* Enhancement: If the Company field is present, the name is moved to the contact person.
* Enhancement: Added the shipping address.
* Enhancement: The fiscal code and VAT number fields are now recognized by checking which specific plugin is installed.


= 0.9.0 =
Release Date: 10 October 2016

* First release
