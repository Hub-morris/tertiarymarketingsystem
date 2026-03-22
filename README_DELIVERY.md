Delivery options and setup guide
=================================

This document explains the recommended ways to deliver the Laravel project to a non-hosted client machine and gives step-by-step instructions to make sure it runs on their Windows laptop/desktop.

Two recommended approaches
-------------------------

1) Quick local delivery (recommended for non-technical clients who can install a couple of tools)
   - Use SQLite (no separate database server).
   - Pre-build assets (so client does not need Node.js if you deliver built assets).
   - Provide a one-click PowerShell setup script (included) that automates install, migrations, storage link and starts the server.

2) Docker (recommended for reliability and cross-platform consistency)
   - Requires Docker Desktop on the client's machine.
   - Uses containers so there are no PHP/Composer/Node version differences.
   - Use Laravel Sail (or a docker-compose file) to run the stack.

Which one to pick?
- If the client is comfortable installing Docker Desktop, go with Docker (Sail) — it's the most reproducible.
- If the client prefers a minimal installation and you can pre-build assets and use SQLite, choose the Quick local delivery.

What I added to this repo
- `README_DELIVERY.md` (this file) — detail and steps.
- `scripts/setup-windows.ps1` — a PowerShell setup script that automates the Quick local delivery steps on Windows.

Quick instructions for you (the developer) before shipping
-------------------------------------------------------
1. Build production assets so the client doesn't need Node (optional but recommended):

   # from project root (your machine with Node installed)
   npm ci
   npm run build

   This produces compiled files (Vite) that land in `public/` (or wherever your build outputs). Commit these built files to the delivery zip if you prefer the client not to have Node.

2. Prepare an .env.example for the client: ensure `APP_NAME`, `APP_URL` are generic. Do NOT commit secrets (APP_KEY, SMTP passwords). The setup script will generate an APP_KEY.

3. Create a SQL dump if you want to deliver pre-populated data (optional). For SQLite we include a database file instead of a dump.

How the included `scripts/setup-windows.ps1` works
------------------------------------------------
- Checks for PHP and Composer and exits with an instruction if missing.
- Copies `.env.example` to `.env` if `.env` doesn't exist.
- Runs `composer install` to install PHP dependencies.
- Generates an `APP_KEY`.
- Creates `database/database.sqlite` if missing and sets DB_CONNECTION=sqlite in the `.env`.
- Runs database migrations and seeders (if available).
- Runs `php artisan storage:link`.
- If `npm` is available it will also `npm ci` and `npm run build`.
- Starts the PHP built-in server at http://127.0.0.1:8000.

How the client runs the delivered project (short)
------------------------------------------------
Prerequisites on the client's Windows machine:
- Install PHP 8.0+ (the project requires PHP 8+). Recommend using Laragon or WSL/PHP or PHP for Windows.
- Install Composer (https://getcomposer.org/).
- Optionally: Docker Desktop (if you choose Docker delivery) or Node.js (only if you didn't prebuild assets).

Steps for the client (PowerShell)
1. Unzip the project folder.
2. Open PowerShell inside project root and run as normal user (not necessarily admin):

   # give the script execution permission once (if needed)
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

   # run setup script (this will take a few minutes)
   .\scripts\setup-windows.ps1

3. Open the browser and navigate to http://127.0.0.1:8000.

If the project uses email or external services, the script does not enable them. For a client preview it's common to use file-based logs and Mailtrap or MailHog (we can include optional instructions).

Support and verification checklist (before you hand over)
-------------------------------------------------------
1. Verify `php artisan migrate --seed` completes on your machine using the same .env approach (SQLite recommended for delivery).
2. Verify the site works after running the setup script on a clean Windows VM or a fresh user account (or use a Docker container to simulate).
3. Provide a short 'How to run' text file that references this README and the `setup-windows.ps1`.

If you want, I can:
- Create a pre-built ZIP with assets and an example SQLite DB (`database/database.sqlite`) with demo data.
- Add a Docker Compose / Sail setup so the client can run with Docker.
- Prepare a short video or GIF showing the exact steps (useful for non-technical clients).

---
If you'd like me to produce the ZIP with prebuilt assets and an example SQLite DB (or produce a Sail docker-compose), say which option you prefer and I'll create those files and instructions.
