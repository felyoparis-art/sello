# TravelSpace — Architecture technique

## 1. Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENTS                                   │
│    Mobile App (iOS/Android)   │   Web App (React/Next.js)        │
└────────────────────┬────────────────────────────────────────────┘
                     │ HTTPS / WebSocket
┌────────────────────▼────────────────────────────────────────────┐
│                    API GATEWAY                                   │
│         Rate limiting · Auth · Routing · Load balancing          │
└────────────────────┬────────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────────┐
│                  MICROSERVICES                                   │
│  Auth · User · Listing · Trip · Booking · Payment · Chat · AI   │
│  Review · Notification · Search · Matching · Media · LiveMap    │
└────────────────────┬────────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────────┐
│                    DATA LAYER                                    │
│  PostgreSQL (primary) · Redis (cache/sessions) · Elasticsearch  │
│  S3 (media) · Kafka (events) · PostGIS (geo)                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Stack technologique

### Front-end

| Composant | Technologie |
|-----------|-------------|
| Mobile App | React Native (iOS + Android) |
| Web App | Next.js (React) |
| State Management | Zustand + React Query |
| Maps | Mapbox GL JS / React Native Maps |
| Real-time | Socket.io client |
| Design System | Custom (tokens partagés mobile/web) |
| Payments UI | Stripe Elements |

### Back-end

| Composant | Technologie |
|-----------|-------------|
| API Gateway | Kong ou AWS API Gateway |
| Services | Node.js (Express/Fastify) ou Go pour les services critiques |
| Real-time | Socket.io ou WebSockets natifs |
| Auth | JWT + Refresh Tokens, OAuth2 (Google, Apple, Facebook) |
| File uploads | Multipart → S3 |
| Email | SendGrid |
| SMS | Twilio |
| Push | Firebase Cloud Messaging |

### Infrastructure

| Composant | Technologie |
|-----------|-------------|
| Base de données principale | PostgreSQL 15+ avec PostGIS |
| Cache / Sessions | Redis 7 |
| Recherche full-text | Elasticsearch 8 |
| Message queue | Apache Kafka |
| Object storage | AWS S3 / Cloudflare R2 |
| CDN | Cloudflare |
| Déploiement | Docker + Kubernetes (EKS ou GKE) |
| CI/CD | GitHub Actions |
| Monitoring | Prometheus + Grafana + Sentry |

### IA

| Composant | Technologie |
|-----------|-------------|
| LLM principal | Claude API (Anthropic) |
| Voice-to-text | Whisper (OpenAI) ou Google Speech-to-Text |
| Matching/Recommandations | Modèle custom (embeddings + recherche vectorielle) |
| Vecteur store | pgvector (PostgreSQL extension) ou Pinecone |

---

## 3. Base de données — Schéma complet

### 3.1 users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) UNIQUE NOT NULL,
    phone           VARCHAR(50),
    password_hash   VARCHAR(255),
    account_type    ENUM('client', 'supplier', 'organization') NOT NULL DEFAULT 'client',
    status          ENUM('active', 'suspended', 'pending_verification', 'deleted') DEFAULT 'active',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    deleted_at      TIMESTAMP WITH TIME ZONE
);
```

### 3.2 profiles

```sql
CREATE TABLE profiles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    first_name      VARCHAR(100),
    last_name       VARCHAR(100),
    display_name    VARCHAR(150),
    avatar_url      VARCHAR(500),
    bio             TEXT,
    location        VARCHAR(200),
    languages       VARCHAR(10)[] DEFAULT '{}',  -- ['fr', 'en', 'ar']
    currency        VARCHAR(10) DEFAULT 'EUR',
    travel_prefs    JSONB DEFAULT '{}',  -- {budget_range, activity_types, destinations}
    trust_score     DECIMAL(5,2) DEFAULT 50.00,
    is_verified     BOOLEAN DEFAULT FALSE,
    verification_level ENUM('none','basic','identity','business','premium') DEFAULT 'none',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.3 suppliers

```sql
CREATE TABLE suppliers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    business_name   VARCHAR(200),
    business_type   ENUM('individual','company') DEFAULT 'individual',
    description     TEXT,
    website_url     VARCHAR(500),
    license_number  VARCHAR(100),
    service_types   VARCHAR(50)[] DEFAULT '{}',  -- ['stay','activity','transport','tour']
    operating_zones JSONB DEFAULT '[]',  -- [{country, region, city}]
    response_time_avg INT,  -- minutes
    completion_rate DECIMAL(5,2) DEFAULT 100.00,
    cancellation_rate DECIMAL(5,2) DEFAULT 0.00,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.4 organizations

```sql
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name            VARCHAR(200) NOT NULL,
    description     TEXT,
    logo_url        VARCHAR(500),
    website_url     VARCHAR(500),
    registration_number VARCHAR(100),
    country         VARCHAR(100),
    commission_rules JSONB DEFAULT '{}',  -- {platform_rate, team_rates}
    is_verified     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.5 organization_members

```sql
CREATE TABLE organization_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            ENUM('owner','admin','manager','member') NOT NULL DEFAULT 'member',
    permissions     JSONB DEFAULT '{}',  -- granular permissions
    joined_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(organization_id, user_id)
);
```

### 3.6 listings

```sql
CREATE TABLE listings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id) ON DELETE CASCADE,
    type            ENUM('stay','activity','tour','transport') NOT NULL,
    title           VARCHAR(300) NOT NULL,
    description     TEXT,
    category        VARCHAR(100),  -- 'hotel', 'adventure', 'day_trip', 'airport_transfer'
    location        VARCHAR(200),
    lat             DECIMAL(10,8),
    lng             DECIMAL(11,8),
    geo             GEOGRAPHY(POINT, 4326),  -- PostGIS
    price_base      DECIMAL(10,2),
    price_currency  VARCHAR(10) DEFAULT 'EUR',
    price_type      ENUM('per_person','per_group','per_night','per_day') DEFAULT 'per_person',
    capacity_max    INT,
    duration_hours  DECIMAL(5,2),
    languages       VARCHAR(10)[] DEFAULT '{}',
    amenities       JSONB DEFAULT '[]',
    includes        JSONB DEFAULT '[]',  -- transport, breakfast, guide, etc.
    cancellation_policy ENUM('flexible','moderate','strict') DEFAULT 'moderate',
    instant_booking BOOLEAN DEFAULT FALSE,
    is_verified     BOOLEAN DEFAULT FALSE,
    status          ENUM('draft','published','paused','archived') DEFAULT 'draft',
    rating_avg      DECIMAL(3,2) DEFAULT 0,
    review_count    INT DEFAULT 0,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_listings_geo ON listings USING GIST(geo);
CREATE INDEX idx_listings_type ON listings(type);
CREATE INDEX idx_listings_status ON listings(status);
```

### 3.7 listing_media

```sql
CREATE TABLE listing_media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES listings(id) ON DELETE CASCADE,
    url             VARCHAR(500) NOT NULL,
    type            ENUM('image','video') DEFAULT 'image',
    sort_order      INT DEFAULT 0,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.8 listing_availability

```sql
CREATE TABLE listing_availability (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES listings(id) ON DELETE CASCADE,
    date            DATE NOT NULL,
    slots_total     INT,
    slots_available INT,
    price_override  DECIMAL(10,2),  -- NULL = use base price
    is_blocked      BOOLEAN DEFAULT FALSE,
    UNIQUE(listing_id, date)
);
```

### 3.9 trips

```sql
CREATE TABLE trips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id      UUID NOT NULL REFERENCES users(id),
    organization_id UUID REFERENCES organizations(id),
    title           VARCHAR(300) NOT NULL,
    description     TEXT,
    destination     VARCHAR(200),
    start_date      DATE,
    end_date        DATE,
    duration_days   INT GENERATED ALWAYS AS (end_date - start_date + 1) STORED,
    trip_type       ENUM('individual','group') DEFAULT 'individual',
    visibility      ENUM('public','private','invite_only') DEFAULT 'public',
    status          ENUM('draft','published','open','confirmed','ongoing','completed','cancelled') DEFAULT 'draft',
    capacity_max    INT,
    participants_count INT DEFAULT 0,
    budget_total    DECIMAL(10,2),
    budget_currency VARCHAR(10) DEFAULT 'EUR',
    price_per_person DECIMAL(10,2),
    includes        JSONB DEFAULT '{}',  -- {transport, stay, activity, guide}
    join_rules      JSONB DEFAULT '{}',  -- {auto_accept, questions_required}
    rating_avg      DECIMAL(3,2) DEFAULT 0,
    review_count    INT DEFAULT 0,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.10 trip_components

```sql
CREATE TABLE trip_components (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id         UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    listing_id      UUID REFERENCES listings(id),
    component_type  ENUM('stay','activity','tour','transport','guide','custom') NOT NULL,
    title           VARCHAR(300),
    description     TEXT,
    day_number      INT,
    start_time      TIME,
    end_time        TIME,
    price           DECIMAL(10,2),
    status          ENUM('pending','confirmed','cancelled') DEFAULT 'pending',
    supplier_id     UUID REFERENCES suppliers(id),
    sort_order      INT DEFAULT 0,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.11 open_trips

```sql
CREATE TABLE open_trips (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id         UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    missing_types   VARCHAR(50)[] DEFAULT '{}',  -- ['activity','transport','stay','guide','travelers']
    status          ENUM('open','partially_filled','complete','expired','cancelled') DEFAULT 'open',
    expires_at      TIMESTAMP WITH TIME ZONE,
    auto_publish    BOOLEAN DEFAULT FALSE,  -- publish as trip once complete
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.12 open_trip_requests

```sql
CREATE TABLE open_trip_requests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    open_trip_id    UUID NOT NULL REFERENCES open_trips(id) ON DELETE CASCADE,
    request_type    ENUM('join_as_traveler','submit_service') NOT NULL,
    user_id         UUID NOT NULL REFERENCES users(id),
    supplier_id     UUID REFERENCES suppliers(id),
    component_type  VARCHAR(50),  -- which missing type this covers
    message         TEXT,
    offer_details   JSONB DEFAULT '{}',  -- {price, description, conditions}
    status          ENUM('pending','accepted','rejected','withdrawn') DEFAULT 'pending',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.13 trip_participants

```sql
CREATE TABLE trip_participants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trip_id         UUID NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            ENUM('creator','co_organizer','participant','supplier') NOT NULL DEFAULT 'participant',
    status          ENUM('invited','pending','confirmed','declined','removed') DEFAULT 'pending',
    joined_at       TIMESTAMP WITH TIME ZONE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(trip_id, user_id)
);
```

### 3.14 bookings

```sql
CREATE TABLE bookings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    listing_id      UUID REFERENCES listings(id),
    trip_id         UUID REFERENCES trips(id),
    trip_component_id UUID REFERENCES trip_components(id),
    booking_type    ENUM('stay','activity','tour','transport','concierge') NOT NULL,
    start_date      DATE,
    end_date        DATE,
    guests_count    INT DEFAULT 1,
    unit_price      DECIMAL(10,2),
    total_price     DECIMAL(10,2),
    currency        VARCHAR(10) DEFAULT 'EUR',
    status          ENUM('pending','confirmed','ongoing','completed','cancelled','disputed') DEFAULT 'pending',
    cancellation_policy ENUM('flexible','moderate','strict'),
    notes           TEXT,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.15 payments

```sql
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id      UUID REFERENCES bookings(id),
    trip_id         UUID REFERENCES trips(id),
    payer_id        UUID NOT NULL REFERENCES users(id),
    amount          DECIMAL(10,2) NOT NULL,
    currency        VARCHAR(10) DEFAULT 'EUR',
    method          ENUM('card','apple_pay','google_pay','paypal','wallet','bank_transfer') NOT NULL,
    status          ENUM('pending','processing','held','released','refunded','failed') DEFAULT 'pending',
    stripe_payment_id VARCHAR(200),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.16 payment_splits

```sql
CREATE TABLE payment_splits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    payment_id      UUID NOT NULL REFERENCES payments(id) ON DELETE CASCADE,
    recipient_id    UUID NOT NULL REFERENCES users(id),  -- supplier or platform
    recipient_type  ENUM('supplier','platform') NOT NULL,
    amount          DECIMAL(10,2) NOT NULL,
    percentage      DECIMAL(5,2),
    status          ENUM('pending','released','paid_out') DEFAULT 'pending',
    released_at     TIMESTAMP WITH TIME ZONE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.17 wallets

```sql
CREATE TABLE wallets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) UNIQUE,
    balance         DECIMAL(10,2) DEFAULT 0.00,
    held_amount     DECIMAL(10,2) DEFAULT 0.00,  -- en escrow
    currency        VARCHAR(10) DEFAULT 'EUR',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.18 wallet_transactions

```sql
CREATE TABLE wallet_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id       UUID NOT NULL REFERENCES wallets(id),
    type            ENUM('credit','debit','hold','release','payout','refund') NOT NULL,
    amount          DECIMAL(10,2) NOT NULL,
    balance_after   DECIMAL(10,2) NOT NULL,
    reference_type  VARCHAR(50),  -- 'booking', 'payment', 'payout'
    reference_id    UUID,
    description     TEXT,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.19 reviews

```sql
CREATE TABLE reviews (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reviewer_id     UUID NOT NULL REFERENCES users(id),
    target_type     ENUM('trip','listing','supplier','organization') NOT NULL,
    target_id       UUID NOT NULL,
    booking_id      UUID REFERENCES bookings(id),
    trip_id         UUID REFERENCES trips(id),
    rating          DECIMAL(3,2) NOT NULL CHECK (rating >= 1 AND rating <= 5),
    dimensions      JSONB DEFAULT '{}',  -- {cleanliness: 4.5, comfort: 5, ...}
    comment         TEXT,
    response        TEXT,  -- réponse du supplier
    response_at     TIMESTAMP WITH TIME ZONE,
    is_published    BOOLEAN DEFAULT TRUE,
    is_flagged      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_reviews_target ON reviews(target_type, target_id);
```

### 3.20 trust_scores

```sql
CREATE TABLE trust_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) UNIQUE,
    score           DECIMAL(5,2) DEFAULT 50.00 CHECK (score >= 0 AND score <= 100),
    review_score    DECIMAL(5,2) DEFAULT 0,
    cancellation_penalty DECIMAL(5,2) DEFAULT 0,
    complaint_penalty DECIMAL(5,2) DEFAULT 0,
    response_speed_bonus DECIMAL(5,2) DEFAULT 0,
    completion_bonus DECIMAL(5,2) DEFAULT 0,
    verification_bonus DECIMAL(5,2) DEFAULT 0,
    badges          VARCHAR(50)[] DEFAULT '{}',
    last_computed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.21 chats

```sql
CREATE TABLE chats (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type            ENUM('individual','group','trip','negotiation','supplier_supplier','concierge','support') NOT NULL,
    reference_type  VARCHAR(50),  -- 'trip', 'open_trip_request', 'booking'
    reference_id    UUID,
    title           VARCHAR(200),
    last_message_at TIMESTAMP WITH TIME ZONE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.22 chat_participants

```sql
CREATE TABLE chat_participants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_id         UUID NOT NULL REFERENCES chats(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            ENUM('member','admin') DEFAULT 'member',
    joined_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    last_read_at    TIMESTAMP WITH TIME ZONE,
    UNIQUE(chat_id, user_id)
);
```

### 3.23 messages

```sql
CREATE TABLE messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    chat_id         UUID NOT NULL REFERENCES chats(id) ON DELETE CASCADE,
    sender_id       UUID NOT NULL REFERENCES users(id),
    type            ENUM('text','audio','image','document','location','offer_card','payment_link','system') DEFAULT 'text',
    content         TEXT,
    metadata        JSONB DEFAULT '{}',  -- for offer_card, payment_link, location data
    is_deleted      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_messages_chat ON messages(chat_id, created_at DESC);
```

### 3.24 posts (Community Feed)

```sql
CREATE TABLE posts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    author_id       UUID NOT NULL REFERENCES users(id),
    group_id        UUID REFERENCES groups(id),
    type            ENUM('post','story','travel_update','supplier_update') DEFAULT 'post',
    content         TEXT,
    media           JSONB DEFAULT '[]',  -- [{url, type}]
    location        VARCHAR(200),
    geo             GEOGRAPHY(POINT, 4326),
    trip_id         UUID REFERENCES trips(id),
    likes_count     INT DEFAULT 0,
    comments_count  INT DEFAULT 0,
    status          ENUM('published','archived','flagged') DEFAULT 'published',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.25 groups

```sql
CREATE TABLE groups (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id      UUID NOT NULL REFERENCES users(id),
    name            VARCHAR(200) NOT NULL,
    description     TEXT,
    type            ENUM('destination','interest','planning','other') DEFAULT 'interest',
    visibility      ENUM('public','private') DEFAULT 'public',
    cover_url       VARCHAR(500),
    member_count    INT DEFAULT 1,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.26 group_members

```sql
CREATE TABLE group_members (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    group_id        UUID NOT NULL REFERENCES groups(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            ENUM('admin','moderator','member') DEFAULT 'member',
    status          ENUM('active','banned') DEFAULT 'active',
    joined_at       TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(group_id, user_id)
);
```

### 3.27 recommendations

```sql
CREATE TABLE recommendations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    author_id       UUID NOT NULL REFERENCES users(id),
    category        ENUM('restaurant','cafe','beach','hidden_gem','nightlife','shopping','family_spot','local_spot') NOT NULL,
    name            VARCHAR(300) NOT NULL,
    description     TEXT,
    location        VARCHAR(200),
    lat             DECIMAL(10,8),
    lng             DECIMAL(11,8),
    geo             GEOGRAPHY(POINT, 4326),
    rating_avg      DECIMAL(3,2) DEFAULT 0,
    review_count    INT DEFAULT 0,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_recommendations_geo ON recommendations USING GIST(geo);
```

### 3.28 events

```sql
CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id      UUID NOT NULL REFERENCES users(id),
    group_id        UUID REFERENCES groups(id),
    title           VARCHAR(300) NOT NULL,
    description     TEXT,
    location        VARCHAR(200),
    geo             GEOGRAPHY(POINT, 4326),
    start_at        TIMESTAMP WITH TIME ZONE NOT NULL,
    end_at          TIMESTAMP WITH TIME ZONE,
    capacity        INT,
    participants_count INT DEFAULT 0,
    status          ENUM('upcoming','ongoing','past','cancelled') DEFAULT 'upcoming',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.29 live_locations

```sql
CREATE TABLE live_locations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    geo             GEOGRAPHY(POINT, 4326) NOT NULL,
    accuracy        DECIMAL(8,2),
    trip_id         UUID REFERENCES trips(id),
    status_text     VARCHAR(200),
    is_visible      BOOLEAN DEFAULT TRUE,
    expires_at      TIMESTAMP WITH TIME ZONE,
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_live_locations_geo ON live_locations USING GIST(geo);
```

### 3.30 notifications

```sql
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    type            VARCHAR(100) NOT NULL,  -- 'new_booking', 'new_message', etc.
    title           VARCHAR(300),
    body            TEXT,
    data            JSONB DEFAULT '{}',
    is_read         BOOLEAN DEFAULT FALSE,
    channels        VARCHAR(20)[] DEFAULT '{"push"}',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_notifications_user ON notifications(user_id, is_read, created_at DESC);
```

### 3.31 verification_documents

```sql
CREATE TABLE verification_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    type            ENUM('id_card','passport','business_registration','license','insurance','other') NOT NULL,
    file_url        VARCHAR(500) NOT NULL,
    status          ENUM('pending','approved','rejected') DEFAULT 'pending',
    reviewed_by     UUID REFERENCES users(id),  -- admin
    review_notes    TEXT,
    reviewed_at     TIMESTAMP WITH TIME ZONE,
    expires_at      DATE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.32 deals

```sql
CREATE TABLE deals (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id),
    listing_id      UUID REFERENCES listings(id),
    type            ENUM('last_minute','flash','seasonal','promotion','group','premium') NOT NULL,
    title           VARCHAR(300) NOT NULL,
    description     TEXT,
    discount_type   ENUM('percentage','fixed') NOT NULL,
    discount_value  DECIMAL(10,2) NOT NULL,
    original_price  DECIMAL(10,2),
    deal_price      DECIMAL(10,2),
    capacity        INT,
    claimed_count   INT DEFAULT 0,
    min_participants INT,  -- for group deals
    starts_at       TIMESTAMP WITH TIME ZONE NOT NULL,
    expires_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    status          ENUM('active','expired','sold_out','cancelled') DEFAULT 'active',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.33 disputes

```sql
CREATE TABLE disputes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    booking_id      UUID REFERENCES bookings(id),
    trip_id         UUID REFERENCES trips(id),
    claimant_id     UUID NOT NULL REFERENCES users(id),
    respondent_id   UUID REFERENCES users(id),
    type            ENUM('service_not_delivered','quality_issue','payment_issue','fraud','other') NOT NULL,
    description     TEXT NOT NULL,
    evidence        JSONB DEFAULT '[]',  -- [{url, type, description}]
    status          ENUM('open','in_review','resolved','closed') DEFAULT 'open',
    resolution      ENUM('refund_full','refund_partial','no_refund','other'),
    resolution_notes TEXT,
    admin_id        UUID REFERENCES users(id),
    resolved_at     TIMESTAMP WITH TIME ZONE,
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 3.34 ai_sessions (Trip Pilot)

```sql
CREATE TABLE ai_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    mode            ENUM('traveler','supplier','organization') NOT NULL DEFAULT 'traveler',
    title           VARCHAR(300),
    messages        JSONB DEFAULT '[]',  -- conversation history
    context         JSONB DEFAULT '{}',  -- extracted intent, preferences
    result          JSONB DEFAULT '{}',  -- generated plan, suggestions
    trip_id         UUID REFERENCES trips(id),
    status          ENUM('active','saved','archived') DEFAULT 'active',
    created_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at      TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

---

## 4. Microservices — Description

### Auth Service
- Endpoints : `/register`, `/login`, `/refresh`, `/logout`, `/oauth/{provider}`
- Génère et valide JWT + Refresh Tokens
- Gère OAuth2 (Google, Apple, Facebook)
- Rate limiting sur les tentatives de connexion (Redis)

### User Service
- CRUD users, profiles
- Gestion des préférences et settings
- Export et suppression RGPD

### Supplier Service
- CRUD suppliers, listings, availability calendars
- Dashboard Supplier : stats, bookings, wallet

### Organization Service
- CRUD organizations, members, permissions
- Dashboard Organisation : trip builder, team, revenue

### Listing Service
- Index et recherche des listings (Elasticsearch)
- Gestion des médias (S3)
- Prix dynamiques et disponibilités

### Trip Service
- CRUD trips, components, participants
- Logique Open Trip : transitions d'état, matching
- Trip Pilot intégration pour assemblage

### Booking Service
- Création et gestion des bookings
- Logique de confirmation et annulation
- Déclenchement des notifications et paiements

### Payment Service
- Intégration Stripe (PaymentIntent, escrow)
- Logique de split automatique
- Wallet management
- Payouts vers comptes bancaires

### Review Service
- CRUD reviews
- Calcul et mise à jour des scores agrégés (rating_avg)
- Déclenchement du recalcul du Trust Score

### Trust Score Service
- Calcul périodique du Trust Score (cron + événements)
- Attribution et révocation des badges
- Historique des scores

### Matching Service
- Algorithme de matching (voir section dédiée)
- Recommandations personnalisées
- Open Trip → Suppliers matching

### Messaging Service (Chat)
- WebSocket server pour les messages temps réel
- Persistance des messages (PostgreSQL)
- Gestion des statuts "vu" et des notifications

### Notification Service
- Orchestrateur des notifications (push, email, SMS)
- Gestion des préférences utilisateur
- Templates de messages

### Search Service
- Elasticsearch : index des listings, trips, suppliers, groups
- Search globale
- Filtres avancés, geo-search

### Live Map Service
- Gestion des live_locations en temps réel (Redis + WebSocket)
- Requêtes géospatiales (PostGIS)
- Expiration automatique des locations

### AI Orchestration Service (Trip Pilot)
- Interface avec le LLM (Claude API)
- Gestion des sessions et du contexte
- Orchestration des appels aux autres services (Search, Matching, Trip)
- Voice-to-text preprocessing

### Media Service
- Upload vers S3
- Génération de thumbnails (images, vidéos)
- CDN URL generation

### Analytics Service
- Agrégation des métriques (bookings, revenue, views)
- Dashboards Supplier et Organisation
- Données pour l'Admin Panel

### Verification Service
- Gestion des documents de vérification
- Interface avec les services tiers de vérification d'identité (ex: Stripe Identity)
- Mise à jour du niveau de vérification

### Admin Moderation Service
- Back-office admin
- Modération des contenus flaggés
- Gestion des disputes
- Monitoring de la Live Map

---

## 5. Algorithme de matching

### Objectif

Faire correspondre :
1. Client ↔ offre existante (Search)
2. Client ↔ supplier compatible
3. Supplier ↔ demande Open Trip
4. Open Trip ↔ participants potentiels
5. Supplier ↔ Supplier collaboratif

### Variables d'entrée

```
destination         : string (city, region, country)
start_date          : date
end_date            : date
duration            : int (days)
budget_min          : decimal
budget_max          : decimal
activity_types      : string[]
transport_needed    : boolean
stay_needed         : boolean
group_size          : int
language_preference : string[]
verified_only       : boolean
availability        : date range
```

### Score de match (0-100)

```
match_score =
    destination_match   * 30   # exact city = 30, same region = 20, same country = 10
  + date_availability   * 25   # fully available = 25, partial = 10
  + budget_fit          * 20   # within budget = 20, within +20% = 10
  + trust_score_weight  * 15   # trust_score / 100 * 15
  + feature_match       * 10   # languages, includes, group_size compatibility
```

### Sorties possibles

| Score | Résultat |
|-------|----------|
| 85-100 | Exact Match → affiché en premier |
| 60-84 | Close Match → affiché avec badge "Similar" |
| 40-59 | AI Assembled Match → Trip Pilot propose d'assembler |
| < 40 | Pas de match → Trip Pilot propose Open Trip |

### Algorithme Open Trip → Suppliers

```
1. Lire les missing_types de l'Open Trip
2. Pour chaque missing_type :
   a. Requête Elasticsearch : suppliers.service_types contains type
      AND operating_zones contains destination
      AND availability contains dates
   b. Filtrer par budget_fit (price_base within budget range ± 20%)
   c. Scorer par trust_score DESC, response_time_avg ASC
   d. Notifier les Top 10 suppliers matchés (notification "New opportunity")
3. Les suppliers peuvent soumettre une proposition
```

### Algorithme de recommandations personnalisées (Home)

```
1. Charger le profil utilisateur :
   - destinations préférées (historique + prefs explicites)
   - types d'activités
   - budget habituel
   - saison préférée
2. Embedding du profil (vecteur 512 dimensions via pgvector)
3. Nearest-neighbor search sur les listings embeddings
4. Filtrer par disponibilité dans les 30 prochains jours
5. Boost : listings avec trust_score > 70, reviews récentes
6. Dédupliquer avec l'historique des vues
```

---

## 6. Rôles et permissions détaillées

### Matrice de permissions

| Action | Client | Supplier | Organisation | Admin |
|--------|--------|----------|--------------|-------|
| Créer un booking | ✅ | ✅ | ✅ | ✅ |
| Créer un listing | ❌ | ✅ | ✅ | ✅ |
| Modifier un listing | ❌ | Own only | ✅ | ✅ |
| Créer un trip | ✅ | ✅ | ✅ | ✅ |
| Modifier un trip | Creator only | Creator only | Org members | ✅ |
| Publier un Open Trip | ✅ | ✅ | ✅ | ✅ |
| Soumettre une offre sur Open Trip | ❌ | ✅ | ✅ | ✅ |
| Accepter une offre sur Open Trip | Creator only | Creator only | Creator only | ✅ |
| Accéder au Supplier Dashboard | ❌ | ✅ | ✅ | ✅ |
| Accéder au Organisation Dashboard | ❌ | ❌ | Org members | ✅ |
| Gérer les membres d'une organisation | ❌ | ❌ | Owner/Admin | ✅ |
| Gérer les commissions | ❌ | ❌ | Owner/Admin | ✅ |
| Vérifier un utilisateur | ❌ | ❌ | ❌ | ✅ |
| Modérer du contenu | ❌ | ❌ | ❌ | ✅ |
| Résoudre un dispute | ❌ | ❌ | ❌ | ✅ |
| Accéder au back-office | ❌ | ❌ | ❌ | ✅ |

### Permissions d'équipe Organisation

```json
{
  "owner": {
    "manage_members": true,
    "manage_commissions": true,
    "manage_billing": true,
    "create_trips": true,
    "publish_trips": true,
    "manage_listings": true,
    "view_analytics": true
  },
  "admin": {
    "manage_members": true,
    "manage_commissions": false,
    "manage_billing": false,
    "create_trips": true,
    "publish_trips": true,
    "manage_listings": true,
    "view_analytics": true
  },
  "manager": {
    "manage_members": false,
    "manage_commissions": false,
    "manage_billing": false,
    "create_trips": true,
    "publish_trips": false,
    "manage_listings": true,
    "view_analytics": true
  },
  "member": {
    "manage_members": false,
    "manage_commissions": false,
    "manage_billing": false,
    "create_trips": true,
    "publish_trips": false,
    "manage_listings": false,
    "view_analytics": false
  }
}
```

---

## 7. API — Endpoints principaux

### Auth
```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
DELETE /api/v1/auth/logout
POST   /api/v1/auth/oauth/:provider
```

### Users & Profiles
```
GET    /api/v1/users/me
PUT    /api/v1/users/me
GET    /api/v1/users/:id/profile
PUT    /api/v1/users/me/settings
```

### Listings
```
GET    /api/v1/listings?type=stay&destination=...&dates=...
POST   /api/v1/listings
GET    /api/v1/listings/:id
PUT    /api/v1/listings/:id
DELETE /api/v1/listings/:id
GET    /api/v1/listings/:id/availability
PUT    /api/v1/listings/:id/availability
```

### Trips
```
GET    /api/v1/trips?type=group&destination=...
POST   /api/v1/trips
GET    /api/v1/trips/:id
PUT    /api/v1/trips/:id
DELETE /api/v1/trips/:id
POST   /api/v1/trips/:id/join
POST   /api/v1/trips/:id/components
PUT    /api/v1/trips/:id/components/:componentId
DELETE /api/v1/trips/:id/components/:componentId
GET    /api/v1/trips/:id/participants
```

### Open Trips
```
GET    /api/v1/open-trips?missing=activity&destination=...
POST   /api/v1/open-trips
GET    /api/v1/open-trips/:id
POST   /api/v1/open-trips/:id/requests       # join or submit service
GET    /api/v1/open-trips/:id/requests
PUT    /api/v1/open-trips/:id/requests/:requestId/accept
PUT    /api/v1/open-trips/:id/requests/:requestId/reject
```

### Bookings
```
POST   /api/v1/bookings
GET    /api/v1/bookings/:id
PUT    /api/v1/bookings/:id/cancel
```

### Payments
```
POST   /api/v1/payments/intent           # create Stripe PaymentIntent
POST   /api/v1/payments/confirm
POST   /api/v1/payments/refund
GET    /api/v1/wallet
GET    /api/v1/wallet/transactions
POST   /api/v1/wallet/payout
```

### Reviews
```
POST   /api/v1/reviews
GET    /api/v1/reviews?target_type=listing&target_id=...
PUT    /api/v1/reviews/:id
POST   /api/v1/reviews/:id/respond        # supplier response
```

### Chat / Messaging
```
GET    /api/v1/chats                      # inbox
POST   /api/v1/chats                      # create chat
GET    /api/v1/chats/:id/messages
POST   /api/v1/chats/:id/messages

WS     /ws/chat/:chatId                   # WebSocket connection
```

### Community
```
GET    /api/v1/feed
POST   /api/v1/posts
GET    /api/v1/posts/:id
DELETE /api/v1/posts/:id
POST   /api/v1/posts/:id/like
POST   /api/v1/posts/:id/comments

GET    /api/v1/groups
POST   /api/v1/groups
GET    /api/v1/groups/:id
POST   /api/v1/groups/:id/join

GET    /api/v1/events
POST   /api/v1/events
POST   /api/v1/events/:id/join
```

### Search
```
GET    /api/v1/search?q=...&type=...&destination=...&dates=...
GET    /api/v1/search/suggestions?q=...
```

### Live Map
```
GET    /api/v1/live-map?lat=...&lng=...&radius=...
PUT    /api/v1/live-map/location           # update my location
DELETE /api/v1/live-map/location           # stop sharing

WS     /ws/live-map                        # real-time updates
```

### Trip Pilot (AI)
```
POST   /api/v1/ai/sessions                 # start session
POST   /api/v1/ai/sessions/:id/message     # send message
GET    /api/v1/ai/sessions                 # session history
GET    /api/v1/ai/sessions/:id
POST   /api/v1/ai/sessions/:id/save

WS     /ws/ai/:sessionId                   # streaming responses
```

---

## 8. Événements Kafka

### Topics et événements

```
topic: bookings
  - booking.created
  - booking.confirmed
  - booking.cancelled
  - booking.completed

topic: payments
  - payment.received
  - payment.split.triggered
  - payment.payout.initiated
  - payment.refunded

topic: trips
  - trip.created
  - trip.published
  - trip.participant.joined
  - trip.confirmed
  - trip.completed

topic: open_trips
  - open_trip.created
  - open_trip.request.submitted
  - open_trip.request.accepted
  - open_trip.completed

topic: reviews
  - review.created
  - review.flagged

topic: trust_scores
  - trust_score.recalculate     # déclenché par: review.created, booking.cancelled, dispute.resolved

topic: notifications
  - notification.send           # consommé par Notification Service

topic: analytics
  - view.listing
  - view.trip
  - search.performed
  - booking.converted
```

---

## 9. Logique de calcul du Trust Score

```
FUNCTION compute_trust_score(user_id):

  # 1. Score de reviews (max 40 pts)
  reviews = SELECT rating_avg, review_count FROM aggregated WHERE user_id = user_id
  IF review_count >= 5:
    review_score = (rating_avg - 1) / 4 * 40   # linéaire entre 1 et 5 → 0 et 40
  ELSE:
    review_score = review_count / 5 * 20        # bonus progressif avant 5 reviews

  # 2. Pénalité annulations (max -20 pts)
  cancellation_rate = SELECT cancellation_rate FROM suppliers WHERE user_id = user_id
  cancellation_penalty = MIN(cancellation_rate * 40, 20)

  # 3. Pénalité plaintes (max -15 pts)
  dispute_rate = COUNT(disputes WHERE respondent_id = user_id AND resolution IN ('refund_full', 'refund_partial'))
               / COUNT(bookings WHERE supplier = user_id)
  complaint_penalty = MIN(dispute_rate * 50, 15)

  # 4. Bonus vitesse de réponse (max 15 pts)
  avg_response = SELECT response_time_avg FROM suppliers WHERE user_id = user_id
  IF avg_response <= 30:  response_bonus = 15
  ELIF avg_response <= 60: response_bonus = 10
  ELIF avg_response <= 240: response_bonus = 5
  ELSE: response_bonus = 0

  # 5. Bonus completion rate (max 15 pts)
  completion_rate = SELECT completion_rate FROM suppliers WHERE user_id = user_id
  completion_bonus = completion_rate / 100 * 15

  # 6. Bonus vérification (max 15 pts)
  verification_map = {none: 0, basic: 3, identity: 7, business: 12, premium: 15}
  level = SELECT verification_level FROM profiles WHERE user_id = user_id
  verification_bonus = verification_map[level]

  # Score final
  score = review_score - cancellation_penalty - complaint_penalty
        + response_bonus + completion_bonus + verification_bonus
  score = MAX(0, MIN(100, score))

  # Badges
  badges = []
  IF level IN ('identity','business','premium'): badges.append('Verified')
  IF review_score >= 38 AND review_count >= 50: badges.append('Top Rated')
  IF score >= 80 AND cancellation_penalty <= 2: badges.append('Trusted')
  IF response_bonus >= 10: badges.append('Fast Response')
  IF level == 'premium' AND score >= 85: badges.append('Premium Partner')

  RETURN {score, badges}
```

---

## 10. Logique de split automatique

```
FUNCTION split_payment(trip_id, payment_id):

  # Récupérer les composants confirmés du trip
  components = SELECT tc.*, l.price_base, l.supplier_id
               FROM trip_components tc
               JOIN listings l ON tc.listing_id = l.id
               WHERE tc.trip_id = trip_id AND tc.status = 'confirmed'

  total_amount = SELECT amount FROM payments WHERE id = payment_id
  platform_rate = GET_PLATFORM_COMMISSION_RATE()  # ex: 8%
  platform_amount = total_amount * platform_rate

  supplier_total = total_amount - platform_amount

  # Calculer la part de chaque supplier proportionnellement à son prix
  component_sum = SUM(c.price for c in components)

  splits = []
  for component in components:
    supplier_amount = (component.price / component_sum) * supplier_total
    splits.append({
      payment_id: payment_id,
      recipient_id: component.supplier_id,
      recipient_type: 'supplier',
      amount: supplier_amount,
      percentage: (component.price / component_sum) * (1 - platform_rate)
    })

  # Ajouter la commission plateforme
  splits.append({
    payment_id: payment_id,
    recipient_id: PLATFORM_WALLET_ID,
    recipient_type: 'platform',
    amount: platform_amount,
    percentage: platform_rate
  })

  INSERT INTO payment_splits VALUES splits

  # Les splits sont libérés (released) au fur et à mesure que chaque service est confirmé
  # Logique de trigger : booking.completed → release split pour ce supplier
```

---

## 11. Flux d'état des entités clés

### Trip

```
draft → published → open → confirmed → ongoing → completed
                         ↓
                      cancelled
```

- `draft` : en cours de création, non visible
- `published` : visible publiquement, ouvert aux consultations
- `open` : accepte des participants / des propositions de service
- `confirmed` : tous les éléments confirmés, participants complets
- `ongoing` : trip en cours (start_date atteint)
- `completed` : trip terminé (end_date passé + confirmation)
- `cancelled` : annulé à n'importe quelle étape avant `ongoing`

### Booking

```
pending → confirmed → ongoing → completed
        ↓                     ↓
     cancelled             disputed → resolved
```

### Open Trip Request

```
pending → accepted → (intégré au trip comme component)
        ↓
     rejected
        ↓
     withdrawn (par le supplier)
```

### Payment

```
pending → processing → held → released → (payout)
                             ↓
                          refunded
                    ↓
                  failed
```

---

## 12. Considérations de sécurité

### Authentication
- JWT avec expiration courte (15 min) + Refresh Token (30 jours, rotation)
- 2FA optionnel (TOTP ou SMS)
- Rate limiting sur `/login` (5 tentatives / 15 min par IP)
- Session invalidation sur changement de mot de passe

### Authorization
- Vérification ownership à chaque mutation (un supplier ne peut modifier que ses listings)
- Row-Level Security PostgreSQL sur les tables sensibles
- Les tokens JWT contiennent `user_id`, `account_type`, `org_id` (si applicable)

### Data
- Mots de passe hashés bcrypt (cost factor 12)
- PII chiffrées au repos (AES-256) : email, téléphone, documents
- HTTPS uniquement, HSTS activé
- Validation et sanitisation de toutes les entrées utilisateur
- Protection XSS, CSRF, SQL injection (ORM + parameterized queries)

### Paiements
- Aucun stockage de données de carte (délégué à Stripe)
- Webhooks Stripe signés et vérifiés
- Idempotency keys sur tous les appels de paiement

### RGPD
- Consentement explicite pour la géolocalisation
- Données exportables (endpoint `/api/v1/users/me/export`)
- Suppression réelle sur demande (soft delete 30j, puis hard delete)
- Audit log des accès aux données personnelles

---

## 13. Plan de déploiement (MVP)

### Services MVP prioritaires

1. Auth Service
2. User/Profile Service
3. Supplier Service
4. Listing Service (stays, activities, tours, transport)
5. Trip Service (trips + open trips basiques)
6. Booking Service
7. Payment Service (Stripe)
8. Messaging Service (chat basique)
9. Notification Service (push + email)
10. Search Service (Elasticsearch)
11. AI Orchestration Service (Trip Pilot Traveler Mode)
12. Media Service

### Services V1

13. Community Service (feed, groups)
14. Review Service
15. Trust Score Service
16. Matching Service
17. Deals Service

### Services V2

18. Live Map Service
19. Analytics Service avancé
20. Verification Service automatisé
21. Trip Pilot Supplier + Organization Mode

### Infrastructure minimale MVP

```
- 2x API Gateway nodes
- 3x App servers (auto-scaling)
- 1x PostgreSQL primary + 1 replica
- 1x Redis cluster
- 1x Elasticsearch node
- S3 bucket (media)
- Kafka cluster (3 brokers)
- Monitoring stack (Prometheus + Grafana + Sentry)
```
