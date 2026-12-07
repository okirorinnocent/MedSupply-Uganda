# MedSupply Uganda

**A B2B pharmaceutical marketplace connecting pharmacies and clinics with medicine suppliers in Uganda.**

MedSupply Uganda is a browser-based marketplace and operations dashboard. Buyers can browse products, manage a cart, and place orders. Suppliers can apply to sell and, once approved, manage their products and incoming orders. Administrators can review seller applications and oversee inventory, orders, deliveries, and payments.

## Features

- Product catalogue with categories, stock, expiry dates, batch numbers, and NDA numbers
- Buyer accounts, order history, and checkout
- Mobile Money, Cash on Delivery, and Trade Credit payment options
- Supplier applications, admin approval, seller inventory, and incoming-order management
- Admin operations dashboard for inventory, orders, deliveries, and seller approvals
- Uganda Shilling (UGX) price display

## Technology

- Single-page HTML/CSS/JavaScript application (`index.html`)
- Supabase JavaScript client for authentication, database access, and order functions
- Supabase PostgreSQL schema and seller workflow migration (`upgrade3_sellers.sql`)
- Vercel deployment configuration (`vercel.json`)

## Setup

1. Create or use a Supabase project with the database tables, policies, and functions required by the application.
2. Configure the Supabase project URL and publishable client key in the application’s Supabase initialization in `index.html`. Keep secret/service-role keys out of browser code.
3. Apply the required database migrations in order. `upgrade3_sellers.sql` is an incremental migration and its header says it must be run after `upgrade2.sql`; that prerequisite file is not included in this repository. Ensure the base schema and prerequisite migrations are available before applying it.
4. Open `index.html` in a browser for local use, or import the repository into Vercel to deploy. No build step is configured.

## Project naming

**MedSupply Uganda** is the recommended project name. It is already used in the application title and branding, clearly describes the Uganda-focused medical-supply marketplace, and is more meaningful than the current repository name, `pharmacy2`. If you rename the repository, `medsupply-uganda` would be a clear, matching repository slug.
