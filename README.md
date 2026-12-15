# 🛍️ Gestion de Boutique

![Version](https://img.shields.io/badge/version-4.0-5b3de8)
![Single file](https://img.shields.io/badge/app-single%20HTML%20file-orange)
![No backend](https://img.shields.io/badge/backend-none-green)
![Language](https://img.shields.io/badge/interface-fran%C3%A7ais-blue)

A lightweight web app to manage the **stock, sales, reservations and expenses** of a small retail shop.

I built it for my mother's shop in Yaoundé, Cameroon (**Ets Emma Shop**, ready-to-wear for men and women), which sells clothes, shoes, bags and accessories. It is designed for someone who is not comfortable with technology: **French interface, large text, large buttons, simple screens.**

> **Live demo:** _add your GitHub Pages link here_

## Screenshots

| Home | Stock |
|------|-------|
| ![Home screen with sales, expenses, stock value and reservations](docs/home.png) | ![Stock list with sizes, photos and actions](docs/stock.png) |

| Sale receipt | Reservation receipt |
|--------------|---------------------|
| ![Sale receipt](docs/sell.png) | ![Reservation receipt with payments](docs/reservation.png) |

---

## Table of contents

- [Features](#features)
- [Quick start](#quick-start)
- [Customise the shop details and logo](#customise-the-shop-details-and-logo)
- [Deploy on GitHub Pages](#deploy-on-github-pages)
- [Technical notes](#technical-notes)
- [Data and privacy](#data-and-privacy)
- [Known limitations](#known-limitations)
- [Version history](#version-history)
- [Roadmap](#roadmap)
- [License and author](#license-and-author)

---

## Features

### 📦 Stock
- Items organised by category: bags, jewelry, perfumes, scarves, women's / men's / children's shoes, women's and men's slippers, trousers, jeans, bermudas, polos, shirts, T-shirts, men's and children's suits, children's dresses, girls' dresses, socks, plus **Autre homme**, **Autre femme** and **Autre enfant** for anything else.
- Several sizes per item, each with its own quantity (shoe sizes, S to XXXL, waist sizes, suit sizes, children's ages), plus a custom size field.
- A photo for each article.
- Search, filters by category and by status (*En stock*, *Bientôt fini*, *Fini*), list or photo-grid view, and pagination.
- Restock, count correction, price change and delete actions on every article.
- **Delete all stock** in one go, protected by a double confirmation (summary, then typing `SUPPRIMER`).
- No buying price is stored, only the usual selling price.

### 💰 Sales (with a basket)
- **Search the article first** (by name, with a category filter), then choose the sizes and quantities.
- **Several articles and several sizes for one client, on one receipt.** Example: 2 women's shoes (one size 39, one size 40) and 2 men's suits are added to the basket, then sold in one go.
- For each article, a quantity can be typed for **each available size at once**, with the remaining stock shown under every size.
- Each line has its own **price of the day**, so the client can bargain article by article. The app shows the difference from the usual price and records the price actually charged.
- At checkout: total to pay, **payment mode** (cash, Orange Money, MTN MoMo, other), client name and a remark.
- **Printable sale receipt** listing all articles, with the shop header and logo (see below). It can also be shared as a **PDF**, and reprinted later from the recent sales list.
- Recent sales are grouped by receipt. A whole sale can be undone, which puts all its articles back in stock.
- After each sale, a button opens WhatsApp with the full list of articles ready to send to the owner's number. A daily summary can also be sent.

### 📌 Reservations
- **Search for articles before reserving**, exactly like in the sales screen (name search, category filter).
- One reservation can contain **many articles**, with several sizes of the same article added at once, each line with its own quantity and agreed price.
- Records the client's name and phone, the advance paid, the remaining balance and the planned pick-up date.
- Reserved articles are taken out of stock straight away.
- Further payments can be added. Marking the articles as handed over (only possible once fully paid) records the sales, grouped under one receipt. Cancelling puts everything back in stock.
- The **receipt** (screen, print and PDF) has the shop header and logo, the client's details, all articles with photos, the total, the advance, the balance and the payments. When a reservation is saved, the PDF is created automatically and the phone's share screen opens so it can be sent to the client on WhatsApp (this can be turned off with a checkbox).

### 🧾 Receipts
- Every receipt (sale and reservation) shows, at the top left, the shop name, activity, **NIU**, phone, WhatsApp number and address, and the **shop logo at the top right**.
- The same header appears on the printed receipt and on the PDF.

### 🕒 History and traceability
- Every stock movement is recorded with its date and time: arrivals, sales, reservations, cancellations, corrections, price changes and deletions, with the size and the quantity left.
- History can be filtered by article or by period (all, today, this month), printed, and deleted (the whole displayed list or line by line). Deleting history does not change stock or sales totals.

### 🧾 Expenses and home screen
- Expenses with date and time, and monthly totals.
- The home screen shows sales today and this month, expenses this month, what is left (sales minus expenses), the value of the stock, reservations in progress with the amount still to collect, items running low, and stock by category.

### 🎨 Design
- Violet, white and light lavender style, inspired by a modern dashboard.
- Floating rounded menu on phones, sidebar with logo on computers.
- Background choice: *Gris clair*, *Blanc* or *Sombre*.
- The screen keeps its scroll position after an action. Confirmations appear as a short floating notice, and the WhatsApp button floats above the menu.

---

## Quick start

1. Download `index.html` from this repository.
2. Open it in a browser (Chrome recommended), on a phone or a computer. No installation, account or server is needed.
3. Add the articles in **Stock**, with their usual price, sizes and quantities.
4. In **Vendre**, search an article, enter the quantities per size, add it to the basket, repeat for the other articles, then save the sale.
5. In **Réserver**, enter the client, add the articles the same way, enter the advance, then save.
6. Record expenses in **Dépenses**, and check **Accueil** for totals and low-stock alerts.

The WhatsApp number that receives sale alerts can be changed on the home screen (**Alertes WhatsApp**).

## Customise the shop details and logo

The shop information printed on receipts is stored in two constants in the page source, near the sales code:

```js
const SHOP={name:"Ets Emma Shop",sub:"Prêt-à-porter Mixte",niu:"...",tel:"...",wa:"...",addr:"..."};
const LOGO="data:image/jpeg;base64,...";
```

- Edit the values of `SHOP` to change the name, activity, NIU, phone, WhatsApp number or address.
- To change the logo, resize your image to about 640 px wide, convert it to a base64 JPEG data URI, and replace the value of `LOGO`.

## Deploy on GitHub Pages

The app is a single static file, so it can be hosted for free:

1. Make sure the file is named `index.html` and sits at the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, the app is available at `https://<your-username>.github.io/<repository-name>/`.

On a phone, open the link and use **Add to Home screen** to get an app-like icon.

---

## Technical notes

- A single HTML file with plain HTML, CSS and JavaScript. No framework, no build step, no server.
- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, loaded from cdnjs, creates the PDFs (sale and reservation receipts) from one shared generator. Creating a PDF needs an internet connection. Without it, use *Print* then *Save as PDF*.
- Data is stored in the browser's `localStorage`. Photos are reduced to about 420 px before being saved to keep the storage small. The logo is embedded in the file (about 23 KB).
- Sales are stored one line per article, and lines of the same sale share a receipt identifier (`rid`). Sales recorded before V4 keep working: each old sale is treated as a receipt of one line.
- PDF sharing uses the browser's Web Share feature, which works mainly on phones.
- Receipts and history use the browser's print dialog, with print styles that hide the menus.

## Data and privacy

- All data stays in the browser of the device used. Nothing is sent to a server.
- **Before publishing the app publicly**, check the personal details stored in the page source: the default WhatsApp number (the `wa:` value near the top of the script) and the `SHOP` constant (NIU, phone numbers, address). Replace or remove them. For a portfolio, publish a demo copy with sample data.

## Known limitations

- Data lives only in the browser of the device used. There is **no backup** and **no sharing between two devices**. Clearing the browser data erases everything.
- WhatsApp always needs one tap from the user. A web page cannot send a message or a file on its own, and it cannot choose the recipient of a file. The user picks WhatsApp and the client's chat in the share screen. Fully automatic sending would need the paid WhatsApp Business API and a small server.
- A sale created from a handed-over reservation cannot be undone from the sales list (the stock was already taken out when the reservation was made).
- Camera, printing, PDF sharing and WhatsApp have not been tested on every device. Please try each one with a test entry.

---

## Version history

### Gestion de Boutique V4.0 (current)
- **Basket for sales:** several articles and several sizes for one client, on a single receipt (for example 2 women's shoes in sizes 39 and 40, plus 2 men's suits).
- **Quantity per size:** type the quantity for each available size in one step.
- **Reservations with search:** the same article search and category filter as in the sales screen, and many articles for the same client on one receipt.
- **New receipt header:** shop name, activity, NIU, phone, WhatsApp, address, and the logo at the top right, on screen, in print and in the PDF.
- **PDF for sale receipts**, in addition to the reservation PDF, with a shared PDF generator.
- Sales grouped by receipt in the recent sales list, and whole-sale undo.
- The WhatsApp sale alert lists all articles of the sale.

### Gestion de Boutique V2.1
- **Faster selling:** search the article before selling, with a category filter.
- **Sale details:** payment mode (cash, Orange Money, MTN MoMo, other), client name and remark, also shown in recent sales and in the WhatsApp alert.
- **Printable sale receipt** after each sale, reprintable from recent sales.
- **Delete all stock** with a double confirmation.

### Gestion de Boutique V2.0
- **Renamed** Gestion de Boutique everywhere: page, menu, WhatsApp messages, receipts and PDF.
- **New menu:** floating rounded bar on phones, sidebar with logo on computers.
- **Multi-article reservations:** one client, several articles, one advance, one receipt.
- **New category:** Autre enfant (children's sizes, 2 to 14 years).
- **PDF only for clients:** the WhatsApp text message option for reservations was removed.
- **Automatic PDF** prepared as soon as a reservation is saved.
- **Better navigation:** the page no longer jumps back to the top after an action, and messages and the WhatsApp button stay visible.
- Old single-article reservations are converted automatically.

### Delph Shopping V2.0
- Translated to French, with larger text and buttons.
- Buying price removed. The home screen shows sales, expenses and what is left.
- More categories, sizes per item with a quantity for each size, variable selling price recorded at each sale.
- Stock history with date and time, photos on articles, printing of the history.
- WhatsApp alerts after sales and a daily summary.
- Reservations for a single article, with receipt.
- Redesign in violet with sidebar, filters, list/grid switch and pagination.
- Background choice and history deletion.

### Delph Shopping V1.0
- First version in English: stock, sales, expenses, and a home screen with daily and monthly totals.
- Each item had a buying price, so profit was calculated.

---

## Roadmap

- [ ] Backup and restore of the data
- [ ] Use on two devices with a shared database
- [ ] Hidden cost price and profit section, protected by a PIN
- [ ] PIN code to open the app
- [ ] Customer credit (items taken and paid later)
- [ ] Monthly report with best sellers, as a printable PDF
- [x] Shopping cart for sales with several articles (one receipt)
- [ ] Barcodes or item codes

## License and author

_Add a license (for example MIT) by creating a `LICENSE` file, and write its name here._

Built by **_Ryan Parker Tchouamo Tchouamo_** for my mother's shop in Yaoundé. Feedback and ideas are welcome: open an issue.
