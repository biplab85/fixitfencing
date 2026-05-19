# FiXiT Fencing

Custom WordPress site for **FiXiT Fencing** — a licensed Sydney fencing contractor (NSW lic. #311248C).
Reference site: <https://fixitfencing.com/>.

This repo holds the bespoke theme, must-use plugins, seeders, and a base DB dump. WordPress core,
default themes, uploads, and `wp-config.php` are intentionally **not** tracked (see `.gitignore`).

> **Full project plan, brand direction, IA, security checklist, and timeline live in [`task.md`](./task.md).**
> Read that first if you're picking the project up.

---

## Stack

- WordPress (latest) on PHP 8.2+ / MySQL 8
- Custom DB prefix: **`ff_`** (set in `wp-config.php` — do not change)
- Custom theme: [`wp-content/themes/fixit-fencing/`](./wp-content/themes/fixit-fencing)
- Must-use plugins:
  - [`wp-content/mu-plugins/fixit-cpts/`](./wp-content/mu-plugins/fixit-cpts) — CPTs (`ff_service`, projects, testimonials, hero) + taxonomies
  - [`wp-content/mu-plugins/ff-security.php`](./wp-content/mu-plugins/ff-security.php) — runtime hardening
- ACF Pro for field groups (exported to PHP, version-controlled — see `task.md` §5)
- Front-end slider: Swiper.js
- Local dev: **WampServer** on Windows (this checkout lives at `E:\wampserver\www\sklentr\fixitfencing`)

---

## Local setup (WAMP / Windows)

1. Clone into the Wamp webroot: `E:\wampserver\www\sklentr\fixitfencing`.
2. Install WordPress core into the same directory (core files are gitignored — use WP-CLI or unzip a fresh `wordpress.zip`).
3. Create a local MySQL database and user. Grant least-privilege (no `GRANT`, no `FILE`, no `SUPER`).
4. Copy `wp-config-sample.php` → `wp-config.php` and set:
   ```php
   $table_prefix = 'ff_';
   define( 'DISALLOW_FILE_EDIT', true );
   define( 'FORCE_SSL_ADMIN', false ); // local only
   ```
   Fresh salts: <https://api.wordpress.org/secret-key/1.1/salt/>.
5. Import the base schema + seed data:
   ```powershell
   mysql -u <user> -p <db_name> < db/ff_fixitfencing.sql
   ```
6. Start Wamp and visit <http://localhost/sklentr/fixitfencing/> (or your configured vhost).
7. Activate the **FiXiT Fencing** theme from `wp-admin → Appearance → Themes`.

Local admin credentials and any third-party keys are kept out of git in `.credentials.local.md`
(gitignored) — ask the project owner if you need access.

---

## Project layout

```
/                            WordPress webroot (core files gitignored)
├── wp-content/
│   ├── themes/fixit-fencing/        ← custom theme (front-page, single-ff_service, etc.)
│   ├── mu-plugins/
│   │   ├── fixit-cpts/              ← CPT + taxonomy registration
│   │   ├── fixit-cpts.php           ← loader
│   │   └── ff-security.php          ← header / login / XML-RPC hardening
│   └── plugins/                     ← third-party plugins (gitignored by default)
├── _tools/                          ← seeders + WP-CLI (not deployed)
│   ├── wp-cli.phar
│   ├── seed-services.php
│   ├── seed-projects.php
│   ├── seed-hero.php
│   ├── seed-testimonials.php
│   ├── seed-service-galleries.php
│   └── reseed-services-live.php
├── db/
│   └── ff_fixitfencing.sql          ← base schema + seed dump
├── .htaccess                        ← rewrite + hardening rules
├── task.md                          ← full project plan (read this)
└── FixIt-Fencing-Website-Content.html  ← scraped reference content
```

---

## Seeding content

The `_tools/` scripts populate the custom post types from the scraped reference content. Run from
the project root via WP-CLI:

```powershell
php _tools/wp-cli.phar eval-file _tools/seed-services.php
php _tools/wp-cli.phar eval-file _tools/seed-service-galleries.php
php _tools/wp-cli.phar eval-file _tools/seed-projects.php
php _tools/wp-cli.phar eval-file _tools/seed-hero.php
php _tools/wp-cli.phar eval-file _tools/seed-testimonials.php
```

`reseed-services-live.php` is the live-site refresh variant — **do not** run against production
without confirming with the owner.

---

## Content model (quick reference)

Full schema in `task.md` §5. Highlights:

- **`ff_service`** — 8 services (Colorbond, Hardwood, Lap & Cap, Closed Pailing, Ezy Clip, Aluminium Slats, Retaining Walls, Gates). ACF flexible-content body, gallery, slider settings, homepage toggle + manual order.
- **`project`** — filterable gallery, `project_category` + `project_suburb` taxonomies, linked to a related `ff_service`.
- **`testimonial`**, **`service_area`**, **`faq`** — supporting CPTs.
- **Hero slider** — ACF Options Page, unlimited slides, no hard-coded content.
- **Global Site Options** — phone, email, ABN, license #, socials, hours, footer copy.

---

## Australian localisation

- Australian English (`colour`, `aluminium`, `metres`).
- Phone: `04XX XXX XXX` with `tel:+61` links.
- Date `DD/MM/YYYY`, timezone `Australia/Sydney`, currency `AUD`.
- Display ABN + lic. #311248C in footer.

---

## Security

The full hardening checklist is in `task.md` §10. The non-negotiables for any environment:

- Custom DB prefix `ff_`, least-privilege DB user.
- `wp-config.php` chmod 600, `DISALLOW_FILE_EDIT` on in production.
- XML-RPC disabled, user enumeration blocked, `/wp-admin/` behind a custom slug.
- 2FA mandatory for admin/editor roles.
- Daily encrypted backups → off-site (S3 `ap-southeast-2`).
- Cloudflare WAF + rate limits on `/wp-login.php`, `/wp-json/`, form endpoints.

---

## Contact

Business: FiXiT Fencing · 0426 88 11 88 · fixitfencing@outlook.com · Kellyville, NSW.
