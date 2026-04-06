# TravelSpace — Profile System

## 1. Overview

Every account has two layers:

| Layer | Description |
|-------|-------------|
| **Public Profile** | What others see |
| **Private Dashboard** | What the owner manages |

Three account types — Traveler, Supplier, Organization — share a common profile structure, then each adds role-specific pages.

---

## 2. Common structure (all types)

| Section | Description |
|---------|-------------|
| Profile Home | Public-facing identity page |
| About | Bio, preferences, description |
| Reviews | Received reviews + score |
| Media | Photos, videos, stories |
| Verification / Trust | Badges, trust score, verification level |
| Trips | Trip history / participation |
| Saved / Favorites | Saved content |
| Settings | Profile configuration |
| Payments | Wallet, transactions, methods |
| Notifications | Notification preferences |
| Security | Password, 2FA, sessions |

---

## 3. Access modes

Every profile supports five modes:

| Mode | Access |
|------|--------|
| **Public View** | Seen by anyone |
| **Owner View** | Seen only by the account owner |
| **Edit Mode** | Form-based editing |
| **Verification Mode** | Document submission and review |
| **Analytics Mode** | Performance and insights (Supplier/Org only) |

---

## 4. Profile logic rules

- `account_type` defines permissions
- `service_category` defines dashboard adaptation (Supplier)
- Public profile defines external perception
- Verification level defines trust display
- Reviews define ranking and credibility

---

## 5. Traveler Profile

### 5.1 Public Profile

**Profile Home** — visible to others

| Element | Detail |
|---------|--------|
| Identity | Profile photo, full name or display name, bio, location, languages |
| Travel style | Travel style tags, group travel preference |
| Social proof | Trust badge, total trips joined, review score |
| Activity | Joined communities, recent posts, public trip history (if enabled) |

**CTA buttons:** Message · Follow · Invite to Trip · Share Profile

---

**About**
- Bio
- Travel preferences
- Favorite destinations
- Preferred travel style
- Budget range
- Languages spoken
- Group travel preference

---

**Reviews**
- Reviews received from group trips
- Reviews from organizers
- Reviews from suppliers (if allowed)
- Average rating + breakdown

---

**Posts / Media**
- Trip photos and videos
- Shared memories
- Travel stories
- Community posts

---

**Trips** (public or visibility-controlled)
- Trips joined
- Trips created
- Open trips joined
- Group trips participated in

---

**Trust & Verification**

| Check | Badge |
|-------|-------|
| Email verified | — |
| Phone verified | — |
| Identity verified | Verified Traveler |
| High review score | Trusted Member |
| Group participation | Group Friendly |
| Fast response | Fast Responder |

---

### 5.2 Private Dashboard

**Dashboard Home** — owner view

Cards: Upcoming Trips · Recent Bookings · Open Trip Requests · Recommendations · Chats · Saved Items · Pending Reviews

Buttons: Create Trip · Join Open Trip · Open Trip Pilot · Manage Bookings

---

**My Bookings**

| Tab | Content |
|-----|---------|
| All Bookings | Full list |
| Stays | Stay reservations |
| Activities | Activity reservations |
| Tours | Tour reservations |
| Transport | Transport reservations |
| Concierge | Concierge bookings |

Each booking shows: title · date · status · payment · contact · review button

---

**My Trips**
- Created Trips
- Joined Trips
- Draft Trips
- Completed Trips

---

**My Open Trips**
- Open Trips Created
- Open Trips Joined
- Missing Components
- Suggested Matches

---

**Saved**
- Saved Stays · Activities · Tours · Trips · Deals · Suppliers

---

**Messages Shortcut**
- Recent conversations
- Negotiations
- Trip chats
- Group chats

---

**Wallet / Payments**
- Wallet Overview
- Transactions
- Refunds
- Payment Methods
- Billing History

---

**Reviews Given**
- Reviews Written
- Pending Reviews
- Draft Reviews

---

**Settings**
- Personal Information
- Travel Preferences
- Notifications
- Privacy
- Language
- Currency
- Connected Accounts

---

**Security**
- Password
- Two-Factor Authentication
- Login Activity
- Device Sessions

---

### 5.3 Traveler navigation (Profile tab)

```
Dashboard / Trips / Bookings / Saved / Reviews / Payments / Settings
```

---

### 5.4 Traveler edit pages

- Edit Basic Info
- Edit Bio
- Edit Travel Preferences
- Edit Languages
- Edit Privacy
- Edit Notification Settings
- Edit Payment Methods
- Edit Security

---

## 6. Supplier Profile

Applies to: activity providers, transport providers, stay providers, guides, tour providers, ticket suppliers, and other travel services. Account type stays **Supplier**; dashboard adapts to service category.

### 6.1 Public Profile

**Profile Home** — business-facing page

| Element | Detail |
|---------|--------|
| Identity | Brand logo, business name, category tags, short description |
| Location | City / service area |
| Social proof | Rating, total bookings, trust badge, verification level |
| Availability | Response time, featured listings, active deals |
| Content | Media gallery, policies, services summary |

**CTA buttons:** Message · View Listings · Book Now · Save · Share · Ask Trip Pilot · Add to Trip

---

**About**
- Business description
- Service categories
- Operating areas
- Languages
- Years of experience
- Service standards
- Cancellation policy
- Response time
- Availability policy

---

**Listings**

| Tab | Content |
|-----|---------|
| All Listings | Full catalog |
| Activities | Activity listings |
| Stays | Stay listings |
| Tours | Tour listings |
| Transport | Transport listings |
| Other Services | Miscellaneous |

Each card shows: title · price · duration · rating · availability · instant booking flag

---

**Reviews**

Rating breakdown dimensions:
- Punctuality
- Quality
- Communication
- Value
- Professionalism

Sources: customer reviews · organizer reviews · service-specific reviews

---

**Media**
- Photos · Videos · Certificates/permits (if public) · Stories / live updates

---

**Deals**
- Active Deals
- Seasonal Offers
- Last Minute Offers

---

**Trips Participation**
- Trips joined as supplier
- Open trips completed
- Collaborations with organizations
- Featured trip components

---

**Trust & Verification**

| Check | Badge |
|-------|-------|
| Email + phone | — |
| Identity verified | Verified Supplier |
| Business verified | Licensed Provider |
| Review score ≥ 4.8, 50+ reviews | Top Rated |
| Avg response < 1h | Fast Response |
| High trust score | Trusted Partner |

Displayed: trust score · response score · completion rate

---

### 6.2 Private Dashboard

**Dashboard Home**

Widgets: Revenue · Upcoming Bookings · Booking Requests · Open Opportunities · Matching Requests · Listing Health · Profile Score · Trip Pilot Suggestions

Buttons: Add Listing · Create Trip · Answer Request · Open Trip Pilot · View Analytics

---

**Listings Management**
- All Listings
- Create Listing
- Edit Listing
- Availability Calendar
- Pricing
- Media Management
- Listing Status
- Draft Listings

---

**Requests**
- Matching Requests
- New Requests
- Open Trip Opportunities
- Group Requests
- Sent Proposals
- Negotiations

---

**Orders / Bookings**
- All Orders
- Upcoming Services
- Completed Orders
- Canceled Orders
- Refund Cases

---

**Trips**
- Created Trips
- Participating Trips
- Published Trips
- Draft Trips
- Trip Templates

---

**Open Trips**
- Open Trips Matching Me
- Open Trips I Joined
- Open Trips I Created
- Completion Suggestions

---

**Analytics**
- Revenue Analytics
- Booking Analytics
- Conversion
- Demand Trends
- Listing Performance
- Reviews Analysis

---

**Team** *(optional — for multi-staff suppliers)*
- Staff Members
- Roles
- Access Permissions

---

**Wallet / Payouts**
- Wallet Overview
- Transactions
- Payouts
- Withdrawal Methods
- Invoices
- Taxes / Billing Data

---

**Verification Center**
- Verification Status
- Upload Documents
- Identity Verification
- Business Verification
- License Verification
- Insurance Upload
- Review Status

---

**Settings**
- Business Information
- Contact Information
- Service Preferences
- Notifications
- Booking Rules
- Cancellation Rules
- Privacy
- Language
- Currency

---

**Security**
- Password
- Two-Factor Authentication
- Login Sessions
- Device Activity

---

### 6.3 Supplier navigation (Profile tab)

```
Dashboard / Listings / Requests / Orders / Analytics / Wallet / Verification / Settings
```

---

### 6.4 Supplier edit pages

- Edit Business Info
- Edit Service Categories
- Edit Description
- Edit Service Area
- Edit Listings
- Edit Availability
- Edit Pricing
- Edit Booking Rules
- Edit Media
- Edit Team
- Edit Notification Settings
- Edit Payment / Payouts
- Edit Security

---

## 7. Organization Profile

Applies to: travel agencies, tour operators, trip organizers, experience organizers, destination organizers.

### 7.1 Public Profile

**Profile Home** — public-facing page

| Element | Detail |
|---------|--------|
| Identity | Organization logo, name, category, verified badge |
| Social proof | Rating, trips completed, trust score |
| Description | Short description, destinations covered, specialties, service model |
| Content | Featured trips, supplier partners (if visible), reviews |

**CTA buttons:** Message · View Trips · Contact Organizer · Save · Share

---

**About**
- Full company description
- Mission
- Destinations served
- Specialties
- Languages
- Business / legal info
- Support model
- Cancellation standards
- Coordination model

---

**Trips**

| Tab | Content |
|-----|---------|
| Active Trips | Currently running |
| Featured Trips | Highlighted |
| Group Trips | Multi-participant |
| Premium Trips | Premium tier |
| Completed Trips | Past trips |
| Open Trips Managed | Open to complete |

---

**Partners / Network** *(public or semi-public)*
- Key supplier partners
- Trust level per partner
- Categories of collaborators
- Collaboration badges

---

**Reviews**
- Global rating
- Reviews by trip
- Reviews by coordination quality
- Reviews by communication
- Supplier collaboration feedback (if visible)

---

**Media**
- Photos · Promo videos · Trip videos · Testimonials · Trip stories

---

**Trust & Verification**

| Check | Badge |
|-------|-------|
| Business verified | Verified Organization |
| License verified | — |
| High trust score | Trusted Organizer |
| Premium verification | Premium Partner |
| Coordination reviews | Top Coordination |
| Group specialization | Group Specialist |

Displayed: years active · trust score · premium badges

---

### 7.2 Private Dashboard

**Dashboard Home**

Widgets: Active Trips · Open Trip Issues · Revenue · Supplier Activity · Team Tasks · Approvals Needed · Trip Pilot Organization Suggestions

Buttons: Build New Trip · Invite Supplier · Open Requests · Manage Team · View Revenue

---

**Trip Builder**
- Build Trip
- Add Components
- Select Suppliers
- Define Pricing
- Define Commission Split
- Set Capacity
- Publish Trip
- Save as Template

---

**Trips Management**
- All Trips
- Active Trips
- Draft Trips
- Scheduled Trips
- Completed Trips
- Canceled Trips
- Open Trips Managed

---

**Requests**
- Client Requests
- Matching Requests
- Group Requests
- Open Trip Requests
- Pending Approvals
- Negotiations

---

**Partner Network**
- All Partners
- Invited Partners
- Partner Requests
- Supplier Performance
- Trusted Partners
- Partner Categories

---

**Team Management**

| Role | Access level |
|------|-------------|
| Owner | Full access including billing and permissions |
| Admin | Full access except billing |
| Operations | Trips, suppliers, requests |
| Sales | Requests, proposals, client comms |
| Trip Manager | Trip builder, components, scheduling |
| Finance | Wallet, payouts, invoices |
| Support | Requests, disputes, client chats |

Pages: Team Members · Roles · Permissions · Invitations · Department Access

---

**Open Trips**
- Open Trips I Created
- Open Trips Missing Services
- Open Trips Missing Travelers
- Open Trips in Negotiation
- AI Completion Suggestions

---

**Analytics**
- Revenue
- Trip Performance
- Supplier Performance
- Group Fill Rate
- Customer Satisfaction
- Cancellation Analysis
- Demand Analysis

---

**Wallet / Finance**
- Wallet Overview
- Transactions
- Split Payments
- Payouts
- Invoices
- Billing
- Tax Documents

---

**Verification Center**
- Verification Status
- Upload Legal Documents
- Business Registration
- Licenses
- Insurance
- Tax Information
- Compliance Review

---

**Settings**
- Business Profile
- Brand Settings
- Booking Rules
- Commission Rules
- Team Permissions
- Notification Settings
- Privacy
- API / Integrations *(future)*

---

**Security**
- Password
- Two-Factor Authentication
- Access Logs
- Team Session Logs
- Risk Alerts

---

### 7.3 Organization navigation (Profile tab)

```
Dashboard / Trips / Partners / Team / Analytics / Finance / Verification / Settings
```

---

### 7.4 Organization edit pages

- Edit Business Info
- Edit Brand Profile
- Edit Description
- Edit Destinations
- Edit Team
- Edit Permissions
- Edit Booking & Pricing Rules
- Edit Commission Logic
- Edit Partner Visibility
- Edit Media
- Edit Payment Rules
- Edit Notifications
- Edit Security

---

## 8. Profile headers by type

| Element | Traveler | Supplier | Organization |
|---------|----------|----------|--------------|
| Image | Avatar | Logo / avatar | Brand logo |
| Name | Full name or display name | Business name | Organization name |
| Tags | Travel style tags | Category tags | Destinations |
| Badge | Trust badge | Verified badge | Verified badge |
| Stats | Trips joined | Bookings completed, rating | Trips completed, partner count |
| Location | Location | Service area | — |

---

## 9. Primary CTA buttons by type

| Traveler | Supplier | Organization |
|----------|----------|--------------|
| Message | Book Now | View Trips |
| Follow | Message | Contact Organizer |
| Invite to Trip | View Listings | Join Trip |
| — | Add to Trip | Message |

---

## 10. Shared profile components (reusable blocks)

| Component | Used on |
|-----------|---------|
| Profile header | All types |
| Stats bar | All types |
| Trust badge strip | All types |
| Tabs navigation | All types |
| Listings / trips cards | Supplier, Organization |
| Reviews block | All types |
| Media grid | All types |
| CTA buttons | All types |
| Contact card | Supplier, Organization |
| Map / service area block | Supplier, Organization |

---

## 11. Full page map

### Traveler

**Public:** Home · About · Reviews · Media · Trips · Trust

**Private:** Dashboard · Bookings · Trips · Open Trips · Saved · Payments · Settings · Security

---

### Supplier

**Public:** Home · About · Listings · Reviews · Media · Deals · Trust

**Private:** Dashboard · Listings · Requests · Orders · Trips · Open Trips · Analytics · Wallet · Verification · Settings · Security

---

### Organization

**Public:** Home · About · Trips · Partners · Reviews · Media · Trust

**Private:** Dashboard · Trip Builder · Trips · Requests · Partner Network · Team · Open Trips · Analytics · Finance · Verification · Settings · Security

---

## 12. Database — profile-related tables

### profiles (extended)

```sql
ALTER TABLE profiles ADD COLUMN IF NOT EXISTS
    travel_style        VARCHAR(50)[],          -- ['solo','group','adventure','luxury']
    public_trip_history BOOLEAN DEFAULT TRUE,
    follow_count        INT DEFAULT 0,
    following_count     INT DEFAULT 0;
```

### supplier_service_categories

```sql
CREATE TABLE supplier_service_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id) ON DELETE CASCADE,
    category        ENUM('stay','activity','tour','transport','guide','ticket','other') NOT NULL,
    is_primary      BOOLEAN DEFAULT FALSE,
    UNIQUE(supplier_id, category)
);
```

### profile_follows

```sql
CREATE TABLE profile_follows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    follower_id     UUID NOT NULL REFERENCES users(id),
    following_id    UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(follower_id, following_id),
    CHECK (follower_id <> following_id)
);
```

### organization_roles

```sql
CREATE TABLE organization_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,           -- 'owner','admin','operations','sales','trip_manager','finance','support'
    permissions     JSONB NOT NULL DEFAULT '{}',
    is_system_role  BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(organization_id, name)
);
```

### supplier_dashboard_config

```sql
-- Stores which dashboard template a supplier uses based on primary service
CREATE TABLE supplier_dashboard_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id) UNIQUE,
    dashboard_type  ENUM('stay','activity','transport','tour','generic') DEFAULT 'generic',
    widget_config   JSONB DEFAULT '{}',   -- ordered widgets + visibility
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 13. API — profile endpoints

### Public profiles
```
GET    /api/v1/profiles/:userId                     # public profile (any type)
GET    /api/v1/profiles/:userId/reviews
GET    /api/v1/profiles/:userId/media
GET    /api/v1/profiles/:userId/trips
GET    /api/v1/profiles/:userId/listings            # supplier only
GET    /api/v1/profiles/:userId/trust
```

### Private profile (owner only)
```
GET    /api/v1/me/dashboard
PUT    /api/v1/me/profile
PUT    /api/v1/me/settings
PUT    /api/v1/me/travel-preferences               # traveler
PUT    /api/v1/me/business-info                    # supplier / org
GET    /api/v1/me/bookings
GET    /api/v1/me/trips
GET    /api/v1/me/open-trips
GET    /api/v1/me/saved
GET    /api/v1/me/reviews/given
GET    /api/v1/me/wallet
```

### Supplier-specific
```
GET    /api/v1/me/listings
GET    /api/v1/me/requests
GET    /api/v1/me/orders
GET    /api/v1/me/analytics
GET    /api/v1/me/verification
POST   /api/v1/me/verification/documents
```

### Organization-specific
```
GET    /api/v1/me/organization/trips
GET    /api/v1/me/organization/team
POST   /api/v1/me/organization/team/invite
PUT    /api/v1/me/organization/team/:memberId/role
GET    /api/v1/me/organization/partners
GET    /api/v1/me/organization/analytics
GET    /api/v1/me/organization/finance
```

### Follows
```
POST   /api/v1/profiles/:userId/follow
DELETE /api/v1/profiles/:userId/follow
GET    /api/v1/me/followers
GET    /api/v1/me/following
```
