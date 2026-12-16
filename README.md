# Bank Deposit Report (Payout Reconciliation)

Shopify embedded app. Matches every Shopify Payments payout to its orders and customers.

- Hosted on GitHub Pages: upload `index.html` and the `vendor` folder.
- Opened outside Shopify Admin, the app runs in Demo Mode (client's Nov 12, 2026 sample).
- Inside Shopify Admin, use the "Demo Mode" button in the header to switch between real data and the demo.

Required access scopes: read_orders, read_customers, read_shopify_payments_payouts (plus read_shopify_payments_accounts if Shopify asks for it),
protected customer data (name, email, address), and read_all_orders for orders older than 60 days.
