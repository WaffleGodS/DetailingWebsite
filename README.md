Cody's Quality Detailing WebsiteThis is the complete codebase for the Cody's Quality Detailing website. It is a modern, static frontend built with HTML and Tailwind CSS, powered by a dynamic Cloudflare Worker backend.The site is designed to be fast for users by using a smart-caching system (data-loader.js) and fully manageable through a private admin panel.FeaturesPublic-Facing Site: A clean, responsive website (index.html, services.html, gallery.html, etc.).Dynamic Admin Panel: A secure admin page (admin.html) to manage all site content, including:Viewing and managing quote requests from the D1 database.Creating, editing, and deleting service packages.Creating, reordering, and deleting gallery albums.Uploading multiple images at once directly to Cloudflare Images.Updating the "About Us" page content.Updating business information (phone, email, etc.).Smart Data Caching: The data-loader.js script fetches all site content from the server and caches it in the visitor's browser for 60 minutes, ensuring near-instant page loads. The cache is automatically updated when any changes are saved in the admin panel.Cloudflare Backend: The entire backend is powered by a single Cloudflare Worker that handles:Quote submissions (saving to D1).Content storage (saving to KV).Secure Cloudflare Images upload URLs.Tech StackFrontend: HTML5, Tailwind CSS, Vanilla JavaScriptBackend: Cloudflare WorkersDatabase: Cloudflare D1 (for Quotes)Storage: Cloudflare KV (for Site Content)Image Hosting: Cloudflare ImagesDeployment: Cloudflare PagesProject File Structure.
├── index.html         # Homepage
├── services.html      # Services page
├── gallery.html       # Public photo gallery
├── quote.html         # Quote request form
├── contact.html       # Contact page
├── about.html         # About Us page
├── admin.html         # Admin login and dashboard
│
├── admin.js           # Powers the admin dashboard (fetches, saves, uploads)
├── data-loader.js     # Smart-caching script for all public pages
├── quote.js           # Handles public quote form submission
├── main.js            # General site scripts (mobile menu, animations)
│
├── worker.js          # (Your Cloudflare Worker script)
└── /resources/        # (Folder for logos, hero images, etc.)
Backend Worker Setup (Critical)For the website to function, the Cloudflare Worker must be deployed and correctly configured with its Bindings.1. Create D1 Database (for Quotes)In the Cloudflare dashboard, go to Workers & Pages > D1.Create a new database. You can name it detailing-db.After creation, run the following SQL command in the console to create the necessary quotes table:CREATE TABLE quotes (
  id TEXT PRIMARY KEY,
  timestamp TEXT,
  status TEXT,
  customer_name TEXT,
  customer_phone TEXT,
  customer_car TEXT,
  service_id TEXT,
  message TEXT
);
Bind this database to your Worker. In your wrangler.toml file or in the worker's settings dashboard, add a D1 Database Binding:Binding Name: DBDatabase: detailing-db (or whatever you named it)2. Create KV Namespace (for Site Content)In the Cloudflare dashboard, go to Workers & Pages > KV.Create a new namespace. You can name it SITE_CONTENT.Bind this namespace to your Worker. In your wrangler.toml or dashboard settings, add a KV Namespace Binding:Binding Name: SITE_CONTENTNamespace: SITE_CONTENTNote: You do not need to add any data to this KV. The worker's default content will be loaded the first time data-loader.js runs, and the admin panel will manage it from then on.3. Configure Cloudflare ImagesIn the Cloudflare dashboard, go to Images and enable it.You will need your Account ID and an API Token.Create an API Token with Images Edit permissions.Go to your Worker's settings and add two Secret Variables:CF_ACCOUNT_ID: Your Cloudflare Account ID (found on the main overview page).CF_API_TOKEN: The API token you just created.4. Update Allowed OriginsIn your Cloudflare Worker script, you must update the allowedOrigins array to include your live website domain.// Inside your worker.js file
const allowedOrigins = [
  '[https://codysdetailing.com](https://codysdetailing.com)', // <-- Add your production domain
  '[https://detailingwebsite.pages.dev](https://detailingwebsite.pages.dev)',
  'http://localhost:8000' // For local testing
];
Admin Panel LoginThe admin panel is located at /admin.html. The credentials are hard-coded in the admin.js file.Username: csillavanPassword: Sillavan2@@6Security Warning: It is highly recommended to change these credentials in admin.js before deploying your website to production.
