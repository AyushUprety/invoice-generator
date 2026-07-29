# Invoice Generator

A browser-based React application for creating, previewing, downloading, and printing invoices.

[Open the live app](https://bill-generator-umber.vercel.app)

## Features

- Add invoice and client details
- Create line items with quantities and prices
- Apply tax rates and discounts
- Preview the completed invoice
- Export the invoice as a PDF
- Print directly from the browser

## Built with

- React 17 and Create React App
- Tailwind CSS and Headless UI
- `html-to-image` for rendering the invoice preview
- jsPDF for PDF export

## Run locally

```bash
git clone https://github.com/AyushUprety/invoice-generator.git
cd invoice-generator
npm install
npm start
```

The development server opens at [http://localhost:3000](http://localhost:3000).

## Production build

```bash
npm run build
```

## Data handling

Invoice data is entered and processed in the browser. The current application does not provide server-side storage, user accounts, or invoice history.
