# Invoice-Generator

A custom PDF invoice template for WooCommerce, written in PHP. It is a template for the **PDF Invoices & Packing Slips for WooCommerce** plugin (the `wpo_wcpdf_*` hooks), so it controls how the invoice PDF looks for each order.

## What the template shows

- Shop logo, shop name, address and phone number in the header
- Billing address, and the shipping address (with phone) when shipping is shown
- The order's items, including the SKU and weight for each product where they exist

The standard plugin hooks (`wpo_wcpdf_before_document` and the before and after hooks for the logo, shop name and addresses) are kept, so other plugins and snippets can still add to the invoice.

## Use it

1. Install and activate WooCommerce and the PDF Invoices & Packing Slips plugin.
2. Copy `invoice.php` into a custom template folder in your theme. The plugin looks in `wp-content/themes/<your-theme>/woocommerce/pdf/<template-name>/`.
3. In WooCommerce, go to PDF Invoices settings and choose that template.
4. Open an order and generate an invoice to check the layout.

Test on a staging site first. Edit the markup and styles in `invoice.php` to match your branding.

Built by [Abdul Hayee](https://abdulhayeedev.com).
