ESTUDIOFLOWKITS — WEBSITE FILES

This is a static, responsive English-language storefront for EstudioFlowKits.
It displays the 51 listings found in your Etsy CSV export, including exported prices and first listing images.

IMPORTANT LINK NOTE
The Etsy CSV export you supplied does not include direct listing URLs or listing IDs. To avoid inventing links, each product button opens a search for that exact original Spanish listing title inside your Etsy shop. Once you provide direct listing URLs (or an export that includes listing IDs), these can be replaced with direct product links.

FILES
- index.html: page structure
- styles.css: premium beige / cream / black design
- products.js: product data imported from the CSV
- script.js: search, category filters and rendering

TO PREVIEW
Open index.html in a browser. An internet connection is needed for product images and Google Fonts.

TO PUBLISH FREE
Upload these files to a GitHub repository and connect that repository to Cloudflare Pages. Use the repository root as the build output directory; no build command is required.

NOTES
- Prices and images come from the CSV export and may change; verify them on Etsy.
- Product names have been translated into English for the storefront.
- The one digital nail-technician spreadsheet listing in the CSV is included as exported. Remove it from products.js if it does not belong in this shop.
