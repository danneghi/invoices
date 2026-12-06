# Invoices

A mobile invoicing app for creating, previewing, and sending PDF invoices. Your data stays on this device (nothing is uploaded to a server).

**Live app:** https://danneghi.github.io/invoices/

## Add to your iPhone Home Screen

1. Open the live app in Safari (not Chrome or a saved tab inside another browser).
2. Tap the Share button, then **Add to Home Screen**.
3. Tap **Add**. The orange checkmark icon will appear on your Home Screen.

## Features

- Business profile, logo, GST, payment notes, and Alberta GST 5% by default
- Clients and reusable items
- Auto-numbered invoices and estimates, tax, and discounts
- Optional units on line items (qty 8.25 h, rate $75.00/h) in the preview and PDF
- Optional P.O. # on each invoice, shown on the preview and PDF beside Bill To
- Invoice preview and PDF sharing via Mail, Messages, or WhatsApp
- Extra To and CC addresses per client, filled in on send. Share PDF attaches the invoice; Open in Mail fills addresses but does not attach the PDF
- JSON backup export and import in Settings
- Import line items from a link or code (Import lines, or a `#import=…` link)

Data is stored in the browser under `invoices-app-v1`. There is no service worker; PDF libraries load from a CDN when you send or download an invoice.
