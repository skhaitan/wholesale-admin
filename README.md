# Wholesale admin and retailer portal

An order-to-cash system for a fashion label that sells wholesale to boutiques in the UK and Europe. Staff run seasons, catalogues, orders, invoices, credit notes, shipments and payments in one place, and each retailer has a portal to place orders and download their paperwork.

**Status:** in production for a client, with orders for several seasons running through it.
**Code and screenshots:** private. This is client work holding the client's real customers, prices and invoices, so the client stays unnamed and there are no screenshots. I'm happy to talk a reviewer through the design.

## What it does

- **Seasons and catalogue.** Products, collections and categories, with seasons modelled as order sheets (each season plus a core range), per-season price history, and a wholesale catalogue PDF with one page per style and every colourway.
- **Orders.** Staff or retailers build an order with product search. Cancelling items, reordering and discounts all keep the totals right, and every order produces a proforma invoice as a PDF or Excel file.
- **Invoices in two currencies.** EUR and GBP invoices as PDF and Excel, with the company's VAT and EORI numbers and HSN codes for export. Invoices track payments, delivery and status.
- **Credit notes.** Raised from cancelled items, with optional shipping, applied against later invoices, with a record of how much of each has been used.
- **Shipping.** Shipment and delivery tags, a per-SKU delivery report, and a CSV export in the carrier's format for selected invoices.
- **Retailer portal.** Retailers sign in with a one-time code or magic link and see their dashboard, stores, orders, invoices and credit notes, place new orders and keep their billing details up to date. New retailers get a welcome email with their portal login.
- **Reports and reminders.** A dashboard with an order pipeline, monthly breakdown and top SKUs by collection, a weekly report email, and a payment reminder sent automatically after delivery.
- **Purchasing.** Supplier proforma costs are recorded and charted over time.
- **Files.** Generated documents are saved to the company's Google Drive, and staff see a banner when that connection needs renewing.

## How it's built

- **Front end:** React with Bootstrap and Reactstrap, with separate staff and retailer areas.
- **API:** Node.js and Express on MySQL (mysql2). Every staff endpoint requires a staff token, and retailer endpoints only ever return that retailer's own data.
- **Documents:** Puppeteer renders the PDFs (proformas, invoices, credit notes, catalogue) and ExcelJS builds the spreadsheets.
- **Email:** Nodemailer, moved to the Gmail API for reliable delivery with attachments.
- **Integrations:** Google Drive through OAuth, and an import of product images from Shopify.
- **Deploy:** pushing to main runs a GitHub Actions workflow that streams the commit to the server, snapshots the current code and images, rebuilds the Docker containers, health-checks them and rolls back automatically if the check fails. I moved production from DigitalOcean to a Docker setup on my own Linux server.

## Stack

JavaScript · React · Bootstrap · Node.js · Express · MySQL · Puppeteer · ExcelJS · Nodemailer · Gmail API · Google Drive API · Docker · GitHub Actions · Nginx

## My role

Built in a small team. I built the credit notes, two-currency invoicing, the retailer portal and logins, seasons and price history, the catalogue PDF, purchasing, shipping exports, reports and reminders, the redesign, and the automated deploy with rollback, and I moved hosting to my own server.
