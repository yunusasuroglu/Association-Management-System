# Association Management & Member Platform

> A web application that brings an association’s public presence, member services, and day-to-day operations together in one platform.

<p align="center">
  <img src="readme-image/web-homepage.png" alt="Association website homepage" width="100%">
</p>

## About the project

The platform consists of a public-facing website, a member portal where users can manage their own activities, and an administration panel for association staff. It brings together content management, dues and donation collection, accounting records, and member communications.

## Key features

| Area | Scope |
| --- | --- |
| **Member management** | Member records and profiles, status tracking, approval workflows, member portal, and activity history |
| **Dues and donations** | Dues tracking, online collection, donation processing, and member payment history |
| **Payment integration** | Card payment flow using the iyzico PHP SDK; successful payments are recorded in the relevant activity and accounting records |
| **Accounting** | Income and expense records, transaction descriptions, and financial charts in the admin panel |
| **Bulk communications** | Bulk email and SMS to member lists, SMS with individual message content, and communication list management |
| **Roles and permissions** | Admin accounts, roles, and module-level permissions enforced on administration routes |
| **Inventory** | Creation and management of association inventory records |
| **Content management** | News, categories, static pages, photo and video galleries, media coverage, and site settings |
| **Activity records** | Dues, donations, and other activities tracked in member and admin panels |

## Screenshots

### Administration panel

<p align="center">
  <img src="readme-image/admin-dashboard.png" alt="Admin dashboard overview" width="100%">
</p>

### Member portal

<p align="center">
  <img src="readme-image/user-dashboard.png" alt="Member dashboard" width="100%">
</p>

### Dues and donation payments

<p align="center">
  <img src="readme-image/user-donation-and-dues-checkout.png" alt="Member dues and donation payment flow" width="100%">
</p>

### Bulk SMS management

<p align="center">
  <img src="readme-image/bulk-sms-send-page-admin.png" alt="Bulk SMS page in the administration panel" width="100%">
</p>

## Technology

- **Backend:** PHP 8.1+, Laravel 10
- **Frontend:** Blade, Bootstrap 5, Sass, JavaScript, Vite
- **Data access:** Laravel Eloquent and database migrations
- **Authentication and authorization:** Laravel Auth, Sanctum, and Spatie Laravel Permission
- **Payments:** iyzico PHP SDK
- **Other integrations:** Email delivery and a configurable SMS service API
- **Additional tools:** Laravel Queue, DomPDF, and sitemap generation

Application workflows use Laravel web routes and JSON responses. `routes/api.php` includes a Sanctum-protected user endpoint; the main payment, member, and administration workflows are served through web routes.

## Project highlights

- Separate member and administrator experiences for distinct user types
- Role and permission controls organized around application modules
- Payment results connected to dues or donations, activity history, and accounting records
- Member email and SMS workflows managed through the administration panel
- Content, finance, and operational tools brought together in one admin interface

## Local setup

```bash
composer install
npm install
copy .env.example .env
php artisan key:generate
php artisan migrate --seed
npm run build
php artisan serve
```

Configure the database, email, iyzico, and SMS services through `.env`. Live payments and message delivery require valid credentials from the respective providers.

## Security note

This repository is intended for portfolio presentation. Do not publish `.env` files, real API keys, database dumps, or personal data. Review screenshots for personal or organization-specific information before sharing them publicly.

---

**Portfolio project** · Laravel-based association management, member services, and digital operations platform
