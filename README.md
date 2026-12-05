# ShopLedger

ShopLedger is a small Node.js and Express web app for shop billing, inventory tracking, customer khata, and GST invoices. It serves a browser-based point-of-sale interface and stores application data in a local JSON file.

## Features

- Browse and search products by category, name, SKU, or HSN.
- Preview order totals, coupons, and GST before placing an order.
- Create and cancel orders and review order history.
- Track customer credit balances and record settlements.
- Print GST invoices and compare invoice calculations with the order ledger.
- Review stock levels and reorder indicators.

## Technologies

- Node.js and Express 4
- JavaScript, HTML, and CSS
- JSON file storage
- Node.js built-in test runner (`node:test`)

## Prerequisites

Install Node.js and npm. The project does not declare a required Node.js version in `package.json`; this checkout was inspected in an environment with Node.js 26.14.0 and npm 11.21.3.

## Installation and run

From the project root:

```sh
npm install
npm start


## `RUN_COMMANDS.md` — proposed draft

```markdown
# ShopLedger run commands

Run these commands from the project root.

## Check installed tools

```sh
node --version
npm --version

npm install


## `.gitignore` — proposed update

The existing file already ignores `node_modules/`, `.DS_Store`, backups, and temporary database JSON files. I propose preserving those rules and adding common local logs, coverage output, and environment files:

```gitignore
node_modules/
.DS_Store
*.bak
data/*.tmp.json
*.log
coverage/
.env
.env.*
!.env.example
