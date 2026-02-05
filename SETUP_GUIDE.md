# Jachin Sync - Setup & Deployment Guide

## Prerequisites

Before you begin, ensure you have:
- [x] Node.js 18+ installed
- [x] Ruby 3.2+ installed
- [x] PostgreSQL 14+ installed (for local development)
- [x] Redis installed (for local development)
- [x] Git installed
- [x] GitHub account (username: afiakyalo)
- [ ] Vercel account (we'll create this)
- [ ] Render account (we'll create this)

---

## Part 1: Initial Setup

### Step 1: GitHub Repository Setup

```bash
# Clone or initialize repository
git clone https://github.com/afiakyalo/jachin-sync.git
cd jachin-sync

# Or if starting fresh:
cd jachin-sync-mvp
git init
git add .
git commit -m "Initial commit: Jachin Sync MVP"
git branch -M main
git remote add origin https://github.com/afiakyalo/jachin-sync.git
git push -u origin main
```

### Step 2: Local Development Environment

#### Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create .env.local file
cat > .env.local << 'EOF'
VITE_API_URL=http://localhost:3001
VITE_APP_NAME=Jachin Sync
EOF

# Run development server
npm run dev
# Frontend will be available at http://localhost:3000
```

#### Backend Setup

```bash
cd backend

# Install dependencies
bundle install

# Setup database
createdb jachin_sync_development
createdb jachin_sync_test

# Create .env file
cat > .env << 'EOF'
DATABASE_URL=postgresql://localhost/jachin_sync_development
REDIS_URL=redis://localhost:6379/0
SECRET_KEY_BASE=your_secret_key_here_run_rails_secret
ENCRYPTION_KEY=your_encryption_key_here_32_chars

# OAuth/API Keys (leave empty for now, fill in later)
QBO_CLIENT_ID=
QBO_CLIENT_SECRET=
QBO_REDIRECT_URI=http://localhost:3000/oauth/qbo/callback

BC_CLIENT_ID=
BC_CLIENT_SECRET=
BC_TENANT_ID=

KARBON_API_KEY=

# Email (for development, use mailtrap.io or similar)
SENDGRID_API_KEY=
FROM_EMAIL=noreply@localhost
EOF

# Generate secure keys
rails secret  # Copy output to SECRET_KEY_BASE
openssl rand -hex 32  # Copy output to ENCRYPTION_KEY

# Run migrations
rails db:migrate

# Seed initial data
rails db:seed

# Start Rails server
rails server -p 3001
# API will be available at http://localhost:3001
```

#### Start Redis (required for background jobs)

```bash
# macOS
brew services start redis

# Linux
sudo systemctl start redis

# Or run in foreground
redis-server
```

#### Start Sidekiq (background jobs)

```bash
cd backend
bundle exec sidekiq
```

---

## Part 2: Vercel Deployment (Frontend)

### Step 1: Create Vercel Account

1. Go to https://vercel.com/signup
2. Sign up with GitHub account
3. Authorize Vercel to access your GitHub repositories

### Step 2: Import Project

1. Click "Add New Project"
2. Select your `jachin-sync` repository
3. Configure project:
   - **Framework Preset:** Vite
   - **Root Directory:** `frontend`
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
   - **Install Command:** `npm install`

### Step 3: Environment Variables

Add these in Vercel dashboard (Settings → Environment Variables):

```
VITE_API_URL=https://jachin-sync-api.onrender.com
VITE_APP_NAME=Jachin Sync
```

**Note:** We'll get the actual API URL after deploying the backend.

### Step 4: Deploy

1. Click "Deploy"
2. Wait for deployment to complete
3. Note your deployment URL (e.g., `jachin-sync.vercel.app`)

### Step 5: Custom Domain (Optional)

1. In Vercel dashboard, go to Settings → Domains
2. Add your custom domain (e.g., `app.jachinsync.com`)
3. Follow DNS configuration instructions
4. Wait for SSL certificate provisioning

**Yes, you can change the domain later!** Just:
- Add new domain in Vercel settings
- Update DNS records
- Remove old domain

---

## Part 3: Render Deployment (Backend)

### Step 1: Create Render Account

1. Go to https://render.com/signup
2. Sign up with GitHub account
3. Authorize Render to access your repositories

### Step 2: Create PostgreSQL Database

1. Dashboard → New → PostgreSQL
2. Name: `jachin-sync-db`
3. Database: `jachin_sync_production`
4. User: `jachin_sync`
5. Region: Choose closest to your users
6. Plan: Starter ($7/month) - Free tier available for testing
7. Click "Create Database"
8. Note the **Internal Database URL** (starts with `postgresql://`)

### Step 3: Create Redis Instance

1. Dashboard → New → Redis
2. Name: `jachin-sync-redis`
3. Plan: Starter ($10/month) - Free tier for testing
4. Click "Create Redis"
5. Note the **Internal Redis URL**

### Step 4: Create Web Service

1. Dashboard → New → Web Service
2. Connect your `jachin-sync` repository
3. Configure:
   - **Name:** `jachin-sync-api`
   - **Region:** Same as database
   - **Branch:** `main`
   - **Root Directory:** `backend`
   - **Runtime:** Ruby
   - **Build Command:** `bundle install; bundle exec rails db:migrate`
   - **Start Command:** `bundle exec puma -C config/puma.rb`
   - **Plan:** Starter ($7/month)

### Step 5: Environment Variables

Add these in Render dashboard (Environment tab):

```bash
# Rails
RAILS_ENV=production
RAILS_LOG_TO_STDOUT=true
RAILS_SERVE_STATIC_FILES=true

# Database (from Step 2)
DATABASE_URL=<your_postgres_internal_url>

# Redis (from Step 3)
REDIS_URL=<your_redis_internal_url>

# Security (generate new values)
SECRET_KEY_BASE=<run: rails secret>
ENCRYPTION_KEY=<run: openssl rand -hex 32>

# CORS (update after Vercel deployment)
CORS_ORIGINS=https://jachin-sync.vercel.app,http://localhost:3000

# OAuth/API Keys (fill in when ready)
QBO_CLIENT_ID=<from_quickbooks>
QBO_CLIENT_SECRET=<from_quickbooks>
QBO_REDIRECT_URI=https://jachin-sync.vercel.app/oauth/qbo/callback

BC_CLIENT_ID=<from_azure>
BC_CLIENT_SECRET=<from_azure>
BC_TENANT_ID=<your_azure_tenant>

KARBON_API_KEY=<from_karbon>

# Email
SENDGRID_API_KEY=<from_sendgrid>
FROM_EMAIL=noreply@jachinsync.com

# Monitoring (optional)
SENTRY_DSN=<sentry_dsn>
```

### Step 6: Deploy

1. Click "Create Web Service"
2. Wait for build and deployment (5-10 minutes)
3. Note your API URL (e.g., `https://jachin-sync-api.onrender.com`)

### Step 7: Update Vercel Environment

Go back to Vercel and update `VITE_API_URL`:
```
VITE_API_URL=https://jachin-sync-api.onrender.com
```

Then redeploy frontend in Vercel dashboard.

### Step 8: Create Background Worker (Sidekiq)

1. Render Dashboard → New → Background Worker
2. Connect same repository
3. Configure:
   - **Name:** `jachin-sync-worker`
   - **Runtime:** Ruby
   - **Build Command:** `bundle install`
   - **Start Command:** `bundle exec sidekiq`
   - **Environment Variables:** Same as Web Service

---

## Part 4: Initial Configuration

### Step 1: Create Admin User

SSH into your Render service or use Rails console:

```bash
# In Render dashboard, go to Shell tab
rails console

# Create admin user
User.create!(
  email: 'your-email@example.com',
  password: 'temporary_password',
  password_confirmation: 'temporary_password',
  first_name: 'Your',
  last_name: 'Name',
  role: 'admin'
)

exit
```

### Step 2: Log In and Set Up 2FA

1. Visit your Vercel URL
2. Log in with credentials created above
3. Go to Settings
4. Enable 2FA
5. Scan QR code with Google Authenticator or Authy
6. Change your password to a strong one

### Step 3: Add Team Members

1. Settings → Users
2. Click "Add User"
3. Fil in details and select role:
   - **Admin**: Full access
   - **Manager**: Can't change settings
   - **Reviewer**: Can review work
   - **Preparer**: Can prepare work
   - **View Only**: Read-only access
4. User receives email with invitation

---

## Part 5: Integration Setup

### QuickBooks Online Integration

1. **Create QuickBooks Developer Account**
   - Go to https://developer.intuit.com/
   - Sign up or log in
   - Create new app

2. **Configure OAuth**
   - App Dashboard → Keys & OAuth
   - Production Keys:
     ```
     Client ID: <copy this>
     Client Secret: <copy this>
     Redirect URI: https://jachin-sync.vercel.app/oauth/qbo/callback
     ```
   - Add to Render environment variables

3. **Connect QuickBooks**
   - In Jachin Sync, go to Settings → Integrations
   - Click "Connect QuickBooks Online"
   - Authorize access
   - Select company

### Business Central Integration

1. **Azure AD App Registration**
   - Azure Portal → App Registrations → New
   - Name: "Jachin Sync"
   - Redirect URI: `https://jachin-sync-api.onrender.com/oauth/bc/callback`
   - Copy Client ID and Tenant ID

2. **Create Client Secret**
   - Certificates & secrets → New client secret
   - Copy value immediately (won't show again)

3. **API Permissions**
   - API permissions → Add permission
   - Microsoft APIs → Dynamics 365 Business Central
   - Delegated: Financials.ReadWrite.All
   - Grant admin consent

4. **Add to Environment Variables**
   ```
   BC_CLIENT_ID=<client_id>
   BC_CLIENT_SECRET=<client_secret>
   BC_TENANT_ID=<tenant_id>
   ```

5. **Connect in App**
   - Settings → Integrations → Business Central
   - Click Connect
   - Authorize access

### Karbon Integration

1. **Get API Key**
   - Log in to Karbon
   - Settings → Integrations → API
   - Generate new API key

2. **Add to Environment Variables**
   ```
   KARBON_API_KEY=<your_api_key>
   ```

3. **Test Connection**
   - Settings → Integrations → Karbon
   - Click "Test Connection"
   - Should show "Connected"

### Email (SendGrid)

1. **Create SendGrid Account**
   - https://signup.sendgrid.com/
   - Free tier: 100 emails/day

2. **Create API Key**
   - Settings → API Keys → Create API Key
   - Full Access
   - Copy key

3. **Verify Sender Email**
   - Settings → Sender Authentication
   - Verify single sender: noreply@yourdomain.com

4. **Add to Environment Variables**
   ```
   SENDGRID_API_KEY=<your_api_key>
   FROM_EMAIL=noreply@yourdomain.com
   ```

---

## Part 6: Data Import

### Import Clients from Business Central

1. Export clients from Business Central as CSV
2. In Jachin Sync: Settings → Data Import
3. Upload CSV file
4. Map columns:
   - Business Central ID → Business Central ID
   - Name → Client Name
   - Email → Email
   - Phone → Phone
   - Status → Status
5. Click "Import"
6. Review and confirm

### Initial Sync

1. Go to Sync → Data Sync
2. Click "Sync All Systems"
3. Wait for completion (may take several minutes)
4. Review any errors
5. Fix conflicts if needed

---

## Part 7: Ongoing Maintenance

### Daily Tasks

- Monitor sync status dashboard
- Check for failed background jobs
- Review error logs in Sentry

### Weekly Tasks

- Review new clients/services
- Check license expiration alerts
- Update billing batches

### Monthly Tasks

- Review audit logs
- Check system performance
- Update dependencies (Dependabot PRs)
- Backup verification

### Monitoring

**Render Dashboard:**
- Metrics tab shows CPU, memory, request rates
- Logs tab shows all application logs
- Health checks: `/health` endpoint

**Vercel Dashboard:**
- Analytics shows page views, performance
- Deployment logs
- Error tracking

**Setup Sentry (Recommended):**
1. Create account at sentry.io
2. Create new project (React + Rails)
3. Copy DSN to environment variables
4. Errors automatically tracked

---

## Part 8: Security Checklist

Before going live with real client data:

- [ ] Strong admin password set
- [ ] 2FA enabled for all users
- [ ] SSL certificates active (should be automatic)
- [ ] Environment variables secured (not in code)
- [ ] Database backups configured (automatic in Render)
- [ ] All team members trained on security
- [ ] Privacy policy created
- [ ] Terms of service created
- [ ] Client data handling procedures documented

---

## Part 9: Troubleshooting

### Frontend won't connect to API

1. Check VITE_API_URL in Vercel environment
2. Verify API is running: visit `https://jachin-sync-api.onrender.com/health`
3. Check CORS settings in Rails (config/initializers/cors.rb)
4. Look at browser console for specific errors

### Sync failing

1. Check integration credentials in Settings
2. Verify OAuth tokens haven't expired
3. Check background worker is running (Render dashboard)
4. Review error logs: Settings → Logs

### 2FA not working

1. Ensure time is synced on authenticator device
2. Try backup codes
3. Admin can disable 2FA for user if needed:
   ```ruby
   rails console
   user = User.find_by(email: 'user@example.com')
   user.update(two_factor_enabled: false)
   ```

### Database issues

1. Check DATABASE_URL is correct
2. Verify database is running (Render dashboard)
3. Try restarting web service
4. Check migration status: `rails db:migrate:status`

---

## Part 10: Getting Help

### Documentation
- Architecture docs: `/docs/ARCHITECTURE.md`
- API docs: `https://jachin-sync-api.onrender.com/api-docs`
- Inline code comments

### Support Channels
- GitHub Issues: Report bugs or feature requests
- Development team: Contact lead developer

### Useful Commands

```bash
# Check Rails logs
heroku logs --tail -a jachin-sync-api

# Run migrations
heroku run rails db:migrate -a jachin-sync-api

# Rails console
heroku run rails console -a jachin-sync-api

# Restart services
# In Render dashboard: Manual Deploy → Clear build cache & deploy
```

---

## Part 11: Next Steps

After successful MVP deployment:

1. **Train team members** (2-3 hours)
   - System overview
   - Daily workflows
   - Common tasks

2. **Import remaining data**
   - All clients
   - Historical licenses
   - Service assignments

3. **Set up recurring jobs**
   - Daily license checks
   - Weekly sync reports
   - Monthly backups

4. **Monitor for 2 weeks**
   - Daily check-ins
   - Fix any issues
   - Gather feedback

5. **Phase 2 features** (post-MVP)
   - Advanced reporting
   - Client portal
   - Mobile app
   - Additional integrations

---

## Estimated Costs

### Development/Testing
- Vercel: Free
- Render Database: Free tier
- Render Redis: Free tier
- Render Web Service: Free trial
- Total: $0/month

### Production (6 users)
- Vercel Pro: $20/month (custom domain, better performance)
- Render Database (Starter): $7/month
- Render Redis (Starter): $10/month
- Render Web Service (Starter): $7/month
- Render Worker (Starter): $7/month
- SendGrid (Free): $0/month (100 emails/day)
- **Total: ~$51/month**

### As you scale
- More users = same price (included)
- More clients = same price (database can handle 10K+ easily)
- More API calls = may need to upgrade Render plan
- Consider upgrading to Professional plan (~$85/month) when you have 25+ users or 1000+ clients

---

## Success Criteria

Your deployment is successful when:
- [x] You can log in at your Vercel URL
- [x] Dashboard loads with stats
- [x] At least one integration (QBO, BC, or Karbon) is connected and syncing
- [x] You can add a client manually
- [x] You can add a service to that client
- [x] You can track a license
- [x] Background jobs are running (check Sidekiq dashboard at `/sidekiq`)
- [x] Team members can log in with their accounts
- [x] 2FA is working

---

## Quick Start Checklist

For fastest deployment (bare minimum):

**Day 1: Infrastructure**
- [ ] Create GitHub repo
- [ ] Push code
- [ ] Set up Vercel account
- [ ] Deploy frontend to Vercel
- [ ] Set up Render account
- [ ] Create database
- [ ] Create Redis
- [ ] Deploy backend to Render
- [ ] Deploy Sidekiq worker

**Day 2: Configuration**
- [ ] Create admin user
- [ ] Set up 2FA
- [ ] Connect at least one integration (start with QBO)
- [ ] Import 5-10 test clients
- [ ] Add team members
- [ ] Test basic workflows

**Day 3: Training & Launch**
- [ ] Train team on system
- [ ] Import all clients
- [ ] Set up all integrations
- [ ] Configure billing automation
- [ ] Go live!

---

**Questions during setup?**
- Review Architecture docs first
- Check this guide's troubleshooting section
- Review error logs in Render/Vercel
- Contact development team

**Ready to deploy? Let's go! 🚀**
