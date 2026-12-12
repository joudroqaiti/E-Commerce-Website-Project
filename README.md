# E-Commerce-Website-Project
E-Commerce Website Project
# Belle Epoque Parfum

A vintage-styled perfume e-commerce website built with **Node.js, Express, MySQL and EJS**.
The look comes from the original home-page design: striped lilac wallpaper, gilded frames, a Tiffany lamp and a plum velvet sofa.
The home page is rebuilt from layered pieces of that design, and every frame, the sofa and the lamp are real links.

> **Quick demo login:** `demo@example.com` / `Demo@1234` &nbsp;·&nbsp; **Coupons:** `BELLE10` (10 % off), `WELCOME15` (15 % off over 50), `PARFUM20` (20 off over 150)

---

## 1. How to run it

### What you need
* **Node.js 18 or newer** (<https://nodejs.org>) - developed and tested on Node 22
* **MySQL 8 or MariaDB 10.4+ that is installed AND running.** This project stores everything in MySQL (a MongoDB install cannot be used instead).

### Step 0 - get MySQL running (do this once)

The easiest way on Windows is **XAMPP**:
1. Download and install XAMPP from <https://www.apachefriends.org> (you only need the *MySQL* component).
2. Open the **XAMPP Control Panel** and click **Start** next to **MySQL**. It should turn green and show port **3306**.
3. XAMPP's user is `root` with an **empty password**, which is exactly what `.env.example` assumes.

Other options: [MySQL Community Server + Workbench](https://dev.mysql.com/downloads/) or Docker
(`docker run -d --name belle-mysql -e MYSQL_ROOT_PASSWORD=secret -p 3306:3306 mysql:8`, then set `DB_PASSWORD=secret` in `.env`).

### Steps

Open a terminal **inside the project folder** (the one that contains `package.json`).

```bash
# 1. install the packages   (it is "npm install" - not "npx install")
npm install

# 2. create your settings file, then open .env and check DB_USER / DB_PASSWORD (and SESSION_SECRET)
cp .env.example .env            # Windows: copy .env.example .env

# 3. create the database, tables and sample data (11 perfumes, categories, coupons, demo users)
npm run db:init

# 4. start the site
npm start                       # then open  http://localhost:3000
```

**Windows PowerShell:** if it says *"running scripts is disabled on this system"* (or `npm` is not recognised), type `npm.cmd` instead of `npm`
(e.g. `npm.cmd install`, `npm.cmd run db:init`, `npm.cmd start`), or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once.

Make a strong `SESSION_SECRET` with:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Prefer to do step 3 by hand? Run the SQL file yourself: `mysql -u root -p < database/schema.sql`
(or import `database/schema.sql` in phpMyAdmin / MySQL Workbench). It creates a database called `belle_epoque`.

During development you can use `npm run dev` (auto-restarts when you change a file).

### Demo data
| Account | Password | Notes |
|---|---|---|
| `demo@example.com` | `Demo@1234` | Main demo customer |
| `admin@example.com` | `Admin@1234` | **Admin** - can open `/admin` (customers cannot). Admins have no wishlist, dashboard or My orders |
| `aisha@example.com`, `noor@example.com`, `camille@example.com`, `sofia@example.com` | `Demo@1234` | Wrote the sample reviews |

Re-running `npm run db:init` **resets everything** (it drops and recreates the tables).
Remove the demo users before putting the site anywhere public.

---

## 2. What's inside (assignment checklist)

### Mandatory pages
| Page | Route | Notes |
|---|---|---|
| Home | `/` | Layered hero from your design with links, scent-family cameos, product grid with category filter chips plus a sort and price bar (price high to low, name A-Z, top rated...), header with search / login / register / wishlist / cart. Login and register open as **modals** straight from the home page |
| Sign in | `/login` | Also available as a modal; remembers where you came from |
| Register | `/register` | Name, email, password, confirm password, address, phone; client + server validation; email uniqueness check |
| Product details | `/product/:id` | 3 photos with zoom, price, stock, description, reviews and ratings, related perfumes. **Add to cart only works when signed in**, otherwise you are sent to `/login` with a flash message |
| Checkout | `/checkout` | Items from the cart, quantity update, coupon codes, totals, shipping form, payment choice (cash / card on delivery - simulated), order summary |

### Additional pages (9 built, 5 were required)
| Page | Route |
|---|---|
| Wishlist | `/wishlist` (customers only; heart buttons everywhere, move to cart) |
| About us (+ FAQ) | `/about` |
| User dashboard | `/account` (customers only; stats, recent orders, edit profile, change password) |
| Category listing | `/category/:slug` (sort + price filter) |
| Search results | `/search?q=...` (sort, price and category filters) |
| Shopping cart | `/cart` |
| Order history / details | `/orders`, `/orders/:id` |
| Order confirmation | `/order-success/:id` |
| Product reviews & ratings | on `/product/:id` |

### AI feature: voice search (Web Speech API)
Click the **microphone** in the search bar (or the "Search by voice" button on the home page), allow microphone access and say something like
*"cherry blossom"* or *"show me floral perfumes"*. The words are cleaned up ("show me", "please" are removed) and sent to the normal search page.
* Code: `public/js/voice-search.js` (uses `SpeechRecognition` / `webkitSpeechRecognition`)
* Shows a live "Listening…" bubble with the words it hears, and friendly messages for *blocked microphone*, *no speech*, *no internet* or *unsupported browser*
* Works in **Chrome, Edge and Safari**, on `https://` or `http://localhost`. Firefox does not support the API (the button explains this)
* Chrome sends the audio to Google's speech service to transcribe it, so it needs an internet connection
* Bonus: live **search suggestions** while typing (`/api/suggest`, SQL `LIKE`)

### Security features (the 4 required ones)
| # | Feature | How it is done | Where |
|---|---|---|---|
| 1 | **Password hashing** | `bcryptjs` with 12 salt rounds (the code never allows fewer than 10). Only the hash is stored in `users.password_hash`; login uses `bcrypt.compare`. | `routes/auth.js`, `routes/account.js` |
| 2 | **SQL-injection prevention** | Prepared statements everywhere: `mysql2` `execute()` with `?` placeholders. User input is never joined into SQL text. | all of `routes/`, `lib/` |
| 3 | **XSS prevention** | EJS `<%= %>` (escaped) for every piece of user data; `<%- %>` is only used to include partials. All incoming text is **sanitised** (HTML tags and control characters stripped) before it reaches any route. | `views/`, `middleware/sanitize.js` |
| 4 | **Authentication & authorisation** | Session-based login (`express-session`). `requireLogin` middleware protects `/cart`, `/checkout`, `/wishlist`, `/account`, `/orders`; `requireRole('admin')` protects `/admin`. `customersOnly` sends an admin who opens `/wishlist`, `/account` or `/orders` to `/admin`. Roles: `user` and `admin`. | `server.js`, `middleware/auth.js` |

Nothing else is claimed as a security feature. `express-validator` is used for form messages and basic input checks (it also trims and checks the sanitised fields).

---

## 3. Project structure

```
belle-epoque-parfum/
├── server.js              # app setup: sessions, sanitising, route protection, routes, error pages
├── config/db.js           # MySQL connection pool (reads .env)
├── routes/                # shop.js · auth.js · product.js · cart.js · checkout.js · wishlist.js · account.js · admin.js
├── middleware/            # auth.js (requireLogin / requireRole / customersOnly) · sanitize.js (input sanitising) · locals.js (flash, header counts)
├── lib/                   # catalog.js (product queries) · cart.js (totals, coupons) · helpers.js
├── views/
│   ├── pages/             # one .ejs file per page
│   └── partials/          # head, header, footer, product-card, forms, modals, icons...
├── public/
│   ├── css/style.css      # the whole design (lilac wall, gilded frames, plaques)
│   ├── js/app.js          # menus, modals, wishlist + quick add (fetch), suggestions, validation
│   ├── js/voice-search.js # Web Speech API voice search
│   ├── images/hero/       # layers cut from your home-page design
│   ├── images/products/   # the 11 perfume photos (+ 2 close-ups each)
│   └── fonts/             # Pinyon Script, Cormorant Garamond, Jost (self-hosted, OFL licence)
├── database/schema.sql    # tables + sample data
├── scripts/init-db.js     # `npm run db:init`
├── docs/                  # ER diagram (PNG + Mermaid source) and the Code Guide PDF
└── .env.example
```

### Database / ER diagram
Schema: `database/schema.sql`. Diagram: `docs/er-diagram.png` (source: `docs/er-diagram.mmd`, you can paste it into <https://mermaid.live> to edit).

```mermaid
erDiagram
    USERS ||--o{ CART_ITEMS : has
    USERS ||--o{ WISHLIST : saves
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ ORDERS : places
    CATEGORIES ||--o{ PRODUCTS : groups
    PRODUCTS ||--o{ PRODUCT_IMAGES : has
    PRODUCTS ||--o{ CART_ITEMS : in
    PRODUCTS ||--o{ WISHLIST : in
    PRODUCTS ||--o{ REVIEWS : receives
    PRODUCTS |o--o{ ORDER_ITEMS : "sold as"
    ORDERS ||--|{ ORDER_ITEMS : contains
```

---

## 4. Customising

* **Products, prices, stock, descriptions** are sample data. Edit them in `database/schema.sql` (then `npm run db:init`) or directly in the `products` table. Put new photos in `public/images/products/` and register extra photos in `product_images`.
* **Currency / delivery** - `CURRENCY_SYMBOL`, `SHIPPING_FLAT` and `FREE_SHIPPING_OVER` in `.env`.
* **Colours** - the CSS variables at the top of `public/css/style.css` (`--wall-dark`, `--wall-light`, `--floor`, `--plum`...).
* **Hero design** - the pieces live in `public/images/hero/` and are positioned with percentages in `style.css` (`.p-left`, `.p-centre`, `.p-sofa`...). Where each frame links to is in `views/pages/home.ejs`. If you have the original frames, lamp and sofa as separate transparent PNGs, swap them in for sharper results.

## 5. Putting it on GitHub

```bash
git init
git add .
git commit -m "Initial commit: Belle Epoque Parfum"
git branch -M main
git remote add origin https://github.com/<your-username>/belle-epoque-parfum.git
git push -u origin main
```
`.gitignore` already keeps `node_modules/` and your private `.env` out of the repo. The brief says the commit history is checked, so commit in small steps with clear messages as you go.

## 6. Troubleshooting

| Problem | Fix |
|---|---|
| `Could not connect to MySQL` + *Nothing is listening on 127.0.0.1:3306* | MySQL is not installed or not started - do **Step 0** (start MySQL in the XAMPP Control Panel) |
| `Could not connect to MySQL` + *refused the user name or password* | Check `DB_USER` / `DB_PASSWORD` in `.env` (XAMPP: `root` and an empty password) |
| `npx install` says *could not determine executable to run* | The command is `npm install` (npm, not npx) |
| `ER_NOT_SUPPORTED_AUTH_MODE` / `caching_sha2_password` | Use `mysql2` (already installed) with MySQL 8 - or recreate the user with `mysql_native_password` |
| `Unknown database` / tables missing | Run `npm run db:init` |
| `EADDRINUSE: port 3000` | Change `PORT` in `.env` |
| The voice button says it isn't supported | Use Chrome, Edge or Safari, and open the site at `http://localhost:3000` (not via a LAN IP over plain http) |

## 7. Notes and limits
* Payment is **simulated** (cash / card on delivery). No card data is collected.
* Sessions are kept in memory (fine for a demo; for real deployment use a session store such as `express-mysql-session`).
* Admin accounts are staff accounts: they see the admin panel, not the customer wishlist, dashboard or My orders pages.
* The admin area (`/admin`) is small on purpose: dashboard, edit price/stock/featured, and a list of all orders. Coupon management and adding new products are not included.
* The perfume photos belong to their respective brands - fine for a class project, but you need the rights to use them on a real shop.
