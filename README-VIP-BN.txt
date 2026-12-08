VIP TOPUP PORTAL — UPDATED PACKAGE

Files:
- index.html: customer website
- admin.html: admin login and content editor
- database.rules.json: Firebase Realtime Database rules
- assets and image files: existing site artwork

What was improved:
1. Admin quick manager buttons can add services, packages, payment display options, quick links and rules.
2. Customer order submission now attempts to save an order request under Firebase Realtime Database path orders/{uid}.
3. Existing design, Firebase Auth and site customizer were retained.

IMPORTANT:
- This package does NOT include a real payment gateway. Payment method cards are display/selection only; do not claim that a payment was received.
- Wallet balance is not charged or changed.
- Admin order review UI is not included yet; orders are stored in Firebase and can be viewed in Realtime Database Console.
- Before production, review Firebase security rules carefully. The included orders rule allows the signed-in owner to write within their own orders node; use a trusted backend/Cloud Functions for status changes, fulfilment and payment verification.
- Confirm the authorised admin UID in admin.html and make sure /admins/{UID} is true in Firebase. The admin account must already exist in Firebase Authentication.
- Apply database.rules.json in Firebase Realtime Database Rules.
- Test with a non-production Firebase project first.
