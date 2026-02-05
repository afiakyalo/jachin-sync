# Jachin Sync - Multi-Tenancy Architecture Guide

**How to Serve Multiple Firms from One Platform**

---

## The Question

**"How do I differentiate one firm's data from others? Do I do separate deployments per firm?"**

## The Answer

**One deployment serves all firms.** Data is separated by `firm_id` at the database level. This is called **multi-tenant architecture** and is how virtually all SaaS applications work (Salesforce, Slack, QuickBooks Online, etc.).

---

## Multi-Tenancy Explained Simply

### The Concept

Think of it like an apartment building:
- **One building** (your application)
- **Multiple tenants** (accounting firms)
- **Separate apartments** (their data, isolated by firm_id)
- **Shared infrastructure** (plumbing, electricity = your servers, database)

### Why This Works

**Benefits:**
✅ One codebase to maintain
✅ One deployment to manage
✅ Lower infrastructure costs
✅ Easy to scale (add more firms without new servers)
✅ Shared updates (deploy once, all firms get it)
✅ Lower price point (can charge $399/mo instead of $2,000/mo)

**Security:**
✅ Database-level isolation via `firm_id`
✅ Each firm only sees their own data
✅ Impossible for Firm A to access Firm B's data (if implemented correctly)
✅ Row-level security policies
✅ Application-level enforcement

---

## Database Schema Changes for Multi-Tenancy

### Current Schema (Single Firm)

```sql
-- Your original design assumed one firm
CREATE TABLE clients (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255),
  email_encrypted VARCHAR(255),
  ...
);
```

### Multi-Tenant Schema (Multiple Firms)

```sql
-- Add firms table
CREATE TABLE firms (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,  -- e.g., 'smith-cpa'
  subdomain VARCHAR(100) UNIQUE,      -- e.g., 'smith.jachinsync.com'
  
  -- Subscription
  plan VARCHAR(50) NOT NULL DEFAULT 'professional',
    -- starter, professional, enterprise
  status VARCHAR(50) NOT NULL DEFAULT 'trial',
    -- trial, active, suspended, cancelled
  trial_ends_at TIMESTAMP,
  
  -- Billing
  stripe_customer_id VARCHAR(100),
  subscription_id VARCHAR(100),
  
  -- Settings
  settings JSONB DEFAULT '{}',
  
  -- Timestamps
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

-- Now every table gets firm_id
CREATE TABLE clients (
  id BIGSERIAL PRIMARY KEY,
  firm_id BIGINT NOT NULL REFERENCES firms(id) ON DELETE CASCADE,
  
  name VARCHAR(255) NOT NULL,
  email_encrypted VARCHAR(255),
  ...
  
  CONSTRAINT clients_firm_unique UNIQUE(firm_id, name)
);

CREATE INDEX idx_clients_firm_id ON clients(firm_id);

-- Users belong to firms
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  firm_id BIGINT NOT NULL REFERENCES firms(id) ON DELETE CASCADE,
  
  email VARCHAR(255) NOT NULL,
  encrypted_password VARCHAR(255) NOT NULL,
  ...
  
  CONSTRAINT users_firm_email_unique UNIQUE(firm_id, email)
);

CREATE INDEX idx_users_firm_id ON users(firm_id);

-- All other tables follow same pattern
CREATE TABLE licenses (
  id BIGSERIAL PRIMARY KEY,
  firm_id BIGINT NOT NULL REFERENCES firms(id) ON DELETE CASCADE,
  client_id BIGINT NOT NULL REFERENCES clients(id),
  ...
);

CREATE INDEX idx_licenses_firm_id ON licenses(firm_id);

-- And so on for ALL tables
CREATE TABLE service_instances (
  id BIGSERIAL PRIMARY KEY,
  firm_id BIGINT NOT NULL REFERENCES firms(id) ON DELETE CASCADE,
  ...
);

CREATE TABLE communications (
  id BIGSERIAL PRIMARY KEY,
  firm_id BIGINT NOT NULL REFERENCES firms(id) ON DELETE CASCADE,
  ...
);
```

### Critical Points

1. **Every table gets `firm_id`** (except the firms table itself)
2. **Foreign key with CASCADE DELETE** - if firm deleted, all data deleted
3. **Composite unique constraints** - uniqueness scoped to firm
4. **Index on firm_id** - critical for query performance

---

## How Data Isolation Works

### Step 1: User Logs In

```ruby
# AuthController
def login
  user = User.find_by(email: params[:email])
  
  if user&.authenticate(params[:password])
    # Generate JWT token with firm_id embedded
    token = JWT.encode({
      user_id: user.id,
      firm_id: user.firm_id,  # ← Critical!
      exp: 15.minutes.from_now.to_i
    }, Rails.application.secret_key_base)
    
    render json: { token: token, user: user, firm: user.firm }
  else
    render json: { error: 'Invalid credentials' }, status: :unauthorized
  end
end
```

### Step 2: Every Request Includes firm_id

```ruby
# ApplicationController (base controller)
class ApplicationController < ActionController::API
  before_action :authenticate_request
  before_action :set_current_firm
  
  private
  
  def authenticate_request
    token = request.headers['Authorization']&.split(' ')&.last
    
    begin
      @decoded_token = JWT.decode(
        token,
        Rails.application.secret_key_base,
        true,
        algorithm: 'HS256'
      ).first
      
      @current_user = User.find(@decoded_token['user_id'])
    rescue JWT::DecodeError, ActiveRecord::RecordNotFound
      render json: { error: 'Unauthorized' }, status: :unauthorized
    end
  end
  
  def set_current_firm
    # Get firm_id from JWT token
    @current_firm_id = @decoded_token['firm_id']
    @current_firm = Firm.find(@current_firm_id)
    
    # Verify user belongs to this firm (security check)
    unless @current_user.firm_id == @current_firm_id
      render json: { error: 'Unauthorized' }, status: :unauthorized
    end
  end
  
  # Helper method for all controllers to use
  def current_firm
    @current_firm
  end
  
  def current_firm_id
    @current_firm_id
  end
end
```

### Step 3: Every Query is Scoped to firm_id

```ruby
# ClientsController
class ClientsController < ApplicationController
  def index
    # WRONG - would return ALL clients from ALL firms!
    # clients = Client.all
    
    # RIGHT - only returns clients for current firm
    clients = Client.where(firm_id: current_firm_id)
    
    render json: clients
  end
  
  def show
    # Find client, but ONLY within current firm
    client = Client.where(firm_id: current_firm_id).find(params[:id])
    
    render json: client
  rescue ActiveRecord::RecordNotFound
    # This happens if client doesn't exist OR belongs to different firm
    render json: { error: 'Not found' }, status: :not_found
  end
  
  def create
    # Automatically set firm_id when creating
    client = Client.new(client_params)
    client.firm_id = current_firm_id  # ← Force firm_id
    
    if client.save
      render json: client, status: :created
    else
      render json: { errors: client.errors }, status: :unprocessable_entity
    end
  end
end
```

### Step 4: Use Database-Level Security (Extra Protection)

```sql
-- PostgreSQL Row-Level Security (RLS)
ALTER TABLE clients ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see clients from their firm
CREATE POLICY clients_firm_isolation ON clients
  USING (firm_id = current_setting('app.current_firm_id')::bigint);

-- Set firm_id in session when user authenticates
-- In Rails:
ActiveRecord::Base.connection.execute(
  "SET LOCAL app.current_firm_id = #{current_firm_id}"
)
```

**This means even if you write a buggy query, PostgreSQL enforces isolation!**

---

## Real-World Example Flow

### Scenario: Firm A and Firm B both use Jachin Sync

**Firm A (id: 1):**
- Name: "Smith & Associates CPA"
- URL: `smith.jachinsync.com` or `app.jachinsync.com`
- Users: alice@smithcpa.com, bob@smithcpa.com
- Clients: 150 clients

**Firm B (id: 2):**
- Name: "Johnson Accounting"
- URL: `johnson.jachinsync.com` or `app.jachinsync.com`
- Users: carol@johnsonacct.com
- Clients: 85 clients

### What Happens When Alice Logs In

1. **Login Request:**
   ```json
   POST /api/v1/auth/login
   {
     "email": "alice@smithcpa.com",
     "password": "SecurePass123!"
   }
   ```

2. **Backend Finds User:**
   ```ruby
   user = User.find_by(email: "alice@smithcpa.com")
   # user.firm_id = 1 (Smith & Associates)
   ```

3. **Generate Token:**
   ```ruby
   token = JWT.encode({
     user_id: user.id,
     firm_id: 1,  # ← Alice's firm
     exp: Time.now.to_i + 900
   }, secret_key)
   ```

4. **Alice Requests Clients:**
   ```http
   GET /api/v1/clients
   Authorization: Bearer <token with firm_id=1>
   ```

5. **Backend Extracts firm_id from Token:**
   ```ruby
   # From token: firm_id = 1
   clients = Client.where(firm_id: 1)
   # Returns only Smith & Associates' 150 clients
   ```

6. **Alice Sees Only Her Firm's Data**
   - Dashboard shows 150 clients (Firm A's)
   - License list shows only Firm A's licenses
   - Billing shows only Firm A's invoices
   - **Cannot see any data from Firm B**

### What Happens If Alice Tries to Hack

**Scenario: Alice tries to access Firm B's client**

1. **Alice makes request:**
   ```http
   GET /api/v1/clients/999
   Authorization: Bearer <token with firm_id=1>
   # Client 999 belongs to Firm B (firm_id=2)
   ```

2. **Backend checks:**
   ```ruby
   # Query: Client.where(firm_id: 1).find(999)
   # This will FAIL because client 999 has firm_id=2
   ```

3. **Result:**
   ```json
   {
     "error": "Not found",
     "status": 404
   }
   ```

**Alice gets 404, cannot access Firm B's data. Security maintained!**

---

## Architecture Diagram

```
                              ┌─────────────────────────┐
                              │   Jachin Sync (Vercel)  │
                              │   Frontend React App    │
                              └───────────┬─────────────┘
                                          │
                   ┌──────────────────────┼──────────────────────┐
                   │                      │                      │
         ┌─────────▼──────────┐ ┌────────▼─────────┐ ┌─────────▼──────────┐
         │  Firm A User        │ │  Firm B User      │ │  Firm C User       │
         │  alice@smithcpa.com │ │  carol@johnson.com│ │  dave@chen.com     │
         │  JWT: firm_id=1     │ │  JWT: firm_id=2   │ │  JWT: firm_id=3    │
         └─────────┬───────────┘ └─────────┬─────────┘ └─────────┬──────────┘
                   │                       │                      │
                   └───────────────────────┼──────────────────────┘
                                           │
                              ┌────────────▼─────────────┐
                              │   Rails API (Render)     │
                              │   ApplicationController  │
                              │   - Verify JWT           │
                              │   - Extract firm_id      │
                              │   - Scope all queries    │
                              └────────────┬─────────────┘
                                           │
                              ┌────────────▼─────────────┐
                              │   PostgreSQL Database    │
                              │                          │
                              │   ┌──────────────────┐   │
                              │   │ firms            │   │
                              │   │ ├─ id=1 (Firm A) │   │
                              │   │ ├─ id=2 (Firm B) │   │
                              │   │ └─ id=3 (Firm C) │   │
                              │   └──────────────────┘   │
                              │                          │
                              │   ┌──────────────────┐   │
                              │   │ clients          │   │
                              │   │ ├─ firm_id=1     │   │ ← Firm A clients
                              │   │ ├─ firm_id=1     │   │
                              │   │ ├─ firm_id=2     │   │ ← Firm B clients
                              │   │ ├─ firm_id=2     │   │
                              │   │ ├─ firm_id=3     │   │ ← Firm C clients
                              │   └──────────────────┘   │
                              │                          │
                              │   ┌──────────────────┐   │
                              │   │ All other tables │   │
                              │   │ have firm_id     │   │
                              │   └──────────────────┘   │
                              └──────────────────────────┘

Query Example (Alice from Firm A):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GET /clients → WHERE firm_id = 1 → Returns only Firm A's clients
GET /licenses → WHERE firm_id = 1 → Returns only Firm A's licenses
```

---

## When Would You Use Separate Deployments?

### Scenario 1: White-Label / Enterprise

**Customer:** Large accounting firm wants to brand it as their own tool

**Solution:** Dedicated deployment
- Custom domain: `sync.bigaccountingfirm.com`
- Custom branding, colors, logo
- Separate infrastructure
- Premium pricing: $5,000-10,000/month

**How:**
- Clone your infrastructure
- Deploy to separate Render/Vercel project
- Point custom domain
- Customize frontend branding

### Scenario 2: Regulatory Requirements

**Customer:** Firm with strict data residency requirements

**Example:** "Our data must physically reside in EU servers"

**Solution:** Deploy separate instance in EU region

### Scenario 3: Extreme Scale

**Customer:** 10,000+ user firm (rare)

**Reason:** Performance optimization, dedicated resources

**Solution:** Dedicated infrastructure with custom SLA

### For 99% of Customers: Multi-Tenant is Perfect

**Standard customers ($199-799/month):**
- Shared infrastructure
- Isolated by firm_id
- Lower cost
- Easy to manage

**You only need separate deployments for:**
- White-label customers paying $5K+/month
- Regulatory requirements
- Extreme scale (1,000+ users at one firm)

---

## Pricing by Deployment Model

### Multi-Tenant (Standard SaaS)

**Your Costs:**
- One Vercel deployment: $20/month
- One Render backend: $7/month
- One database: $7/month
- One Redis: $10/month
- **Total: $44/month for ALL customers**

**Customer Pricing:**
- Starter: $199/month
- Professional: $399/month
- Enterprise: $799/month

**Profit Margin:** 
- 10 customers × $399 = $3,990/month revenue
- Cost: $44/month
- Margin: 98.9%

### Dedicated Deployment (White-Label)

**Your Costs per Customer:**
- Vercel (Pro): $20/month
- Render backend: $7/month
- Database: $7/month
- Redis: $10/month
- **Total: $44/month per customer**

**Customer Pricing:**
- White-label: $5,000-10,000/month

**Profit Margin:**
- Revenue: $5,000/month
- Cost: $44/month
- Margin: 99.1% (but you only have 1 customer, not 10)

---

## Implementation Checklist

### Phase 1: Add Multi-Tenancy to Existing Code

- [ ] Create `firms` table
- [ ] Add `firm_id` to all tables
- [ ] Add indexes on `firm_id`
- [ ] Update `ApplicationController` to set `current_firm_id`
- [ ] Update all controllers to scope queries by `firm_id`
- [ ] Add firm signup flow
- [ ] Test data isolation thoroughly

### Phase 2: Firm Signup & Onboarding

- [ ] Create signup page at `/signup`
- [ ] Collect firm info (name, contact, plan)
- [ ] Create firm record
- [ ] Create first admin user
- [ ] Send welcome email
- [ ] Start trial period (14 days)

### Phase 3: Billing Integration

- [ ] Integrate Stripe for subscriptions
- [ ] Handle trial-to-paid conversion
- [ ] Handle plan upgrades/downgrades
- [ ] Handle cancellations
- [ ] Send payment receipts

### Phase 4: Admin Dashboard (for You)

- [ ] View all firms
- [ ] See subscription status
- [ ] Impersonate users (for support)
- [ ] View usage stats per firm
- [ ] Manage billing

---

## Code Examples

### Firm Signup Flow

```ruby
# FirmsController
class FirmsController < ApplicationController
  skip_before_action :authenticate_request, only: [:create]
  
  def create
    # Create firm
    firm = Firm.new(firm_params)
    firm.status = 'trial'
    firm.trial_ends_at = 14.days.from_now
    
    if firm.save
      # Create first admin user
      admin = User.new(
        firm_id: firm.id,
        email: params[:admin_email],
        password: params[:admin_password],
        role: 'admin',
        first_name: params[:admin_first_name],
        last_name: params[:admin_last_name]
      )
      
      if admin.save
        # Send welcome email
        FirmMailer.welcome(firm, admin).deliver_later
        
        # Generate token for immediate login
        token = JWT.encode({
          user_id: admin.id,
          firm_id: firm.id,
          exp: 15.minutes.from_now.to_i
        }, Rails.application.secret_key_base)
        
        render json: {
          message: 'Firm created successfully',
          token: token,
          firm: firm,
          user: admin
        }, status: :created
      else
        firm.destroy
        render json: { errors: admin.errors }, status: :unprocessable_entity
      end
    else
      render json: { errors: firm.errors }, status: :unprocessable_entity
    end
  end
  
  private
  
  def firm_params
    params.require(:firm).permit(:name, :plan)
  end
end
```

### Scoped Queries (Critical Pattern)

```ruby
# app/models/concerns/firm_scoped.rb
module FirmScoped
  extend ActiveSupport::Concern
  
  included do
    belongs_to :firm
    
    validates :firm_id, presence: true
    
    # Default scope ensures all queries are firm-scoped
    default_scope -> { where(firm_id: Current.firm_id) if Current.firm_id }
  end
  
  class_methods do
    # Unscoped access (use carefully!)
    def unscoped_all
      unscoped.all
    end
  end
end

# app/models/client.rb
class Client < ApplicationRecord
  include FirmScoped
  
  # All queries automatically scoped to current firm!
  # Client.all → WHERE firm_id = ?
  # Client.find(id) → WHERE id = ? AND firm_id = ?
end

# app/controllers/application_controller.rb
class ApplicationController < ActionController::API
  before_action :set_current_firm
  
  def set_current_firm
    Current.firm_id = @current_firm_id
  end
end

# app/models/current.rb
class Current < ActiveSupport::CurrentAttributes
  attribute :firm_id, :user_id
end
```

### Testing Data Isolation

```ruby
# spec/requests/clients_spec.rb
RSpec.describe 'Clients API', type: :request do
  let!(:firm_a) { create(:firm, name: 'Firm A') }
  let!(:firm_b) { create(:firm, name: 'Firm B') }
  
  let!(:user_a) { create(:user, firm: firm_a) }
  let!(:user_b) { create(:user, firm: firm_b) }
  
  let!(:client_a1) { create(:client, firm: firm_a, name: 'Client A1') }
  let!(:client_a2) { create(:client, firm: firm_a, name: 'Client A2') }
  let!(:client_b1) { create(:client, firm: firm_b, name: 'Client B1') }
  
  describe 'GET /api/v1/clients' do
    context 'when authenticated as Firm A user' do
      before do
        token = generate_token(user_a)
        get '/api/v1/clients', headers: { 'Authorization': "Bearer #{token}" }
      end
      
      it 'returns only Firm A clients' do
        expect(response).to have_http_status(:ok)
        
        client_names = JSON.parse(response.body).map { |c| c['name'] }
        
        expect(client_names).to include('Client A1', 'Client A2')
        expect(client_names).not_to include('Client B1')
      end
    end
    
    context 'when authenticated as Firm B user' do
      before do
        token = generate_token(user_b)
        get '/api/v1/clients', headers: { 'Authorization': "Bearer #{token}" }
      end
      
      it 'returns only Firm B clients' do
        expect(response).to have_http_status(:ok)
        
        client_names = JSON.parse(response.body).map { |c| c['name'] }
        
        expect(client_names).to include('Client B1')
        expect(client_names).not_to include('Client A1', 'Client A2')
      end
    end
  end
  
  describe 'GET /api/v1/clients/:id' do
    context 'when Firm A user tries to access Firm B client' do
      it 'returns 404 not found' do
        token = generate_token(user_a)
        
        # Try to access client_b1 (belongs to Firm B)
        get "/api/v1/clients/#{client_b1.id}",
            headers: { 'Authorization': "Bearer #{token}" }
        
        expect(response).to have_http_status(:not_found)
      end
    end
  end
end
```

---

## Frontend Changes for Multi-Tenancy

### Signup Page

```typescript
// src/pages/SignupPage.tsx
import React from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { useNavigate } from 'react-router-dom';
import api from '@/lib/api';
import { useAuthStore } from '@/stores/authStore';

const signupSchema = z.object({
  firmName: z.string().min(2, 'Firm name required'),
  plan: z.enum(['starter', 'professional', 'enterprise']),
  adminFirstName: z.string().min(1, 'First name required'),
  adminLastName: z.string().min(1, 'Last name required'),
  adminEmail: z.string().email('Valid email required'),
  adminPassword: z.string().min(8, 'Password must be 8+ characters'),
  confirmPassword: z.string(),
}).refine((data) => data.adminPassword === data.confirmPassword, {
  message: "Passwords don't match",
  path: ["confirmPassword"],
});

type SignupForm = z.infer<typeof signupSchema>;

export default function SignupPage() {
  const navigate = useNavigate();
  const { setAuth } = useAuthStore();
  const { register, handleSubmit, formState: { errors } } = useForm<SignupForm>({
    resolver: zodResolver(signupSchema),
  });

  const onSubmit = async (data: SignupForm) => {
    try {
      const response = await api.firms.create({
        firm: {
          name: data.firmName,
          plan: data.plan,
        },
        admin_first_name: data.adminFirstName,
        admin_last_name: data.adminLastName,
        admin_email: data.adminEmail,
        admin_password: data.adminPassword,
      });

      // Automatically log in after signup
      setAuth(response.data.user, response.data.token, response.data.refresh_token);
      navigate('/dashboard');
    } catch (error) {
      console.error('Signup failed:', error);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center bg-slate-950">
      <div className="max-w-md w-full bg-slate-900 p-8 rounded-lg">
        <h1 className="text-2xl font-bold mb-6">Start Your Free Trial</h1>
        
        <form onSubmit={handleSubmit(onSubmit)}>
          <div className="mb-4">
            <label className="block text-sm font-medium mb-2">Firm Name</label>
            <input
              {...register('firmName')}
              className="w-full px-4 py-2 bg-slate-800 rounded"
            />
            {errors.firmName && (
              <p className="text-red-500 text-sm mt-1">{errors.firmName.message}</p>
            )}
          </div>

          <div className="mb-4">
            <label className="block text-sm font-medium mb-2">Plan</label>
            <select {...register('plan')} className="w-full px-4 py-2 bg-slate-800 rounded">
              <option value="professional">Professional - $399/month</option>
              <option value="starter">Starter - $199/month</option>
              <option value="enterprise">Enterprise - $799/month</option>
            </select>
          </div>

          {/* Admin user fields */}
          <h3 className="text-lg font-semibold mb-3 mt-6">Admin User</h3>
          
          <div className="grid grid-cols-2 gap-4 mb-4">
            <div>
              <label className="block text-sm font-medium mb-2">First Name</label>
              <input {...register('adminFirstName')} className="w-full px-4 py-2 bg-slate-800 rounded" />
            </div>
            <div>
              <label className="block text-sm font-medium mb-2">Last Name</label>
              <input {...register('adminLastName')} className="w-full px-4 py-2 bg-slate-800 rounded" />
            </div>
          </div>

          <div className="mb-4">
            <label className="block text-sm font-medium mb-2">Email</label>
            <input
              type="email"
              {...register('adminEmail')}
              className="w-full px-4 py-2 bg-slate-800 rounded"
            />
          </div>

          <div className="mb-4">
            <label className="block text-sm font-medium mb-2">Password</label>
            <input
              type="password"
              {...register('adminPassword')}
              className="w-full px-4 py-2 bg-slate-800 rounded"
            />
          </div>

          <div className="mb-6">
            <label className="block text-sm font-medium mb-2">Confirm Password</label>
            <input
              type="password"
              {...register('confirmPassword')}
              className="w-full px-4 py-2 bg-slate-800 rounded"
            />
          </div>

          <button
            type="submit"
            className="w-full bg-blue-600 text-white py-3 rounded-lg font-semibold hover:bg-blue-700"
          >
            Start Free 14-Day Trial
          </button>
        </form>

        <p className="mt-4 text-center text-sm text-slate-400">
          Already have an account?{' '}
          <a href="/login" className="text-blue-500 hover:underline">
            Log in
          </a>
        </p>
      </div>
    </div>
  );
}
```

### API Client Updates

```typescript
// src/lib/api.ts additions
export const api = {
  // Add firm endpoints
  firms: {
    create: (data: any) =>
      apiClient.post('/firms', data),
    
    current: () =>
      apiClient.get('/firms/current'),
    
    update: (data: any) =>
      apiClient.patch('/firms/current', data),
    
    subscription: () =>
      apiClient.get('/firms/subscription'),
  },
  
  // ... rest of your API methods
};
```

---

## Security Checklist

### Must-Have Security Measures

- [ ] **Every table has firm_id** (except firms table)
- [ ] **Foreign keys with CASCADE DELETE** (firm deleted = all data deleted)
- [ ] **firm_id extracted from JWT** (not from request params!)
- [ ] **All queries scoped by firm_id** (use default_scope or explicit WHERE)
- [ ] **Database-level RLS** (Row-Level Security in PostgreSQL)
- [ ] **Index on firm_id** (for performance)
- [ ] **Audit logging** (who accessed what from which firm)
- [ ] **Rate limiting per firm** (prevent one firm from DoS-ing others)
- [ ] **Automated tests for data isolation** (test that Firm A can't see Firm B's data)

### Testing Checklist

```ruby
# Critical tests to write:

# 1. User from Firm A cannot see Firm B's clients
# 2. User from Firm A cannot update Firm B's clients
# 3. User from Firm A cannot delete Firm B's clients
# 4. User from Firm A cannot access Firm B's licenses
# 5. User from Firm A cannot generate billing for Firm B
# 6. Admin from Firm A cannot create users in Firm B
# 7. Invalid firm_id in JWT is rejected
# 8. Missing firm_id in JWT is rejected
# 9. Firm B cannot access Firm A's sync integrations
# 10. All API endpoints enforce firm_id scoping
```

---

## Summary

### One Deployment, All Firms ✅

**How it works:**
1. One application deployed to Vercel + Render
2. Every table has `firm_id` column
3. JWT token contains `firm_id`
4. Every query filtered by `firm_id`
5. Database enforces isolation

**Benefits:**
- Cost-effective ($44/month for unlimited firms)
- Easy to maintain (one codebase)
- Easy to scale (just add more database resources)
- Standard SaaS architecture

**When to use separate deployments:**
- White-label customers ($5K+/month)
- Regulatory requirements (data residency)
- Extreme scale (1,000+ users at one firm)

### Next Steps

1. **Review multi-tenant schema** (add firm_id to all tables)
2. **Implement firm signup flow**
3. **Test data isolation thoroughly**
4. **Deploy and onboard first customer**
5. **Add second customer to verify isolation works**

---

**You're building a multi-tenant SaaS, not hosting separate instances!**

This is the standard, proven approach used by every successful SaaS company. It's secure, scalable, and cost-effective.

Questions? Need help implementing any part of this?
