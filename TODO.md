# MedusaJS Payment Integration TODO

- [x] Step 1: Research package name - no NPM package found. Creating custom module src/modules/payment-medusajs (like email-notifications).
- [x] Step 2: Create src/modules/payment-medusajs/services/medusajs-payment.ts (basic mock service)
- [x] Step 3: Create src/modules/payment-medusajs/index.ts
- [x] Step 4: Update src/lib/constants.ts with env vars (MEDUSAJS_PAYMENT_API_KEY)
- [x] Step 5: Update medusa-config.js to add provider
- [x] Step 6: Run `pnpm build && pnpm dev` to test (build succeeded)
- [ ] Step 7: Verify in admin dashboard
