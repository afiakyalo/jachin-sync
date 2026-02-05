# Jachin Sync

**Secure Practice Management Platform for Accounting Firms**

Version: 1.0.0 MVP  
Built with: React + TypeScript + Rails + PostgreSQL

---

## What is Jachin Sync?

Jachin Sync is a lightweight coordination platform that syncs client data across QuickBooks Online, Business Central, and Karbon while tracking services, licenses, and automating billing — without storing sensitive documents or replacing your existing tools.

### Core Features (MVP)

✅ **Data Synchronization**
- Automatic sync between QBO, Business Central, and Karbon
- Real-time conflict detection and resolution
- Sync status dashboard with history

✅ **Client & Service Management**
- Unified client list from all systems
- Track which services each client receives
- Assign team members to services
- Monitor service status and due dates

✅ **License Renewal Tracking**
- Tobacco licenses, business licenses, etc.
- Automated expiration alerts (60/30/15 days)
- Mailing status tracking
- Communication logging

✅ **Billing Automation**
- Generate billing batches by preferences
- Pull open invoices from QuickBooks
- Filter by frequency, method, salesperson
- Track sent communications

✅ **Security & Compliance**
- Email/password + 2FA authentication
- Role-based access control (5 roles)
- Field-level encryption for sensitive data
- Complete audit trail
- SOC 2 compliance ready

---

## Quick Links

- **Setup Guide**: [SETUP_GUIDE.md](./SETUP_GUIDE.md) - Complete deployment instructions
- **Architecture**: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) - Technical deep dive
- **API Docs**: Available at `/api-docs` when running
- **GitHub**: https://github.com/afiakyalo/jachin-sync

---

## Technology Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for blazing fast builds
- **Tailwind CSS** for styling
- **TanStack Query** for server state
- **Zustand** for client state
- **Deployed on**: Vercel

### Backend
- **Rails 7** API-only mode
- **PostgreSQL 14+** with encryption
- **Redis** for caching and jobs
- **Sidekiq** for background processing
- **Deployed on**: Render

### Integrations
- QuickBooks Online (OAuth 2.0)
- Microsoft Business Central (OData API)
- Karbon (API Key)
- QuickBooks Desktop (CSV import for MVP)

---

## Project Structure

```
jachin-sync/
├── frontend/              # React + TypeScript application
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── pages/        # Page components
│   │   ├── layouts/      # Layout components
│   │   ├── stores/       # Zustand state stores
│   │   ├── lib/          # API client and utilities
│   │   ├── hooks/        # Custom React hooks
│   │   └── types/        # TypeScript type definitions
│   ├── public/           # Static assets
│   └── package.json
│
├── backend/              # Rails API
│   ├── app/
│   │   ├── controllers/  # API controllers
│   │   ├── models/       # ActiveRecord models
│   │   ├── services/     # Business logic services
│   │   ├── jobs/         # Background jobs
│   │   ├── policies/     # Authorization policies
│   │   └── serializers/  # JSON serializers
│   ├── config/           # Configuration
│   ├── db/               # Database migrations and seeds
│   └── Gemfile
│
├── docs/                 # Documentation
│   └── ARCHITECTURE.md   # Technical architecture
│
├── SETUP_GUIDE.md        # Deployment instructions
├── README.md             # This file
└── .github/              # GitHub Actions CI/CD
```

---

## Prerequisites

- Node.js 18+
- Ruby 3.2+
- PostgreSQL 14+
- Redis 7+
- Git
- GitHub account
- Vercel account (free)
- Render account (free trial, then ~$51/month)

---

## Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/afiakyalo/jachin-sync.git
cd jachin-sync
```

### 2. Local Development

**Frontend:**
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
# Runs on http://localhost:3000
```

**Backend:**
```bash
cd backend
bundle install
cp .env.example .env
rails db:create db:migrate db:seed
rails server -p 3001
# Runs on http://localhost:3001
```

**Background Jobs:**
```bash
redis-server  # In one terminal
bundle exec sidekiq  # In another terminal
```

### 3. Deployment

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for complete step-by-step deployment to Vercel and Render.

**Quick deploy:**
1. Push to GitHub
2. Connect to Vercel (frontend auto-deploys)
3. Connect to Render (backend auto-deploys)
4. Add environment variables
5. Done!

---

## Default Credentials (Development Only)

After running `rails db:seed`:

```
Email: admin@jachinsync.local
Password: password123
```

**⚠️ Change immediately in production!**

---

## Key Features Explained

### Data Synchronization

The sync engine runs every 15 minutes (configurable) and:
1. Fetches changes from QBO, Business Central, Karbon
2. Identifies new/updated/deleted records
3. Applies changes to Jachin Sync database
4. Detects conflicts and flags for review
5. Logs all sync activity

**Manual sync:** Click "Sync Now" in dashboard anytime.

### Service Tracking

For each client, you can:
- Assign services (tax return, sales tax, payroll, etc.)
- Set frequency (monthly, quarterly, annually, ad-hoc)
- Assign team members
- Track status (pending → in_progress → review → filed → completed)
- Link to Karbon work items (read-only)

### License Management

- Add licenses with expiration dates
- Get automated email alerts before expiration
- Track mailing status ("Did we mail it?")
- Log all communication
- Never miss a renewal deadline

### Billing Automation

Generate billing batches in 3 clicks:
1. Select criteria (salesperson, frequency, delivery method)
2. System pulls matching clients + open invoices from QBO
3. Generate PDFs or emails
4. Track sent communications

No more manual Excel lists!

---

## Security Features

### Authentication
- BCrypt password hashing (cost factor 12)
- JWT tokens (15-min expiry)
- Refresh tokens (7-day expiry)
- 2FA via TOTP (Google Authenticator/Authy)
- Rate limiting (5 failed attempts = 15-min lockout)

### Authorization
Role hierarchy: `admin > manager > reviewer > preparer > view_only`

Each role has specific permissions for viewing, editing, and deleting data.

### Data Protection
- TLS 1.3 for all connections
- Field-level encryption for sensitive data (contact info, etc.)
- PostgreSQL encryption at rest
- **No sensitive documents stored** (by design)
- Complete audit trail of all changes

---

## Integration Details

### QuickBooks Online
- **What syncs:** Customers, invoices, payments
- **Frequency:** Every 15 minutes + real-time webhooks
- **OAuth:** Secure, no passwords stored
- **Used for:** Client data, billing automation

### Business Central
- **What syncs:** Customers, custom fields, status
- **Frequency:** Every 30 minutes
- **Authentication:** OAuth 2.0 via Azure AD
- **Used for:** Client status, legacy data

### Karbon
- **What syncs:** Contacts, work items (read-only)
- **Frequency:** Every hour
- **Authentication:** API key
- **Used for:** Service tracking, workflow integration

### QuickBooks Desktop
- **Integration:** CSV import (MVP)
- **Future:** Web Connector or QODBC
- **Used for:** Payroll data (read-only)

---

## Development

### Running Tests

```bash
# Frontend
cd frontend
npm test

# Backend
cd backend
bundle exec rspec
```

### Code Quality

```bash
# Frontend linting
npm run lint

# Backend linting
bundle exec rubocop
```

### Database Migrations

```bash
# Create migration
rails generate migration AddFieldToTable field:type

# Run migrations
rails db:migrate

# Rollback
rails db:rollback
```

---

## Monitoring

### Logs

**Vercel (Frontend):**
- Dashboard → Deployments → Logs
- Real-time error tracking

**Render (Backend):**
- Dashboard → Logs tab
- Filter by severity, search

### Health Checks

- Frontend: `https://your-app.vercel.app/`
- Backend: `https://your-api.onrender.com/health`
- Sidekiq: `https://your-api.onrender.com/sidekiq` (admin only)

### Performance

Check Render Metrics tab for:
- Request rates
- Response times
- Memory usage
- CPU usage

---

## Troubleshooting

### Common Issues

**"Cannot connect to API"**
- Verify `VITE_API_URL` in Vercel environment
- Check backend is running
- Review CORS settings

**"Sync failing"**
- Check integration credentials in Settings
- Verify OAuth tokens haven't expired
- Check background worker is running

**"2FA not working"**
- Ensure device time is synced
- Try backup codes
- Contact admin to disable 2FA if needed

See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for complete troubleshooting guide.

---

## Roadmap

### Phase 1: MVP (Current)
- [x] Data sync across QBO, BC, Karbon
- [x] Client and service management
- [x] License tracking with alerts
- [x] Billing automation
- [x] Security (2FA, encryption, audit logs)

### Phase 2: Enhancement (Q2 2026)
- [ ] Advanced reporting and analytics
- [ ] Document scanning/OCR
- [ ] Client portal (view-only)
- [ ] Mobile app (React Native)
- [ ] Email template customization

### Phase 3: Enterprise (Q3 2026)
- [ ] White-label capabilities
- [ ] Multi-firm support
- [ ] Advanced permissions
- [ ] Custom workflow builder
- [ ] SOC 2 Type II certification

---

## Contributing

This is a private project for Jachin Solutions. For bugs or feature requests:

1. Open an issue on GitHub
2. Describe the problem or feature
3. Include screenshots if applicable
4. Development team will review and prioritize

---

## Support

### Documentation
- Setup Guide: [SETUP_GUIDE.md](./SETUP_GUIDE.md)
- Architecture: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md)
- Inline code comments

### Contact
- Development Lead: [your-email@example.com]
- GitHub Issues: https://github.com/afiakyalo/jachin-sync/issues

---

## License

Private - All Rights Reserved  
© 2026 Jachin Solutions

---

## Acknowledgments

Built with:
- [React](https://react.dev/)
- [Ruby on Rails](https://rubyonrails.org/)
- [PostgreSQL](https://www.postgresql.org/)
- [Redis](https://redis.io/)
- [Vercel](https://vercel.com/)
- [Render](https://render.com/)

And many other amazing open-source projects.

---

**Ready to get started?** See [SETUP_GUIDE.md](./SETUP_GUIDE.md) for deployment instructions!

**Questions?** Open an issue or contact the development team.

**Made with ❤️ for accounting professionals who deserve better tools.**
