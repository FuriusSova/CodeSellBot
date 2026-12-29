# CodeSellBot

A Node.js Telegram storefront prototype for Steam codes, account products and balance top-ups. The chat interface connects a product menu to payment checks and file delivery.

## Follow an order through the code

1. [index.js](index.js) handles `/start`, menu selections, quantities and payment messages.
2. [checkAmount.js](checkAmount.js) and [checkTransaction.js](checkTransaction.js) deal with availability and transaction lookup. The latter calls TronScan.
3. [createProduct](createProduct/) contains the product formatting and ZIP packaging routines. The cleanup modules at the repository root modify local files.

## State and testing

The bot uses `BOT_TOKEN` for Telegram polling. Sequelize stores local state in `database/database.sqlite`. Review [variables.js](variables.js) for product settings and integration-specific values.

For a code walkthrough, use synthetic inventory in a disposable copy and mock Telegram and transaction responses. Test an unavailable item and a repeated payment reference before testing delivery. Keep real funds, account data and authentication files out of the test environment. The cleanup routines can remove inventory and generated archives.
