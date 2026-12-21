# DukaanPilot AI

A responsive shop-management prototype for small retailers and independent sellers.

## Current prototype
- Product catalogue with price and stock editing
- Order creation with stock deduction and paid/pending status
- Customer summary derived from orders
- Dashboard metrics and low-stock alerts
- Local assistant demo that recognises simple order requests and answers basic stock/sales questions
- Browser-local persistence with localStorage

## Important limitations
This is a front-end prototype, not a production SaaS. The assistant is rules-based and is not connected to an AI model. Data stays in the current browser and is not backed up, synchronised, encrypted as a business database, or shared between devices. There is no authentication, multi-user access, WhatsApp integration, payment processing, GST invoice compliance, cloud database, or server-side validation.

Do not use real customer personal information or financial secrets in this demo.

## Next production milestones
1. Validate workflows with a small number of shop owners and observe real order entry.
2. Add a secure backend, authentication, tenant isolation, audit logs and encrypted backups.
3. Integrate a hosted language model through a server-side API, with structured output validation and human confirmation.
4. Add compliant invoice generation, exports and role-based access.
5. Add WhatsApp Business Platform integration only after consent, policy and template requirements are handled.
6. Add billing after pricing and product-market fit are validated.

## Run
Open `index.html` in a modern browser or host the `dukaanpilot/` directory on a static web host.
