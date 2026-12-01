# DOOR BD — Regular Order Landing Page

Regular-order page for **DOOR BD Skincare and Cosmetics**
(facebook.com/doorbdskincare), in the Page's pink / dark-purple theme
(based on Babu's redesigned pre-order page).

- **Live:** https://doorbd-order.vercel.app (Vercel, free Hobby plan)
- **Model:** regular order — the customer pays ONLY the delivery charge
  (**৳150, flat**) in advance; the product price is paid Cash on Delivery.
  The team confirms the product total by phone.
- **Products:** Rouran Anti Hair Loss Shampoo, Natural Seven Shampoo Bar Soap
  (product prices are NOT shown on the page yet — add when provided).
- **Advance payment:** Mobile Wallet — Send Money to **01712516713**
  [Personal] (bKash / Nagad / Upay / Rocket) + required "Last Number" field
  + optional transaction screenshot; or Bank Transfer — BRAC Bank PLC,
  SABBIR HUSSAN KHAN, A/C 1078700580001, Netrokona SME/Krishi Branch,
  Routing 060720746 + receipt upload.
- **Partial lead capture:** typing name/phone auto-saves the order as
  "Partial" (debounced, and on page hide), so unsubmitted orders are not
  lost. Each visitor keeps ONE row in the Sheet (matched by Lead ID),
  flipping to "Complete" on submit.

## Backend

ONE Google Sheet — **"DoorBD Pre-Order Leads"** — with TWO tabs:
"Leads" (pre-orders) and "Orders" (regular orders). Both pages post to the
same Apps Script web app (the unified backend in `apps-script.gs`, also
used by the pre-order page); it routes by the payload's `type` field
('order' → Orders tab) and uses LockService, so simultaneous saves cannot
overwrite each other. Screenshots/receipts go to the Drive folder
"DoorBD Receipts". Orders columns: Time | Lead ID | Status | Full Name |
Phone | Email | Products | Address | Payment Method | Receipt URL |
Page URL | Last Number | Delivery Charge | Delivery Area.

## Files

- `index.html` — the whole page (HTML + CSS + JS, no build step)
- `images/` — product photos (shared with the pre-order page)
- `apps-script.gs` — backend source (deployed copy lives in Apps Script)
