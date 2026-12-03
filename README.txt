GERALDO TECHNOLOGY SOLUTIONS — DEPLOYABLE WEBSITE + OPERATIONS PORTAL
Version: Release Candidate 1

WHAT THIS PACKAGE CONTAINS
- Responsive public website (services, company overview, work process, contact and enquiry form)
- WhatsApp and call links for 0705 546 402 and 0103 546 402
- Location: Pioneer, Eldoret
- Staff portal at /portal
- Admin, technician and customer roles
- Service requests, projects, quotations, inventory and user administration
- Express API + SQLite persistence
- Render deployment blueprint (render.yaml) with persistent disk configuration

LOCAL SETUP
1. Install Node.js 18+.
2. Extract the package and open a terminal in this folder.
3. Run: npm install
4. Copy .env.example to .env
5. Set a unique JWT_SECRET (at least 32 characters) and change ADMIN_PASSWORD.
6. Run: npm start
7. Public website: http://localhost:3000
8. Staff portal: http://localhost:3000/portal

FIRST ADMIN (LOCAL DEVELOPMENT ONLY)
Email: admin@geraldo.co.ke
Password: @Admin93
Change this password immediately. Do not publish default credentials.

DEPLOY ON RENDER
1. Create a GitHub repository and upload the contents of this folder (not the parent folder).
2. Sign into Render and choose New > Blueprint.
3. Connect the repository; Render detects render.yaml.
4. Set ADMIN_PASSWORD to a strong unique password when prompted.
5. Deploy. Render will generate JWT_SECRET and mount persistent storage at /var/data.
6. After deploy, test /api/health, the homepage and /portal.
7. Change the admin password as soon as possible. Consider setting a custom domain and enabling DNS/HTTPS through Render.

BEFORE LAUNCH CHECKLIST
- Verify that info@geraldo.co.ke is a valid, monitored business email or replace it.
- Confirm logo, services, contact details, location, service coverage and business registration details.
- Change admin password and never reuse it.
- Confirm persistent disk is attached; SQLite file must remain on persistent storage in hosted environment.
- Set/confirm JWT secret in production (minimum 32 characters).
- Test website enquiry submission, portal login, user roles and database persistence after redeploy.
- Back up the SQLite database regularly.
- Add production-grade rate limiting, password reset, email delivery, audit logging, monitoring and security review before handling sensitive customer data at scale.

NOT YET INTEGRATED
- Real M-Pesa payment transactions
- Automated email/SMS/WhatsApp notifications
- PDF quotation/invoice generation
- Cloud file upload or photo storage
- Custom domain/DNS (you must own and configure your domain)
- Hosting account or actual deployment (this source package is ready for your hosting account, but not yet live)

The system is a deployable starter, not a security-audited production application. Test and secure it before public launch.
