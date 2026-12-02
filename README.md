# Wazir Glass & Aluminium Centre

<div align="center">
  <img src="WW/public/wazir-logo-mark.svg" alt="Wazir Glass logo" width="110" />
  <h3>Architectural Glass, Aluminium & Custom Fabrication</h3>
  <p>Premium doors, windows, glass partitions, shop fronts, mirrors and tailored glazing solutions for residential and commercial spaces.</p>
  <p>
    <a href="https://wazirglass.tech/">Visit Website</a>
  </p>
</div>

---

## Project Overview

**Wazir Glass & Aluminium Centre** is a business website and project-management platform for architectural glazing and aluminium fabrication. It presents the company's products, services, completed work and contact options through a responsive customer-facing website, with a separate admin workspace for managing website content and business documents.

The repository contains two main application directories:

- **`WW/`** — React and Vite frontend, including the public website, admin interface, static fallback content and Progressive Web App assets.
- **`backend_Wazir/`** — PHP API, MySQL configuration and schema files, authentication, content management, quotation and billing controllers, inquiry handling, tracking and media upload support.

## Website Features

### Customer-facing website

- Responsive landing page with company introduction and calls to action.
- Product categories and featured architectural products.
- Service information for glass installation, aluminium fabrication, door and window fitting, repair and maintenance, custom design work, and commercial projects.
- Project gallery and before/after showcase.
- Company strengths, process timeline and customer testimonials.
- Contact and quotation-request forms.
- WhatsApp contact shortcut.
- Project and order tracking lookup.
- Privacy policy and terms-and-conditions pages.
- English and Urdu typography/layout support.
- SEO metadata, sitemap, Open Graph preview tags and PWA installation support.

### Product categories

The frontend's catalogue includes examples such as:

- Aluminium sliding and casement windows.
- Aluminium and glass doors.
- Glass office partitions and cabins.
- Commercial shop-front glazing.
- Frameless shower enclosures.
- Decorative and LED-backlit mirrors.
- Glass railings and other architectural glazing solutions.

Product and service content can be loaded from the API, with `WW/public/data.json` available as a static fallback.

### Admin and business workflows

- Admin authentication and protected admin workspace.
- Website content management for homepage sections and site information.
- Product, category, service, gallery and testimonial content editing.
- Inquiry and quotation-request management.
- Quotation creation, preview, listing and management.
- Bill and invoice creation, preview and management.
- Customer/project tracking lookup.
- Media uploads with Cloudinary configuration.
- Admin account management and credential updates.
- PDF export tools for quotations, bills and project portfolios.
- Analytics and operational overview components.

> Some functions require a configured PHP API, database, valid administrator account and external-service credentials. The exact features available in a deployment depend on its configuration and stored content.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, JavaScript (ES modules) |
| Development/build | Vite 8 |
| Styling | Tailwind CSS 3, PostCSS |
| Routing / navigation | React Router DOM 7 and hash-based section navigation |
| Animation | Framer Motion |
| 3D visuals | Three.js, React Three Fiber, Drei |
| Icons | Lucide React |
| PDF and image export | jsPDF, html2canvas |
| PWA | vite-plugin-pwa, Workbox |
| Backend API | PHP |
| Database | MySQL / MariaDB via PDO |
| Media storage | Cloudinary |

## Repository Structure

```text
wazir-glass-new-/
├── WW/
│   ├── public/
│   │   ├── data.json             # Static website content fallback
│   │   ├── uploads/              # Public upload directory placeholder
│   │   ├── manifest.webmanifest  # PWA manifest
│   │   └── ...                   # Icons, images and static assets
│   ├── src/
│   │   ├── components/           # Website, admin, billing and UI components
│   │   ├── hooks/                # Reusable React hooks
│   │   ├── utils/                # API configuration and helpers
│   │   ├── App.jsx               # Main application shell
│   │   └── ...
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── backend_Wazir/
│   ├── config/                   # Database, environment, auth and schema setup
│   ├── controllers/              # API request handlers
│   ├── services/                 # Shared backend services
│   ├── plugins/                  # Backend plugins
│   ├── uploads/                  # Uploaded media storage
│   ├── api.php                   # API router and action dispatcher
│   ├── .env.example              # Backend environment template
│   ├── database_production.sql
│   ├── database_production_ww.sql
│   └── wazir_db.sql
│
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm.
- PHP with PDO and the PDO MySQL driver enabled.
- MySQL or MariaDB.
- A web server configured to execute the PHP API.
- Cloudinary credentials if remote media upload/delivery is enabled.

### 1. Clone the repository

```bash
git clone https://github.com/AbdulSamiwork/wazir-glass-new-.git
cd wazir-glass-new-
```

### 2. Configure the database and backend

1. Create a MySQL database for the application.
2. Review the SQL files in `backend_Wazir/` and select the schema/dump appropriate for your environment and project version.
3. Import the selected SQL file into your database using your preferred MySQL tool.
4. Copy `backend_Wazir/.env.example` to `backend_Wazir/.env`.
5. Set the database host, port, database name, username and password.
6. Add Cloudinary credentials if you intend to use Cloudinary uploads.
7. Configure the web server to execute `backend_Wazir/api.php`.

Example environment setup:

```bash
cd backend_Wazir
cp .env.example .env
```

Then edit `.env` with your local values. Never commit the real environment file or production secrets.

### 3. Configure and run the frontend

```bash
cd WW
npm install
npm run dev
```

The Vite development server is configured for port `5173`.

Available scripts:

```bash
npm run dev      # Start the development server
npm run build    # Build the production frontend
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

### 4. Configure the frontend API URL

The API URL is resolved in `WW/src/utils/apiConfig.js`. You can override it with the Vite environment variable `VITE_API_URL`.

For local development, set the URL to the PHP API endpoint, for example:

```env
VITE_API_URL=http://localhost/backend_Wazir/api.php
```

The example above assumes your local web server exposes the repository's `backend_Wazir` directory at that address. Adjust it to match your local Apache/Nginx/PHP setup.

For production, configure the API URL to the deployed `backend_Wazir/api.php` endpoint and ensure the allowed origin, HTTPS and server routing are configured correctly.

## Environment Variables

The backend template `backend_Wazir/.env.example` documents these settings:

| Variable | Purpose |
|---|---|
| `DB_HOST` | MySQL server host |
| `DB_PORT` | MySQL server port |
| `DB_NAME` | Application database name |
| `DB_USER` | Database username |
| `DB_PASS` | Database password |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `CLOUDINARY_FOLDER` | Cloudinary upload folder |
| `APP_ENV` | Application environment |
| `APP_DEBUG` | Debug mode setting |
| `SESSION_LIFETIME_HOURS` | Admin session lifetime |

The frontend also supports `VITE_API_URL` to override the API endpoint.

## Deployment Notes

- Build the frontend from `WW/` using `npm run build`.
- Deploy the generated frontend build to your web host.
- Deploy `backend_Wazir/` to a PHP-enabled host and configure the API URL accordingly.
- Ensure the database is initialized from the correct SQL schema for the deployment.
- Configure production environment variables outside version control.
- Enable HTTPS and review API origin/CORS settings before going live.
- Ensure the uploads directory has only the permissions required by the application.
- Test login, content loading, quotation requests, tracking, quotation/bill workflows and media uploads after deployment.

## Security

- Do not commit `backend_Wazir/.env` or any real credentials.
- Keep database passwords and Cloudinary API secrets private.
- Use HTTPS for the website and API in production.
- Restrict database access to trusted hosts and users.
- Protect admin credentials and review access controls before deployment.
- Avoid committing private customer information, production database exports, logs or uploaded confidential documents.

## Development Guidelines

- Frontend source code belongs in `WW/src/`.
- Shared API URL configuration is maintained in `WW/src/utils/apiConfig.js`.
- Static fallback website content is stored in `WW/public/data.json`.
- Backend API routing starts at `backend_Wazir/api.php`.
- Backend request handlers are organized under `backend_Wazir/controllers/`.
- Keep database and schema changes consistent with the SQL files and backend configuration.
- Run `npm run lint` and `npm run build` from `WW/` before submitting frontend changes.

## License

No license file was identified at the repository root when this README was prepared. Unless a license is added, the project remains subject to its copyright holder's rights.

---

<div align="center">
  <strong>Wazir Glass & Aluminium Centre</strong><br />
  Precision. Quality. Architectural Excellence.
</div>
