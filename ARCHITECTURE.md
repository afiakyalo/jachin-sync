# Jachin Sync MVP - Technical Architecture

**Version:** 1.0.0  
**Last Updated:** January 21, 2026  
**Status:** MVP Development

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Technology Stack](#technology-stack)
4. [Database Schema](#database-schema)
5. [Security Architecture](#security-architecture)
6. [Integration Strategy](#integration-strategy)
7. [MVP Feature Set](#mvp-feature-set)
8. [Deployment Architecture](#deployment-architecture)
9. [Development Roadmap](#development-roadmap)

---

## Executive Summary

Jachin Sync is a secure practice management coordination platform for accounting firms. Unlike traditional practice management software, it does NOT store sensitive documents or replace existing tools. Instead, it acts as a **lightweight coordination layer** that:

- Syncs client data across QuickBooks Online, Business Central, and Karbon
- Tracks services performed for each client without recreating workflows
- Manages license renewals with communication tracking
- Automates billing batch generation
- Provides unified dashboard for all client activities

**Core Philosophy:**
- **Integration over Replacement**: Work with existing tools
- **Metadata over Documents**: Track status, never store sensitive tax documents
- **Privacy-First**: Zero AI training on client data, SOC 2 compliant
- **Lightweight**: Fast, focused, doesn't try to do everything

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Desktop   │  │   Mobile   │  │   Tablet   │            │
│  │  Browser   │  │  Browser   │  │  Browser   │            │
│  └──────┬─────┘  └──────┬─────┘  └──────┬─────┘            │
└─────────┼────────────────┼────────────────┼─────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           │ HTTPS/TLS 1.3
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    VERCEL EDGE NETWORK                       │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           React Frontend (TypeScript)                 │  │
│  │  • Client Dashboard    • License Tracker              │  │
│  │  • Service Management  • Billing Automation           │  │
│  │  • Data Sync Monitor   • User Management              │  │
│  └────────────────────┬─────────────────────────────────┘  │
└───────────────────────┼──────────────────────────────────────┘
                        │ REST API (JWT)
                        ▼
┌─────────────────────────────────────────────────────────────┐
│              RENDER/HEROKU (Rails API Backend)              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Rails 7 API (Ruby 3.2+)                     │  │
│  │  • Authentication (JWT + 2FA)                         │  │
│  │  • Business Logic Layer                               │  │
│  │  • Integration Orchestration                          │  │
│  │  • Background Job Processing (Sidekiq)                │  │
│  └────────────────────┬─────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │        PostgreSQL 14+ (Encrypted at Rest)            │  │
│  │  • Client metadata only (NO sensitive documents)      │  │
│  │  • Service tracking, statuses, relationships          │  │
│  │  • Audit logs, sync history, communications           │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │                Redis (Session/Cache)                  │  │
│  │  • Session storage      • Rate limiting               │  │
│  │  • Job queue            • Real-time sync coordination │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────┬────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
┌─────────────────┐ ┌─────────────┐ ┌──────────────┐
│  QuickBooks     │ │  Business   │ │   Karbon     │
│  Online API     │ │  Central    │ │   API        │
│  (OAuth 2.0)    │ │  (OData)    │ │  (API Key)   │
└─────────────────┘ └─────────────┘ └──────────────┘
```

### Request Flow

```
1. User Login
   Browser → Vercel → Rails API → Validate Credentials → Generate JWT
   → Check 2FA → Return Token

2. Data Sync (Automated Background Job)
   Sidekiq Job → QBO API → Transform Data → Update PostgreSQL
   → Notify Business Central → Update Karbon Work Items
   → Log Sync Result → Send Notifications

3. License Renewal Alert
   Cron Job → Check Expiring Licenses → Create Notifications
   → Send Email via SendGrid → Log Communication
   → Update License Status

4. Billing Batch Generation
   User Action → Rails API → Query QBO Open Invoices
   → Group by Preferences → Generate PDF/Email Templates
   → Mark as Sent → Update QBO with Notes
```

---

## Technology Stack

### Frontend (Vercel)
```javascript
{
  "framework": "React 18.x",
  "language": "TypeScript 5.x",
  "bundler": "Vite",
  "ui": "Tailwind CSS 3.x + shadcn/ui",
  "state": "TanStack Query (React Query) + Zustand",
  "routing": "React Router v6",
  "forms": "React Hook Form + Zod",
  "http": "Axios",
  "auth": "JWT with refresh tokens",
  "2fa": "otplib + qrcode.react",
  "charts": "Recharts",
  "icons": "Lucide React"
}
```

### Backend (Render/Heroku)
```ruby
# Gemfile
ruby '3.2.2'
gem 'rails', '~> 7.1'
gem 'pg', '~> 1.5'                    # PostgreSQL
gem 'puma', '~> 6.0'                  # App server
gem 'rack-cors'                       # CORS handling
gem 'bcrypt', '~> 3.1'                # Password hashing
gem 'jwt', '~> 2.7'                   # JWT tokens
gem 'rotp', '~> 6.3'                  # 2FA TOTP
gem 'rqrcode', '~> 2.2'               # QR code generation
gem 'sidekiq', '~> 7.0'               # Background jobs
gem 'redis', '~> 5.0'                 # Cache/sessions
gem 'httparty', '~> 0.21'             # HTTP client
gem 'oauth2', '~> 2.0'                # OAuth 2.0
gem 'quickbooks-ruby', '~> 1.0'       # QBO integration
gem 'odata-client', '~> 0.5'          # Business Central OData
gem 'pundit', '~> 2.3'                # Authorization
gem 'paranoia', '~> 2.6'              # Soft deletes
gem 'audited', '~> 5.0'               # Audit trail
gem 'attr_encrypted', '~> 4.0'        # Field encryption
gem 'sendgrid-ruby'                   # Email delivery
gem 'whenever', require: false        # Cron jobs
```

### Database
- **PostgreSQL 14+** with pgcrypto extension
- **Redis 7+** for caching and job queue

### DevOps & Infrastructure
- **Vercel**: Frontend deployment (automatic deployments from GitHub)
- **Render/Heroku**: Rails API hosting
- **GitHub Actions**: CI/CD pipeline
- **Sentry**: Error tracking
- **LogDNA/Papertrail**: Log aggregation

---

## Database Schema

### Core Tables

```sql
-- Users and Authentication
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) NOT NULL UNIQUE,
  encrypted_password VARCHAR(255) NOT NULL,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  role VARCHAR(50) NOT NULL DEFAULT 'preparer',
    -- Roles: admin, manager, preparer, reviewer, view_only
  two_factor_secret_encrypted VARCHAR(255),
  two_factor_enabled BOOLEAN DEFAULT FALSE,
  last_sign_in_at TIMESTAMP,
  sign_in_count INTEGER DEFAULT 0,
  deleted_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- Clients (Master Record - Metadata Only)
CREATE TABLE clients (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  business_name VARCHAR(255),
  
  -- System Integration IDs
  qbo_customer_id VARCHAR(100),
  business_central_id VARCHAR(100),
  karbon_client_id VARCHAR(100),
  
  -- Contact Information (Encrypted)
  primary_contact_encrypted VARCHAR(255),
  email_encrypted VARCHAR(255),
  phone_encrypted VARCHAR(255),
  
  -- Status
  status VARCHAR(50) NOT NULL DEFAULT 'active',
    -- active, inactive, ownership_change, closed
  
  -- Metadata
  last_synced_at TIMESTAMP,
  sync_status VARCHAR(50) DEFAULT 'pending',
  
  deleted_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_clients_name ON clients(name);
CREATE INDEX idx_clients_qbo_id ON clients(qbo_customer_id);
CREATE INDEX idx_clients_bc_id ON clients(business_central_id);
CREATE INDEX idx_clients_karbon_id ON clients(karbon_client_id);
CREATE INDEX idx_clients_status ON clients(status);

-- Services Configuration
CREATE TABLE services (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL UNIQUE,
  category VARCHAR(50) NOT NULL,
    -- tax_return, sales_tax, payroll_tax, uo_tax, 
    -- license_renewal, bookkeeping, advisory
  description TEXT,
  is_recurring BOOLEAN DEFAULT FALSE,
  typical_frequency VARCHAR(50),
    -- monthly, quarterly, annually, ad_hoc
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Client Services (Which services does each client get?)
CREATE TABLE client_services (
  id BIGSERIAL PRIMARY KEY,
  client_id BIGINT NOT NULL REFERENCES clients(id),
  service_id BIGINT NOT NULL REFERENCES services(id),
  
  -- Service Details
  frequency VARCHAR(50),
  billing_rate DECIMAL(10, 2),
  is_active BOOLEAN DEFAULT TRUE,
  
  -- Assignment
  assigned_user_id BIGINT REFERENCES users(id),
  
  -- Tracking
  last_completed_at TIMESTAMP,
  next_due_date DATE,
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  
  UNIQUE(client_id, service_id)
);

CREATE INDEX idx_client_services_client ON client_services(client_id);
CREATE INDEX idx_client_services_service ON client_services(service_id);
CREATE INDEX idx_client_services_user ON client_services(assigned_user_id);

-- Service Instances (Individual service executions)
CREATE TABLE service_instances (
  id BIGSERIAL PRIMARY KEY,
  client_service_id BIGINT NOT NULL REFERENCES client_services(id),
  
  -- Instance Details
  period_start DATE,
  period_end DATE,
  status VARCHAR(50) NOT NULL DEFAULT 'pending',
    -- pending, in_progress, review, filed, completed, failed
  
  -- Work Tracking (Karbon integration)
  karbon_work_item_id VARCHAR(100),
  
  -- Metadata
  notes TEXT,
  filed_at TIMESTAMP,
  confirmation_number VARCHAR(100),
  
  -- Assignment
  preparer_id BIGINT REFERENCES users(id),
  reviewer_id BIGINT REFERENCES users(id),
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_service_instances_client_service ON service_instances(client_service_id);
CREATE INDEX idx_service_instances_status ON service_instances(status);
CREATE INDEX idx_service_instances_period ON service_instances(period_start, period_end);

-- Licenses
CREATE TABLE licenses (
  id BIGSERIAL PRIMARY KEY,
  client_id BIGINT NOT NULL REFERENCES clients(id),
  
  -- License Details
  license_type VARCHAR(100) NOT NULL,
    -- tobacco_retail, liquor, business_license, etc.
  license_number VARCHAR(100),
  
  -- Dates
  issue_date DATE,
  expiry_date DATE NOT NULL,
  renewal_date DATE,
  
  -- Status
  status VARCHAR(50) NOT NULL DEFAULT 'active',
    -- active, expiring_soon, expired, renewed, pending_renewal
  
  -- Tracking
  last_mailed_at TIMESTAMP,
  mailed_by_user_id BIGINT REFERENCES users(id),
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_licenses_client ON licenses(client_id);
CREATE INDEX idx_licenses_expiry ON licenses(expiry_date);
CREATE INDEX idx_licenses_status ON licenses(status);

-- Communication Log
CREATE TABLE communications (
  id BIGSERIAL PRIMARY KEY,
  client_id BIGINT NOT NULL REFERENCES clients(id),
  
  -- Communication Details
  communication_type VARCHAR(50) NOT NULL,
    -- email, phone, mail, text, meeting
  direction VARCHAR(20) NOT NULL,
    -- inbound, outbound
  subject VARCHAR(255),
  body TEXT,
  
  -- Related Records
  license_id BIGINT REFERENCES licenses(id),
  service_instance_id BIGINT REFERENCES service_instances(id),
  
  -- Metadata
  sent_by_user_id BIGINT REFERENCES users(id),
  sent_at TIMESTAMP NOT NULL DEFAULT NOW(),
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_communications_client ON communications(client_id);
CREATE INDEX idx_communications_type ON communications(communication_type);
CREATE INDEX idx_communications_sent_at ON communications(sent_at);

-- Billing Preferences
CREATE TABLE billing_preferences (
  id BIGSERIAL PRIMARY KEY,
  client_id BIGINT NOT NULL REFERENCES clients(id),
  
  -- Preferences
  billing_frequency VARCHAR(50) DEFAULT 'monthly',
    -- monthly, quarterly, annually, per_service
  delivery_method VARCHAR(50) DEFAULT 'email',
    -- email, mail, both
  
  -- QBO Integration
  qbo_invoice_template VARCHAR(100),
  auto_generate_invoices BOOLEAN DEFAULT FALSE,
  
  -- Assignment
  salesperson_user_id BIGINT REFERENCES users(id),
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  
  UNIQUE(client_id)
);

-- Sync History (Audit Trail)
CREATE TABLE sync_events (
  id BIGSERIAL PRIMARY KEY,
  
  -- System
  system_name VARCHAR(50) NOT NULL,
    -- qbo, business_central, karbon
  
  -- Event Details
  event_type VARCHAR(50) NOT NULL,
    -- full_sync, incremental_sync, webhook, manual
  status VARCHAR(50) NOT NULL,
    -- success, partial_success, failed
  
  -- Results
  records_processed INTEGER,
  records_created INTEGER,
  records_updated INTEGER,
  errors_count INTEGER,
  error_details JSONB,
  
  -- Timing
  started_at TIMESTAMP NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMP,
  duration_ms INTEGER,
  
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_sync_events_system ON sync_events(system_name);
CREATE INDEX idx_sync_events_status ON sync_events(status);
CREATE INDEX idx_sync_events_started ON sync_events(started_at);

-- Audit Trail (provided by 'audited' gem)
-- Automatically tracks all changes to important tables
```

### Data Relationships

```
Users
  ├── Assigned to → Client Services
  ├── Preparer for → Service Instances
  └── Reviewer for → Service Instances

Clients
  ├── Has many → Client Services
  ├── Has many → Licenses
  ├── Has many → Communications
  └── Has one → Billing Preference

Services
  └── Assigned to many → Clients (via Client Services)

Client Services
  ├── Belongs to → Client
  ├── Belongs to → Service
  ├── Assigned to → User
  └── Has many → Service Instances

Service Instances
  ├── Belongs to → Client Service
  ├── Assigned to → Preparer (User)
  └── Reviewed by → Reviewer (User)

Licenses
  ├── Belongs to → Client
  └── Mailed by → User

Communications
  ├── Belongs to → Client
  ├── May relate to → License
  └── May relate to → Service Instance
```

---

## Security Architecture

### Authentication Flow

```
1. User Login (POST /api/v1/auth/login)
   ├── Validate email/password (BCrypt)
   ├── Check 2FA enabled?
   │   ├── Yes → Return 2FA_REQUIRED token
   │   └── No → Generate JWT + Refresh Token
   └── Return tokens

2. 2FA Verification (POST /api/v1/auth/verify_2fa)
   ├── Validate 2FA_REQUIRED token
   ├── Verify TOTP code
   ├── Generate JWT + Refresh Token
   └── Return tokens

3. Authenticated Requests
   ├── Include: Authorization: Bearer <JWT>
   ├── API validates JWT signature
   ├── Check expiration (15 min)
   └── Load user from token

4. Token Refresh (POST /api/v1/auth/refresh)
   ├── Send refresh token (7 days)
   ├── Validate refresh token
   ├── Generate new JWT
   └── Return new JWT
```

### Security Measures

#### 1. Authentication
- **BCrypt password hashing** (cost factor: 12)
- **JWT tokens** with 15-minute expiration
- **Refresh tokens** with 7-day expiration, stored in Redis
- **2FA via TOTP** (Time-based One-Time Password)
- **Rate limiting**: 5 failed login attempts → 15-minute lockout

#### 2. Authorization (Pundit Policies)
```ruby
# Role hierarchy
admin > manager > reviewer > preparer > view_only

# Permissions matrix
Role          | View Clients | Edit Clients | Delete | Billing | Settings
--------------|--------------|--------------|--------|---------|----------
Admin         | ✓            | ✓            | ✓      | ✓       | ✓
Manager       | ✓            | ✓            | ✓      | ✓       | ✗
Reviewer      | ✓            | Own only     | ✗      | View    | ✗
Preparer      | ✓            | Own only     | ✗      | ✗       | ✗
View Only     | ✓            | ✗            | ✗      | ✗       | ✗
```

#### 3. Data Encryption
```ruby
# Encryption at Rest
- PostgreSQL pgcrypto extension
- Field-level encryption for sensitive data:
  * Contact names, emails, phone numbers
  * 2FA secrets
  * API tokens/credentials

# Encryption in Transit
- TLS 1.3 for all connections
- HTTPS enforced (HSTS headers)
- Certificate pinning in mobile apps (future)

# Key Management
- Environment variables for encryption keys
- Separate keys per environment
- Annual key rotation policy
```

#### 4. Audit Trail
```ruby
# All changes tracked via 'audited' gem
- Who made the change
- What was changed (before/after)
- When it happened
- From which IP address
- User agent information

# Audit retention: 7 years (compliance)
```

#### 5. API Security
```ruby
# Rate Limiting (Rack::Attack)
- 5 requests/second per IP
- 100 requests/5 minutes per authenticated user
- 1000 requests/hour per API key

# CORS Configuration
- Whitelist frontend domains only
- No wildcard origins
- Credentials required

# Input Validation
- Strong params filtering
- JSON Schema validation
- SQL injection prevention (parameterized queries)
- XSS protection (Content Security Policy headers)
```

#### 6. Infrastructure Security
```ruby
# Network
- No direct database access from public internet
- VPC/private networking for backend services
- WAF (Web Application Firewall) on Vercel

# Secrets Management
- Environment variables via Vercel/Render
- No secrets in code or Git
- Automated secret rotation

# Backups
- Daily automated PostgreSQL backups
- 30-day retention
- Encrypted backups
- Tested restore procedures
```

### SOC 2 Compliance Checklist
- [x] Access controls and authentication
- [x] Data encryption (rest and transit)
- [x] Audit logging
- [x] Incident response procedures
- [x] Backup and disaster recovery
- [x] Change management (Git + CI/CD)
- [x] Vendor management (document all third parties)
- [ ] Annual penetration testing (post-MVP)
- [ ] Security awareness training (post-MVP)
- [ ] Formal security policies documentation (post-MVP)

---

## Integration Strategy

### 1. QuickBooks Online Integration

**Authentication:** OAuth 2.0  
**API Documentation:** https://developer.intuit.com/

```ruby
# Sync Strategy
class QboSyncService
  # Full sync: Every 6 hours
  def full_sync
    sync_customers
    sync_invoices
    sync_payments
  end
  
  # Real-time webhooks for immediate updates
  def handle_webhook(event)
    case event.entity_name
    when 'Customer'
      sync_single_customer(event.id)
    when 'Invoice'
      sync_single_invoice(event.id)
    end
  end
  
  private
  
  def sync_customers
    qbo_customers = fetch_qbo_customers
    qbo_customers.each do |qbo_customer|
      client = Client.find_or_initialize_by(qbo_customer_id: qbo_customer.id)
      client.update!(
        name: qbo_customer.display_name,
        email_encrypted: encrypt(qbo_customer.primary_email),
        phone_encrypted: encrypt(qbo_customer.primary_phone),
        last_synced_at: Time.current
      )
    end
  end
end

# Data Mapping
QBO Customer → Client
  - Id → qbo_customer_id
  - DisplayName → name
  - PrimaryEmailAddr → email_encrypted
  - PrimaryPhone → phone_encrypted
  - Active → status

QBO Invoice → Used for billing automation
  - CustomerId → client.qbo_customer_id
  - Balance → open amount
  - DueDate → due date
```

### 2. Business Central Integration

**Authentication:** OAuth 2.0 with Azure AD  
**API:** OData v4  
**Documentation:** https://learn.microsoft.com/en-us/dynamics365/business-central/

```ruby
# Sync Strategy
class BusinessCentralSyncService
  # OData query with filter
  def sync_customers
    # GET /api/v2.0/companies({companyId})/customers
    response = odata_client.get('customers', {
      '$filter' => "modifiedDateTime gt #{last_sync_time}",
      '$select' => 'id,displayName,email,phoneNumber,blocked'
    })
    
    response['value'].each do |bc_customer|
      client = Client.find_or_initialize_by(
        business_central_id: bc_customer['id']
      )
      client.update!(
        name: bc_customer['displayName'],
        status: bc_customer['blocked'] ? 'inactive' : 'active',
        last_synced_at: Time.current
      )
    end
  end
  
  # Push updates back to Business Central
  def update_customer_status(client, new_status)
    odata_client.patch("customers(#{client.business_central_id})", {
      blocked: new_status == 'inactive'
    })
  end
end

# Data Mapping
BC Customer → Client
  - id → business_central_id
  - displayName → name
  - email → email_encrypted
  - phoneNumber → phone_encrypted
  - blocked → status mapping

# Note: "Label Group" custom field
# Access via: /customers(id)?$expand=customFields
```

### 3. Karbon Integration

**Authentication:** API Key  
**Documentation:** https://developers.karbonhq.com/

```ruby
# Sync Strategy
class KarbonSyncService
  BASE_URL = 'https://api.karbonhq.com/v3'
  
  # Sync contacts
  def sync_contacts
    contacts = karbon_api_get('/contacts')
    contacts.each do |karbon_contact|
      if karbon_contact['type'] == 'Client'
        client = Client.find_or_initialize_by(
          karbon_client_id: karbon_contact['key']
        )
        client.update!(
          name: karbon_contact['name'],
          email_encrypted: encrypt(karbon_contact['email']),
          last_synced_at: Time.current
        )
      end
    end
  end
  
  # Link service instances to Karbon work items
  def create_work_item(service_instance)
    work_item = karbon_api_post('/work', {
      clientKey: service_instance.client.karbon_client_id,
      title: "#{service_instance.service_name} - #{service_instance.period}",
      workType: map_service_to_work_type(service_instance.service),
      dueDate: service_instance.next_due_date,
      assignedTo: service_instance.preparer.email
    })
    
    service_instance.update!(karbon_work_item_id: work_item['key'])
  end
  
  # DON'T recreate workflows - just link to existing work items
  def link_to_existing_work_item(service_instance, karbon_work_key)
    service_instance.update!(karbon_work_item_id: karbon_work_key)
  end
end

# Data Mapping
Karbon Contact → Client
  - key → karbon_client_id
  - name → name
  - email → email_encrypted
  
Service Instance → Karbon Work Item (read-only link)
  - Service instance tracks karbon_work_item_id
  - Updates flow: Karbon → Jachin Sync (not reverse)
```

### 4. QuickBooks Desktop Integration (Payroll Data)

**Method:** Web Connector (QBWC) or QODBC  
**Access:** Read-only for payroll data

```ruby
# Option A: QB Web Connector (QBXML)
# - Requires Windows service running on client network
# - Polls for data periodically
# - Uses QBXML format

# Option B: QODBC (SQL-like queries)
# - Requires QODBC driver on client machine
# - Direct SQL queries to QB Desktop
# - Better for on-demand data access

# Implementation: Manual export for MVP
# Given QB Desktop is working well, we'll support:
# 1. Manual CSV export from QB Desktop
# 2. Upload CSV to Jachin Sync
# 3. Parse and link to clients

class QbDesktopImportService
  def import_payroll_csv(file)
    CSV.foreach(file, headers: true) do |row|
      client = Client.find_by(name: row['Client Name'])
      next unless client
      
      # Store payroll summary metadata only
      client.update!(
        last_payroll_processed: row['Pay Date'],
        payroll_frequency: row['Frequency'],
        payroll_notes: row['Notes']
      )
    end
  end
end
```

### Integration Sync Schedule

```ruby
# config/schedule.rb (Whenever gem)

# QuickBooks Online - Frequent
every 15.minutes do
  runner "QboSyncService.new.incremental_sync"
end

every 6.hours do
  runner "QboSyncService.new.full_sync"
end

# Business Central - Less frequent
every 30.minutes do
  runner "BusinessCentralSyncService.new.sync_customers"
end

# Karbon - Contacts and work items
every 1.hour do
  runner "KarbonSyncService.new.sync_contacts"
end

every 2.hours do
  runner "KarbonSyncService.new.sync_work_items_status"
end

# License expiration checks
every 1.day, at: '9:00 am' do
  runner "LicenseExpirationService.new.check_and_notify"
end
```

---

## MVP Feature Set

### Phase 1: Core MVP (6-8 weeks)

#### Week 1-2: Foundation
- [x] Project setup (React + Rails)
- [x] Database schema implementation
- [x] Authentication system (email/password + 2FA)
- [x] User management (RBAC)
- [x] Deployment configuration (Vercel + Render)

#### Week 3-4: Data Sync
- [ ] QuickBooks Online integration
  - OAuth 2.0 flow
  - Customer sync
  - Invoice sync
  - Webhook handling
- [ ] Business Central integration
  - OAuth + Azure AD
  - Customer sync
  - Status sync (active/inactive)
- [ ] Karbon integration
  - API key setup
  - Contact sync
  - Work item linking (read-only)
- [ ] Sync dashboard
  - Real-time sync status
  - Error handling
  - Manual sync triggers

#### Week 5-6: Client & Service Management
- [ ] Client dashboard
  - Unified client list
  - System sync status indicators
  - Quick actions
- [ ] Service assignment
  - Add services to clients
  - Assign team members
  - Set frequencies
- [ ] Service tracking
  - Create service instances
  - Update status
  - Link to Karbon work items
  - Track completion

#### Week 7-8: License & Billing
- [ ] License renewal tracker
  - Add licenses
  - Expiration tracking
  - Automated alerts (60/30/15 days)
  - Mailing status tracking
  - Communication log
- [ ] Billing automation
  - Configure client preferences
  - Pull open invoices from QBO
  - Generate billing batches
  - Filter by frequency/method
  - Track communication

### Feature Details

#### 1. Data Sync Dashboard
```
Features:
- Real-time sync status per system
- Last sync timestamp
- Success/failure indicators
- Sync history log
- Manual "Sync Now" buttons
- Conflict resolution interface
- Error notifications

UI Components:
- Status cards (QBO, BC, Karbon)
- Sync history timeline
- Error alerts
- Progress indicators
```

#### 2. Client Dashboard
```
Features:
- Search/filter clients
- View all services per client
- See sync status across systems
- Quick actions (edit, sync, view details)
- Service status indicators
- License status indicators
- Recent communications

Filters:
- By status (active, inactive, etc.)
- By assigned user
- By service type
- By sync status
- By system (has QBO, has BC, etc.)
```

#### 3. Service Management
```
Features:
- Service library (tax return, sales tax, etc.)
- Assign services to clients
- Set frequency (monthly, quarterly, etc.)
- Assign team members
- Track due dates
- Update status workflow
- Link to Karbon work items

Status Workflow:
pending → in_progress → review → filed → completed
```

#### 4. License Tracker
```
Features:
- Add/edit licenses
- Expiration calendar view
- Automated expiration alerts
- Mailing status tracking
- Communication log
- Client notification automation
- Renewal workflow

Alerts:
- 60 days before expiration
- 30 days before expiration
- 15 days before expiration
- Day of expiration
```

#### 5. Billing Automation
```
Features:
- Configure client billing preferences
- Generate billing batches
- Filter by salesperson
- Filter by frequency
- Filter by delivery method
- Pull open invoices from QBO
- Generate PDF statements
- Generate email templates
- Track sent communications
- Update QBO with notes

Workflow:
1. Select criteria (salesperson, frequency, method)
2. System pulls matching clients + open invoices
3. Generate letters/emails
4. Preview before sending
5. Send batch
6. Log communications
7. Update QBO
```

---

## Deployment Architecture

### Infrastructure Setup

```
GitHub Repository (afiakyalo/jachin-sync)
  ├── /frontend (React + TypeScript)
  │   └── Deploy to Vercel (auto on push to main)
  │
  └── /backend (Rails API)
      └── Deploy to Render (auto on push to main)

Environment Setup:
  ├── Development (local)
  ├── Staging (staging.jachinsync.com - future)
  └── Production (app.jachinsync.com or custom domain)
```

### Vercel Configuration

```json
// vercel.json
{
  "version": 2,
  "builds": [
    {
      "src": "frontend/package.json",
      "use": "@vercel/static-build",
      "config": {
        "distDir": "dist"
      }
    }
  ],
  "routes": [
    {
      "src": "/api/(.*)",
      "dest": "https://jachin-sync-api.onrender.com/api/$1"
    },
    {
      "src": "/(.*)",
      "dest": "/index.html"
    }
  ],
  "env": {
    "VITE_API_URL": "https://jachin-sync-api.onrender.com"
  }
}
```

### Render Configuration

```yaml
# render.yaml
services:
  - type: web
    name: jachin-sync-api
    env: ruby
    buildCommand: bundle install && bundle exec rails db:migrate
    startCommand: bundle exec puma -C config/puma.rb
    envVars:
      - key: RAILS_ENV
        value: production
      - key: DATABASE_URL
        fromDatabase:
          name: jachin-sync-db
          property: connectionString
      - key: REDIS_URL
        fromService:
          name: jachin-sync-redis
          type: redis
          property: connectionString
      - key: SECRET_KEY_BASE
        generateValue: true
      - key: ENCRYPTION_KEY
        generateValue: true

  - type: redis
    name: jachin-sync-redis
    plan: starter

databases:
  - name: jachin-sync-db
    plan: starter
    databaseName: jachin_sync_production
```

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: cd frontend && npm install && npm run build
      - run: npm run test
      # Vercel auto-deploys on push

  backend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.2
      - run: cd backend && bundle install
      - run: bundle exec rspec
      - run: bundle exec rubocop
      # Render auto-deploys on push
```

### Environment Variables

```bash
# Frontend (.env.production)
VITE_API_URL=https://jachin-sync-api.onrender.com
VITE_APP_NAME=Jachin Sync
VITE_SENTRY_DSN=<sentry_dsn>

# Backend (Render environment)
RAILS_ENV=production
DATABASE_URL=<postgres_url>
REDIS_URL=<redis_url>
SECRET_KEY_BASE=<generated>
ENCRYPTION_KEY=<generated>

# OAuth/API Keys
QBO_CLIENT_ID=<from_intuit>
QBO_CLIENT_SECRET=<from_intuit>
QBO_REDIRECT_URI=https://app.jachinsync.com/oauth/qbo/callback

BC_CLIENT_ID=<from_azure>
BC_CLIENT_SECRET=<from_azure>
BC_TENANT_ID=<azure_tenant>

KARBON_API_KEY=<from_karbon>

# Email
SENDGRID_API_KEY=<from_sendgrid>
FROM_EMAIL=noreply@jachinsync.com

# Monitoring
SENTRY_DSN=<sentry_dsn>
```

---

## Development Roadmap

### MVP Phases

#### Phase 0: Setup (Week 1)
- [ ] GitHub repository setup
- [ ] Vercel account setup
- [ ] Render account setup
- [ ] Development environment configuration
- [ ] Initial database schema
- [ ] Authentication system

#### Phase 1: Data Sync (Weeks 2-4)
- [ ] QBO OAuth integration
- [ ] QBO customer sync
- [ ] Business Central OAuth
- [ ] Business Central customer sync
- [ ] Karbon API integration
- [ ] Karbon contact sync
- [ ] Sync dashboard UI
- [ ] Background job processing

#### Phase 2: Core Features (Weeks 5-6)
- [ ] Client dashboard
- [ ] Service library setup
- [ ] Client service assignment
- [ ] Service instance tracking
- [ ] Status workflows
- [ ] Team member assignment

#### Phase 3: License & Billing (Weeks 7-8)
- [ ] License CRUD operations
- [ ] Expiration tracking
- [ ] Automated alerts
- [ ] Communication logging
- [ ] Billing preference setup
- [ ] Billing batch generation
- [ ] QBO invoice integration

#### Phase 4: Polish & Testing (Weeks 9-10)
- [ ] UI/UX refinement
- [ ] Security audit
- [ ] Performance optimization
- [ ] Comprehensive testing
- [ ] Documentation
- [ ] User training materials
- [ ] Production deployment

### Post-MVP Features (Future)

#### Phase 5: Advanced Features
- Document scanning/OCR
- Client portal (view-only)
- Mobile app (React Native)
- Advanced reporting/analytics
- Batch operations
- Email templates customization
- Automated workflows

#### Phase 6: Compliance & Enterprise
- SOC 2 Type II certification
- Annual penetration testing
- White-label capabilities
- Multi-firm support
- Advanced permissions
- API for third-party integrations

---

## Technical Debt & Considerations

### Known Limitations in MVP
1. **Manual QB Desktop Integration**: CSV upload instead of automated sync
2. **No Document Storage**: By design, but may need secure vault later
3. **Basic Conflict Resolution**: Manual intervention required for sync conflicts
4. **Limited Reporting**: Basic dashboards only, advanced analytics post-MVP
5. **No Real-time Collaboration**: Polling-based updates, not WebSocket

### Scalability Considerations
1. **Database**: PostgreSQL can handle 100K+ clients easily
2. **API Rate Limits**: Implement caching and batching for third-party APIs
3. **Background Jobs**: Sidekiq can scale horizontally
4. **Frontend**: Code splitting and lazy loading for large datasets
5. **Monitoring**: Add APM (Application Performance Monitoring) post-MVP

### Security Recommendations
1. **Annual security audit** starting Year 2
2. **Penetration testing** before handling >50 firms
3. **Bug bounty program** once product matures
4. **Compliance certifications** (SOC 2 Type II) by Year 2
5. **Regular dependency updates** via Dependabot

---

## Conclusion

This architecture provides a solid foundation for a secure, scalable practice management platform. The MVP focuses on the most painful problems (data sync, client tracking, license renewals, billing automation) while leaving room for future expansion.

**Key Success Factors:**
1. Integration-first approach (don't replace existing tools)
2. Security-first design (encryption, 2FA, audit trails)
3. Privacy-first architecture (no sensitive document storage)
4. User-centric features (solve real problems, not build kitchen sink)
5. Maintainable codebase (clean architecture, good tests, documentation)

**Next Steps:**
1. Review and approve architecture
2. Set up GitHub repository
3. Configure Vercel and Render accounts
4. Begin Phase 0 development
5. Weekly progress reviews

---

**Document Version:** 1.0.0  
**Last Updated:** January 21, 2026  
**Maintained by:** Development Team  
**Questions?** Contact development lead
