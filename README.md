# Gestion de Boutique

A lightweight web app that helps a small retail shop manage its stock and cash flow. It was built for my mother's shop in Yaoundé, Cameroon, which sells clothes, shoes, bags and accessories. It is designed to be easy to use for someone who is not comfortable with technology: French interface, large text, large buttons.

**Current version:** Gestion de Boutique V2.0 (`Gestion de BoutiqueV2.0.html`)
**Previous names:** Delph Shopping V1.0, Delph Shopping V2.0

---

## Features

### Stock
- Items organised by category: bags, jewelry, perfumes, scarves, women's / men's / children's shoes, women's and men's slippers, trousers, jeans, bermudas, polos, shirts, T-shirts, men's and children's suits, children's dresses, girls' dresses, socks, plus **Autre homme**, **Autre femme** and **Autre enfant** for anything else.
- Several sizes per item, each with its own quantity (shoe sizes, S to XXXL, waist sizes, suit sizes, children's ages), plus a custom size field.
- A photo for each article.
- Search, filters by category and by status (En stock, Bientôt fini, Fini), list or photo-grid view, and pagination.
- Restock, count correction, price change and delete actions on every article.
- No buying price is stored. Only the usual selling price.

### Sales
- Choose the article, size and quantity.
- The selling price can be changed at every sale (bargaining). The app shows the difference from the usual price and records the price actually charged.
- Sales can be undone, which puts the item back in stock.
- After each sale, a button opens WhatsApp with the sale details ready to send to the owner's number. A daily summary can also be sent.

### Reservations
- One reservation can contain **several articles**, each with its own size, quantity and agreed price.
- Records the client's name and phone, the advance paid, the remaining balance and the planned pick-up date.
- Reserved articles are taken out of stock straight away.
- Further payments can be added. Marking the articles as handed over (only possible once fully paid) records one sale per article. Cancelling puts everything back in stock.
- A **PDF receipt** lists all articles with photos, the total, the advance and the balance. It can be printed or shared. When a reservation is saved, the PDF is created automatically and the phone's share screen opens so it can be sent to the client on WhatsApp. This can be turned off with a checkbox.

### History and traceability
- Every stock movement is recorded with its date and time: arrivals, sales, reservations, cancellations, corrections, price changes and deletions, with the size and the quantity left.
- History can be filtered by article or by period (all, today, this month), printed, and deleted (the whole displayed list or line by line). Deleting history does not change stock or sales totals.

### Expenses and home screen
- Expenses with date and time, and monthly totals.
- The home screen shows sales today and this month, expenses this month, what is left (sales minus expenses), the value of the stock, reservations in progress with the amount still to collect, items running low, and stock by category.

### Design
- Violet, white and light lavender style, inspired by a modern dashboard.
- Floating rounded menu on phones, sidebar with logo on computers.
- Background choice: Gris clair, Blanc or Sombre.
- The screen keeps its scroll position after an action. Confirmations appear as a short floating notice, and the WhatsApp button floats above the menu.

---

## Version history

### Delph Shopping V1.0
- First version in English: stock, sales, expenses, and a home screen with daily and monthly totals.
- Categories for bags, women's and children's shoes, ladies' trousers, jeans and ladies' slippers.
- Each item had a buying price, so profit was calculated.

### Delph Shopping V2.0
- Translated to French, named "Delph Shopping", with larger text and buttons.
- Buying price removed. The home screen shows sales, expenses and what is left.
- More categories (robettes fillettes, foulards, men's shoes and slippers, children's suits and dresses, polos, shirts, T-shirts, men's suits, bermudas, socks, jewelry, perfumes, Autre homme / Autre femme).
- Sizes per item with a quantity for each size.
- Variable selling price recorded at each sale.
- Stock history (Historique) with date and time.
- Photos on articles.
- Printing of the history by period.
- WhatsApp alerts after sales and a daily summary.
- Reservations for a single article, with receipt (print, PDF, or WhatsApp text message).
- Redesign in violet with sidebar, filters, list/grid switch and pagination.
- Background choice (Gris clair, Blanc, Sombre).
- History deletion.

### Gestion de Boutique V2.0 (current)
- **Renamed** Gestion de Boutique everywhere: page, menu, WhatsApp messages, receipts and PDF.
- **New menu:** floating rounded bar on phones, sidebar with logo on computers.
- **Multi-article reservations:** one client, several articles, one advance, one receipt.
- **New category:** Autre enfant (children's sizes, 2 to 14 years).
- **PDF only for clients:** the WhatsApp text message option for reservations was removed. The client receives the PDF, and the receipt screen shows the client's number, with buttons to copy it or open their chat.
- **Automatic PDF** prepared as soon as a reservation is saved.
- **Better navigation:** the page no longer jumps back to the top after an action, and messages and the WhatsApp button stay visible without scrolling.
- Old single-article reservations are converted automatically.

---

## How to use

1. Open `Gestion de BoutiqueV2.0.html` in a browser (Chrome recommended), on a phone or a computer. No installation or account is needed.
2. Add the articles in **Stock**, with their usual price, sizes and quantities.
3. Record each sale in **Vendre** and each client reservation in **Réserver**.
4. Record expenses in **Dépenses**, and check **Accueil** for totals and low-stock alerts.

The WhatsApp number that receives sale alerts can be changed on the home screen (**Alertes WhatsApp**).

---

## Technical notes

- A single HTML file with plain HTML, CSS and JavaScript. No framework and no server.
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 (loaded from cdnjs) creates the reservation PDFs. Creating a PDF needs an internet connection. Without it, use Print and "Save as PDF".
- Data is stored in the browser's `localStorage`. Photos are reduced to about 420 px before being saved to keep the storage small.
- PDF sharing uses the browser's share feature, which works mainly on phones.

---

## Limits that still apply

- Data lives only in the browser of the device used. There is **no backup** and **no sharing between two devices**. Clearing the browser data erases everything.
- WhatsApp always needs one tap from the user. A web page cannot send a message or a file on its own, and it cannot choose the recipient of a file. The user picks WhatsApp and the client's chat in the share screen. Fully automatic sending would need the paid WhatsApp Business API and a small server.
- Sales are recorded one article at a time. A client who buys several articles needs several sales.
- Camera, printing, PDF sharing and WhatsApp were not tested on every device. Please try each one with a test entry.

## Privacy note

The default WhatsApp alert number is stored in the page source. Before publishing the app publicly, for example in a portfolio, remove or replace it, or publish a demo copy with sample data.

---

## Ideas for next versions

- Backup and restore of the data.
- Use on two devices with a shared database.
- Hidden cost price and profit section, protected by a PIN.
- PIN code to open the app.
- Customer credit (items taken and paid later).
- Monthly report with best sellers, as a printable PDF.
- Shopping cart for sales with several articles.
- Barcodes or item codes.
