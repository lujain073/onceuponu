# Prompt for Replit Agent — Once Upon U (paste everything below)

The finished front-end is in this repository (`index.html` + `img/`). I'm uploading the finished front-end of my e-commerce website **Once Upon U** (personalized children's storybooks, Jordan). Files: `index.html` and the `img/` folder. **Keep the design exactly as it is** — same colors, fonts, layout, animations, Arabic RTL / English LTR, mega menu, chatbot, name constellation and gift wrapping. Do not redesign anything.

Turn it into a real full-stack app with a secure **admin panel**. Use Replit's built-in PostgreSQL database, App Storage, Secrets and Auth.

## 1. Move hard-coded data into the database
Today these are JavaScript constants inside `index.html`. Move them to the database and load them through an API:
- `PRODUCTS`: products with bilingual title/short/long description, age, pages, prices per format (printed, pdf — a price may be empty = "Price coming soon"), formats, digital-only flag, cover, gallery images (with captions and page ratio), preview images, "what's included", story values/highlights, categories, isNew, enabled, genderRequired, personalization text templates (dedication + sample line, AR/EN, boy/girl), SEO title/description AR/EN.
- Current products: **Nay and the Little Star Keeper** (printed 18 JOD, PDF 7 JOD) and **The Little Dinosaur Friend / صديقي الديناصور** (digital PDF only, 7 JOD, ages 4–7, 17 pages, character gender required). Keep digital and printed offerings separate.
- `CATS`: categories (EN/AR), editable
- `SETTINGS`: currency JOD, WhatsApp 962797554446, phone 0797554446, email lujainahmad073@gmail.com, CliQ alias 0797554446, cash-on-delivery for printed books, gift wrap price 3 JOD
- `SHIP`: delivery 3 JOD inside Amman, 5 JOD outside Amman
- Editable site texts: homepage hero, FAQ, About, privacy policy, footer (EN + AR)

## 2. Orders (real, saved in the database)
When a customer places an order, save: order reference, customer name, Jordanian phone (07[789]XXXXXXX), email, city, area, street, items (story, child's name, age, gender / character gender, book language, dedication, format, quantity, gift wrap yes/no (+3 JOD, printed only), gift card message), subtotal, delivery fee, total, payment method (COD or CliQ), CliQ transfer reference, marketing consent, created date.
- Order statuses: Pending, Confirmed, In Production, Ready to Ship, Shipped, Delivered, Cancelled
- Payment status: for CliQ orders "Awaiting CliQ confirmation" until admin marks "Paid". **Never auto-mark payments as paid.**
- Recalculate all prices and delivery fees on the server — never trust prices sent from the browser.
- Customer can check order status with order reference + phone number (simple "Track my order" page).
- Remove the "Preview build" banner once orders are really saved.

## 3. Children's photos (very important — privacy)
- Upload the child's photo to **private** App Storage only after parental consent is ticked. No public URLs.
- Only logged-in admins can view/download photos, through a protected route.
- Accept JPG/PNG only, max 8 MB, validate on the server.
- Automatic deletion of photos 60 days after the order is Delivered (setting editable in admin). Use a scheduled job.
- Never use photos for marketing unless the order has marketing consent.

## 4. Admin panel at `/admin`
- Login with Replit Auth (or email + password with hashed passwords). Only users with role `admin` can enter. Protect every admin API route **on the server**.
- **Dashboard:** total orders, revenue, pending orders, awaiting CliQ payment, completed orders, best-selling products, recent activity.
- **Orders:** list, search (reference, name, phone), filter by status and payment, order details with personalization info, gift message, download child photo, change status, mark CliQ as paid, internal notes, export to CSV.
- **Products:** add / edit / delete / enable-disable, upload cover and sample pages, edit prices, formats, categories, EN + AR text.
- **Categories:** add / edit / delete (EN + AR).
- **Content:** edit homepage hero, FAQ, About, privacy policy, footer, SEO title and description per page (EN + AR).
- **Customers:** list with contact info and order history.
- **Settings:** delivery fees (Amman / outside Amman), gift wrap price, CliQ alias, WhatsApp, phone, email, social links, photo retention days, cash-on-delivery on/off.
- Admin panel must work well on mobile, in Arabic and English, using the same brand colors (navy #0B1640, gold #FFD166, cream #FFF7E6).

## 5. Security
- All secrets in Replit Secrets, never in the code.
- Input validation on every API route, rate-limit the order and upload endpoints.
- No admin data or customer data exposed to the public site.

## 6. Keep working
- The Story Helper chatbot, gift wrapping, name constellation, mega menu and WhatsApp button must keep working and read prices/settings from the database.
- Add a sitemap.xml, robots.txt, and hreflang tags (ar / en).

When you finish, give me: how to create my admin account, how to publish, and a list of anything that still needs my input.
