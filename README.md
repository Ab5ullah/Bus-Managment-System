# Bus Ticket Management System (`busms`)

[![Python 3.11+](https://img.shields.io/badge/python-3.11%20%7C%203.14-blue.svg)](https://www.python.org/)
[![Django 5.x / 6.x](https://img.shields.io/badge/django-6.1-green.svg)](https://www.djangoproject.com/)
[![Django REST Framework](https://img.shields.io/badge/DRF-3.18-red.svg)](https://www.django-rest-framework.org/)
[![PostgreSQL & SQLite Dual Dialect](https://img.shields.io/badge/database-PostgreSQL%20%7C%20SQLite-blue.svg)](https://www.postgresql.org/)
[![Celery & Redis](https://img.shields.io/badge/async-Celery%20%2B%20Redis-red.svg)](https://docs.celeryq.dev/)
[![Stripe API](https://img.shields.io/badge/payments-Stripe%20v17-6772e5.svg)](https://stripe.com/)
[![Tests Passing](https://img.shields.io/badge/tests-217%20passing-brightgreen.svg)](tests/)

An enterprise-grade, production-ready **Bus Ticket Reservation & Fleet Operations Platform** built with **Django** and **Django REST Framework (DRF)**. Designed following the **Modular Monolith with a Service Layer** pattern, with strict domain boundaries, banking-grade financial precision, concurrency-safe inventory, dynamic gender-aware seating, cryptographic QR e-ticketing, mobile scanner capabilities, and Celery background workers.

---

## Table of Contents
- [Architectural Overview](#architectural-overview)
- [Key Engineering Capabilities](#key-engineering-capabilities)
- [Detailed Module-by-Module Breakdown](#detailed-module-by-module-breakdown)
  - [Module 0: Core Architecture & Base Infrastructure](#module-0-core-architecture--base-infrastructure)
  - [Module 1: Accounts, Authentication & RBAC](#module-1-accounts-authentication--rbac)
  - [Module 2: Fleet & Seat Layout Engine](#module-2-fleet--seat-layout-engine)
  - [Module 3: Terminals & Sequenced Route Corridors](#module-3-terminals--sequenced-route-corridors)
  - [Module 4: Trips, Fares & Overlap Prevention](#module-4-trips-fares--overlap-prevention)
  - [Module 5: Search & Availability Engine](#module-5-search--availability-engine)
  - [Module 6: Concurrency-Safe Seat Locking & Booking Engine](#module-6-concurrency-safe-seat-locking--booking-engine)
  - [Module 7: Payments, Stripe Checkout & Webhooks](#module-7-payments-stripe-checkout--webhooks)
  - [Module 8: Tickets, Signed QR Codes & Conductor Scanner](#module-8-tickets-signed-qr-codes--conductor-scanner)
  - [Module 9: Tiered Cancellations & Prorated Refunds](#module-9-tiered-cancellations--prorated-refunds)
  - [Module 10: Promotions & Dynamic Pricing Engine](#module-10-promotions--dynamic-pricing-engine)
  - [Module 11: Reports & Business Intelligence](#module-11-reports--business-intelligence)
  - [Module 12: Notifications & Background Tasks](#module-12-notifications--background-tasks)
  - [Module 13: System Hardening, Audit & E2E Verification](#module-13-system-hardening-audit--e2e-verification)
- [Conductor Scanner App Integration](#conductor-scanner-app-integration)
- [Database & Dual-Dialect Support](#database--dual-dialect-support)
- [Installation & Quickstart](#installation--quickstart)
- [Deployment (Render & Production)](#deployment-render--production)
- [Testing & Quality Assurance](#testing--quality-assurance)
- [Postman Collection](#postman-collection)
- [API Reference Matrix](#api-reference-matrix)

---

## Architectural Overview

The system is architected as a **Modular Monolith** where each bounded domain resides in its own isolated Django app under the `apps/` directory.

```
apps/
├── accounts/         # Identity, RBAC, OTP, Staff management
├── fleet/            # Buses, physical layouts, drivers, conductors
├── routes/           # Terminals, ordered route stops, corridors
├── trips/            # Scheduling, segment fares, seat blocks
├── search/           # Corridor discovery, seat maps & availability
├── bookings/         # Concurrency-safe locking & booking lifecycle
├── payments/         # Pluggable gateways (Stripe, Mock), Webhooks
├── tickets/          # Signed QR generation, PDF passes, gate boarding
├── cancellations/    # Tiered refund engine, partial cancellations
├── promotions/       # Coupon quotas, surge & dynamic pricing rules
├── reports/          # Financial summaries, Load Factor, CSV/Excel
├── notifications/    # Celery tasks, SMS/Email dispatch logs, reminders
├── audit/            # Middleware audit logging with sensitive data masking
└── common/           # Base models, custom exceptions, standardized responses
```

### Core Design Patterns
1. **Service Layer Pattern**: Controllers (`views.py`) are strictly thin request-response adapters. All domain invariants, database transactions (`@transaction.atomic`), row locks (`select_for_update()`), and calculations live in domain services (`services.py`).
2. **Banking-Grade Financial Precision**: All money amounts, taxes, discounts, and refunds use `Decimal(12, 2)` rounded via `ROUND_HALF_UP`. Floating-point arithmetic is strictly banned.
3. **Standardized Response Envelopes**:
   ```json
   {
     "success": true,
     "message": "Operation completed successfully.",
     "data": { ... }
   }
   ```
   Errors follow an RFC-compliant structure:
   ```json
   {
     "success": false,
     "error": {
       "code": "ALREADY_BOARDED",
       "message": "Passenger already boarded at 14:32:00 by Ali.",
       "details": { ... }
     }
   }
   ```

---

## Key Engineering Capabilities

- **Segment-Aware Seat Inventory**: Seats are tracked along sequenced route stops $[u, v)$. Multiple passengers can book the *same physical seat* on the *same trip* across non-overlapping legs ($u < j \land v > i$), maximizing seat revenue on long-haul corridors.
- **Dynamic Gender Seating & Adjacent-Female Guard**: Open seating by default (`ladies_rows=0`). When a female passenger reserves or locks a seat, the adjacent seat in the row/aisle pair automatically restricts to female passengers for future bookings, preventing male passengers from selecting it while allowing mixed-gender bookings in a single group order.
- **Atomic Double-Boarding Prevention**: High-throughput conductor scanning uses `select_for_update()` database row locks on ticket records. Duplicate QR scans at different doors or simultaneous scans are rejected instantly.
- **10-Minute Seat Locks & Auto-Expiration**: Unpaid bookings and temporary holds auto-expire after 10 minutes. Expired seats are released to the public pool via lazy sweeps and Celery Beat cron tasks.
- **Stripe Checkout & Mobile PaymentIntent**: Pluggable payment architecture supporting both hosted Stripe Checkout sessions and native mobile app `PaymentSheet` client secrets.

---

## Detailed Module-by-Module Breakdown

### Module 0: Core Architecture & Base Infrastructure
- **`BaseModel`**: Abstract base model providing UUID primary keys (`id`), UTC timestamps (`created_at`, `updated_at`), and `is_active` flags.
- **Standardized Exception Handler**: `custom_exception_handler` translates domain exceptions (`BusinessLogicError`, `ResourceConflictError`, `SeatUnavailableError`) into uniform error payloads with distinct error codes.
- **OpenAPI 3.0 / Swagger**: Automated interactive API documentation generated by `drf-spectacular` at `/api/docs/` and `/api/redoc/`.
- **Health Check Endpoint**: `GET /api/health/` monitors database connectivity, Redis ping, and storage readiness.
- **Mobile App Config**: `GET /api/config/` returns runtime parameters (currency code, tax rate, booking fee, support hotline).

### Module 1: Accounts, Authentication & RBAC
- **Custom User Model**: Uses phone number (`+923...`) as the primary unique identifier, with optional email and role-based permissions.
- **Roles**:
  - `PASSENGER`: Standard public mobile/web customer.
  - `COUNTER_AGENT`: Terminal ticketing clerk with cash-booking privileges.
  - `CONDUCTOR`: Onboard crew responsible for ticket validation and boarding.
  - `OPERATOR`: Fleet manager and route dispatcher.
  - `SUPER_ADMIN`: Full system administrator.
- **OTP Verification**: Secure 6-digit OTP delivery for registration and password resets with cooldown protection (`POST /api/auth/resend-otp/`).
- **JWT Authentication**: SimpleJWT with short-lived access tokens, refresh token rotation, and blacklist-on-logout.
- **Brute-Force Lockout**: Automatically locks user accounts after 5 consecutive failed login attempts.
- **Self-Service Account Deletion**: `DELETE /api/accounts/delete-account/` with password confirmation, active booking checks, and PII anonymization.
- **Staff Accounts API**: `GET /api/accounts/staff/` enables operators/admins to view and search active staff by role (`CONDUCTOR`, `COUNTER_AGENT`, `OPERATOR`, `SUPER_ADMIN`).

### Module 2: Fleet & Seat Layout Engine
- **Bus Registry**: Tracks physical vehicle specifications, bus types (`STANDARD_AC`, `EXECUTIVE`, `BUSINESS`, `SLEEPER`), amenities, and registration numbers.
- **Matrix Layout Generator**: Algorithmically generates seat configurations (`2x2`, `2x1`, `1x1`, Double-Deck sleeper) with deck, row, column, and seat types (`AISLE`, `WINDOW`, `SLEEPER`).
- **Crew Management**: Dedicated models for licensed `Driver` and `Conductor` personnel.
- **Seamless Conductor Provisioning**: Super Admins and Operators can create a conductor with an active login password in one atomic call (`POST /api/fleet/conductors/`), which provisions a verified `CONDUCTOR` user account without requiring OTP.

### Module 3: Terminals & Sequenced Route Corridors
- **Terminals**: Physical stations (`Terminal`) with city, unique station code, and coordinates.
- **Sequenced Routes**: `Route` defines the overall corridor, while `RouteStop` defines each intermediate stop with `stop_order`, cumulative distance (km), and scheduled offset (minutes).
- **Validation Rules**: Minimum of 2 stops required; stops must have strictly increasing distances and offsets.

### Module 4: Trips, Fares & Overlap Prevention
- **Scheduled Journeys**: `Trip` assigns a Route, Bus, Driver, and Conductor to specific departure and arrival timestamps.
- **Anti-Overlap Collision Guard**: Database-level validation prevents assigning a bus or driver to overlapping scheduled journeys.
- **Auto-Calculated Arrival**: If `arrival_datetime` is omitted, it is automatically computed from route duration and stop offsets.
- **Segment Fare Rules**: `FareRule` allows configuring explicit point-to-point pricing between intermediate station pairs.
- **Seat Blocks**: `TripSeatBlock` allows operators to block specific seats for operational reserves, VIPs, or hardware maintenance.
- **Conductor Trips**: `GET /api/trips/my-trips/` provides conductors with their assigned trips, filtered by date/status, with live boarding counts.

### Module 5: Search & Availability Engine
- **Corridor Discovery**: `GET /api/search/trips/` queries direct corridors and intermediate segments by date, passenger count, bus type, and terminal aliases (`origin_terminal`, `destination_terminal`).
- **Interactive Seat Map**: `GET /api/search/trips/{id}/seat-map/?from_stop=...&to_stop=...` returns the full physical layout, seat prices, real-time lock/booked status, and dynamic gender constraints (`allowed_genders`, `female_adjacent_restricted`).
- **Popular Routes**: `GET /api/search/popular-routes/` highlights top travel corridors.

### Module 6: Concurrency-Safe Seat Locking & Booking Engine
- **10-Minute Temporary Seat Locks**: `POST /api/bookings/lock-seats/` holds seats for 10 minutes, generating a lock session token.
- **Anti-Race Condition**: Uses `select_for_update()` to ensure two passengers cannot lock or book the same seat simultaneously.
- **Dynamic Adjacent-Female Seating**:
  - Open seating by default.
  - If a female reserves a seat, the adjacent seat in the row becomes `LOCKED_FEMALE` for new reservations.
  - Mixed-gender family/group bookings in a single transaction are permitted.
- **Staff Override & Lock Renewal**: Staff can re-lock or override locks, and passengers can renew their own lock session before checkout.
- **Walk-in Counter Ticketing**: `POST /api/bookings/counter/` allows counter agents to book passengers with cash payment immediately without Stripe.
- **Auto-Expiration**: Unpaid bookings expire after 10 minutes (`expires_at`), releasing seats automatically.

### Module 7: Payments, Stripe Checkout & Webhooks
- **Pluggable Architecture**: `BasePaymentGateway` interface implemented by `StripePaymentGateway` and `MockPaymentGateway`.
- **Stripe Hosted Checkout**: Creates Stripe Checkout sessions with line items and travel metadata.
- **Mobile PaymentSheet**: Generates `PaymentIntent` client secrets for native in-app Flutter/React Native checkouts.
- **Session Verification**: `POST /api/payments/verify-stripe-session/` validates completed payments and triggers ticket issuance.
- **Signed Webhook Ingestion**: `POST /api/payments/webhook/stripe/` verifies cryptographic signatures (`STRIPE_WEBHOOK_SECRET`) to ensure tamper-proof payment confirmation.

### Module 8: Tickets, Signed QR Codes & Conductor Scanner
- **Instant Issuance**: Automatically issues tickets and generates PNR travel manifests upon payment confirmation.
- **Cryptographic QR Tokens**: HMAC-SHA256 signed QR codes prevent forged or fabricated tickets.
- **Printable PDF E-Tickets**: ReportLab streams high-resolution vector PDF boarding passes with embedded QR codes via `GET /api/tickets/{ticket_number}/pdf/`.
- **Conductor Scanner Validation**: `POST /api/tickets/validate-qr/` verifies ticket authenticity and checks whether the passenger is cleared to board.
- **Atomic Gate Boarding**: `POST /api/tickets/board/` updates the ticket to `BOARDED` with conductor audit info, preventing double-boarding.
- **Machine-Readable Reason Codes**: `ScannerReasonCode` (`VALID`, `BOARDED`, `ALREADY_BOARDED`, `WRONG_TRIP`, `INVALID_SIGNATURE`, `TICKET_CANCELLED`, `TICKET_EXPIRED`, `TICKET_NOT_FOUND`, `TRIP_NOT_ASSIGNED`).
- **Conductor Trip Assignment Guard**: Conductors can only scan and board passengers on trips assigned to them (operators/admins have supervisor access).
- **Trip Manifest**: `GET /api/tickets/manifest/{trip_id}/` provides a complete passenger manifest and boarding statistics.

### Module 9: Tiered Cancellations & Prorated Refunds
- **Configurable Refund Tiers**:
  - $> 24$ hours prior to departure: 90% refund.
  - $12 - 24$ hours prior to departure: 70% refund.
  - $< 12$ hours prior to departure: 0% refund (configurable via admin).
- **Partial Seat Cancellation**: `POST /api/cancellations/cancel-seats/` allows cancelling 1 seat out of a 4-seat reservation, recalculating tax and coupon discounts proportionally.
- **Bulk Trip Cancellation**: Allows operators to cancel an entire journey (e.g. weather/breakdown) and refund 100% to all passengers with cancellation fee waivers.

### Module 10: Promotions & Dynamic Pricing Engine
- **Server-Side Coupon Quotas**: `Coupon` supports percentage or flat discounts, expiry dates, minimum spend thresholds, overall quotas, and per-user limits.
- **Dynamic Pricing Rules**: `DynamicPricingRule` dynamically adjusts base fares:
  - `SURGE_OCCUPANCY`: Increases fare when bus occupancy exceeds 80%.
  - `EARLY_BIRD`: Discounter for reservations made > 14 days in advance.
  - `LAST_MINUTE`: Adjusts prices within 6 hours of departure.
  - `WEEKEND`: Friday-Sunday corridor surge pricing.

### Module 11: Reports & Business Intelligence
- **Revenue Analytics**: `GET /api/admin/reports/revenue/` breaks down gross fare, taxes, discounts, net revenue, and refunds.
- **Occupancy & Load Factor**: `GET /api/admin/reports/occupancy/` computes the standard transport metric:
  $$\text{Load Factor} = \frac{\text{Passenger-km}}{\text{Seat-km}} \times 100$$
- **Counter Agent Performance**: `GET /api/admin/reports/agent-sales/` tracks agent cash collections and calculates commissions (5% default).
- **Data Export Streams**: `GET /api/admin/reports/export/?export_format=csv` and `?export_format=excel` stream real-time CSV and Excel (`.xlsx`) files.

### Module 12: Notifications & Background Tasks
- **Celery Task Pipeline**: Asynchronous task workers handle notifications without blocking HTTP requests.
- **Audit Logs**: `NotificationLog` records all outbound emails, SMS, and push notifications with delivery status.
- **Automated Celery Beat Schedulers**:
  - Expired seat lock housekeeping (runs every 5 minutes).
  - T-2 hour departure reminder dispatches (runs every 15 minutes).

### Module 13: System Hardening, Audit & E2E Verification
- **Audit Middleware**: `AuditLogMiddleware` captures all modifying API actions with IP address, user agent, execution time, and status code, while masking sensitive fields (`password`, `token`, `secret`, `cvv`).
- **DRF Rate Throttling**:
  - Anonymous clients: 60 requests/minute.
  - Authenticated users: 300 requests/minute.
- **Full Journey E2E Test**: `TestModule13HardeningAndFullJourney` tests the complete passenger journey: registration, OTP, search, seat lock, coupon, payment, ticket PDF download, conductor QR boarding, and partial cancellation.

---

## Conductor Scanner App Integration

The backend provides complete support for building a dedicated **Conductor Scanner App** (Flutter, React Native, or Native Android/iOS):

```
+---------------------------------------------------------------+
|                      CONDUCTOR SCANNER WORKFLOW               |
+---------------------------------------------------------------+
                                |
 1. Login                       v
    POST /api/auth/login/ -> Bearer Token (Role: CONDUCTOR)
                                |
 2. Select Trip                 v
    GET /api/trips/my-trips/
    -> Lists assigned trips for today with total_booked / total_boarded
                                |
 3. Open Manifest               v
    GET /api/tickets/manifest/{trip_id}/
    -> Passenger list, seat numbers, phone, CNIC
                                |
 4. Gate Scan (Camera/QR)       v
    POST /api/tickets/validate-qr/
    Body: { "qr_token": "<payload>", "trip_id": "<uuid>" }
    Response: { "can_board": true, "reason_code": "VALID" }
                                |
 5. Commit Boarding             v
    POST /api/tickets/board/
    Body: { "qr_token": "...", "trip_id": "..." }
    Response: { "status": "BOARDED", "reason_code": "BOARDED" }
```

### Machine-Readable Reason Codes

| `reason_code` | HTTP Status | Meaning | Recommended Scanner Action |
| :--- | :---: | :--- | :--- |
| `VALID` | `200` | Ticket verified, eligible to board | Green screen + success chime |
| `BOARDED` | `200` | Boarding committed in DB | Show passenger seat & confirmation |
| `ALREADY_BOARDED` | `200` / `400` | Anti-fraud alert: double-boarding | Red screen + alarm sound |
| `WRONG_TRIP` | `200` / `400` | Valid ticket, but for a different trip | Amber banner + trip mismatch dialog |
| `INVALID_SIGNATURE` | `200` / `400` | HMAC verification failed (fake QR) | Red screen + invalid QR error |
| `TICKET_CANCELLED` | `200` / `400` | Booking was cancelled or refunded | Red banner + cancelled ticket warning |
| `TICKET_EXPIRED` | `200` / `400` | Journey has already departed | Red banner + expired ticket warning |
| `TICKET_NOT_FOUND` | `200` / `400` | Ticket number doesn't exist | Red banner + lookup failed |
| `TRIP_NOT_ASSIGNED` | `403` | Conductor is not assigned to this trip | Lock screen / assignment error |

### Tunneling & Local Mobile Testing
The backend automatically permits local tunnels in `DEBUG` mode:
- **`ALLOWED_HOSTS`**: Supports `.ngrok-free.dev`, `.ngrok-free.app`, `.ngrok.io`, and `.loca.lt`.
- **`CSRF_TRUSTED_ORIGINS`**: Wildcard support for secure HTTPS tunnels.

---

## Database & Dual-Dialect Support

| Environment | Database | Configuration |
| :--- | :--- | :--- |
| **Local Development** | SQLite 3 | `DB_ENGINE=sqlite3` (zero setup required) |
| **Production / Staging** | PostgreSQL 15+ | `DB_ENGINE=postgresql` (with `btree_gist` extension for exclusion constraints) |

In PostgreSQL, the booking engine utilizes `int4range` with GiST `ExclusionConstraint` on `(trip, seat, segment_range)` to enforce corridor non-overlap at the database engine level. On SQLite, the system falls back to Python-level locking (`select_for_update()`) and dual-dialect fields.

---

## Installation & Quickstart

### 1. Prerequisites
- Python 3.11+
- Git
- (Optional) Redis (for async Celery workers; defaults to eager execution locally)

### 2. Setup
```powershell
# Clone repository
git clone https://github.com/Ab5ullah/Bus-Managment-System.git
cd Bus-Managment-System

# Create virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1   # Windows PowerShell
# source .venv/bin/activate    # macOS / Linux

# Install dependencies
pip install -r requirements.txt
```

### 3. Configure Environment
Create a `.env` file from `.env.example`:
```powershell
Copy-Item .env.example .env
```

Key `.env` settings:
```ini
DEBUG=True
SECRET_KEY=your-secure-secret-key
ALLOWED_HOSTS=localhost,127.0.0.1,0.0.0.0,testserver,10.0.2.2,.ngrok-free.dev,.ngrok-free.app,.ngrok.io
CSRF_TRUSTED_ORIGINS=http://localhost:8000,http://127.0.0.1:8000,http://0.0.0.0:8000,https://*.ngrok-free.dev,https://*.ngrok-free.app,https://*.ngrok.io

# Database
DB_ENGINE=sqlite3

# Stripe (optional in dev; defaults to mock gateway)
DEFAULT_PAYMENT_GATEWAY=stripe
STRIPE_SECRET_KEY=sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Celery (runs eagerly in dev without Redis)
REDIS_URL=redis://127.0.0.1:6379/0
CELERY_TASK_ALWAYS_EAGER=True
```

### 4. Database Setup & Super Admin
```powershell
# Run database migrations
python manage.py migrate

# Create a Super Admin account (uses Phone as primary identifier)
python manage.py createsuperuser
```

### 5. Launch the Server
```powershell
python manage.py runserver
```

- **Interactive API Documentation (Swagger)**: `http://127.0.0.1:8000/api/docs/`
- **ReDoc Documentation**: `http://127.0.0.1:8000/api/redoc/`
- **Django Admin Panel**: `http://127.0.0.1:8000/admin/`

---

## Deployment (Render & Production)

The repository includes ready-to-deploy configurations for **Render**:
- **`render.yaml`**: Infrastructure as Code definition for web service, background worker, and PostgreSQL database.
- **`build.sh`**: Installs dependencies, runs migrations (`python manage.py migrate`), and collects static files (`whitenoise`).
- **`config/settings.py`**: Auto-configures PostgreSQL via `dj-database-url` and static assets via `whitenoise`.

---

## Testing & Quality Assurance

The test suite contains **217 automated tests** covering every business rule, domain service, security boundary, and API endpoint.

```powershell
# Run the entire test suite
python -m pytest -q

# Run specific test modules
python -m pytest tests/test_tickets.py -v
python -m pytest tests/test_full_journey.py -v
python -m pytest tests/test_bookings.py -v
```

---

## Postman Collection

Import [`busms_postman_collection.json`](busms_postman_collection.json) into Postman. It includes pre-configured environment variables (`{{base_url}}`, `{{access_token}}`) and organized folders for all 14 modules:
- Module 0: Core Health & Schema
- Module 1: Accounts, Auth & Profiles
- Module 2: Fleet & Dynamic Layouts
- Module 3: Terminals & Sequenced Routes
- Module 4: Trips, Fare Rules & Seat Blocks
- Module 5: Search & Availability Engine
- Module 6: Seat Locking & Bookings
- Module 7: Payments, Stripe & Webhooks
- Module 8: Tickets, QR & Conductor Boarding
- Module 9: Cancellations & Tiered Refunds
- Module 10: Promotions & Dynamic Pricing
- Module 11: Reports, BI & Analytics
- Module 12: Notifications & Background Tasks
- Module 13: System Hardening & Full Journey E2E

---

## API Reference Matrix

| Area | Method | Endpoint | Access | Description |
| :--- | :---: | :--- | :---: | :--- |
| **Auth** | `POST` | `/api/auth/register/` | Public | Register passenger account & send OTP |
| | `POST` | `/api/auth/verify-otp/` | Public | Verify OTP code & activate account |
| | `POST` | `/api/auth/resend-otp/` | Public | Resend OTP (with 60-second cooldown) |
| | `POST` | `/api/auth/login/` | Public | Authenticate with phone/email & password |
| | `POST` | `/api/auth/token/refresh/` | Public | Rotate JWT access token |
| | `POST` | `/api/auth/logout/` | Authenticated | Blacklist refresh token & logout |
| **Staff** | `GET` | `/api/accounts/staff/` | Operator/Admin | List active staff accounts with role filters |
| **Fleet** | `GET` | `/api/fleet/buses/` | Public | List buses and capacities |
| | `POST` | `/api/fleet/buses/` | Operator/Admin | Create bus and generate seat layout |
| | `POST` | `/api/fleet/conductors/` | Operator/Admin | Provision conductor with password |
| **Routes** | `GET` | `/api/routes/terminals/` | Public | List active terminals |
| | `GET` | `/api/routes/` | Public | List routes and intermediate stops |
| **Trips** | `GET` | `/api/trips/` | Public | List scheduled journeys |
| | `POST` | `/api/trips/` | Operator/Admin | Schedule trip (with overlap prevention) |
| | `GET` | `/api/trips/my-trips/` | Conductor | List assigned trips with live boarding stats |
| **Search** | `GET` | `/api/search/trips/` | Public | Search corridor trips by date & stops |
| | `GET` | `/api/search/trips/{id}/seat-map/` | Public | Real-time seat map & gender restrictions |
| **Bookings** | `POST` | `/api/bookings/lock-seats/` | Authenticated | Hold seats for 10 minutes |
| | `POST` | `/api/bookings/create/` | Authenticated | Confirm booking reservation |
| | `POST` | `/api/bookings/counter/` | Agent/Admin | Walk-in counter cash booking |
| | `GET` | `/api/bookings/{pnr}/` | Owner/Staff | Retrieve booking status and details |
| **Payments** | `POST` | `/api/payments/initiate/` | Authenticated | Create Stripe Checkout or PaymentIntent |
| | `POST` | `/api/payments/verify-stripe-session/` | Authenticated | Verify Stripe payment & issue tickets |
| | `POST` | `/api/payments/webhook/stripe/` | Public (Signed) | Process asynchronous payment events |
| **Tickets** | `GET` | `/api/tickets/booking/{pnr}/` | Owner/Staff | List tickets for confirmed booking |
| | `GET` | `/api/tickets/{ticket_number}/` | Owner/Staff | Ticket details & Base64 QR code |
| | `GET` | `/api/tickets/{ticket_number}/pdf/` | Public | Download vector PDF boarding pass |
| | `POST` | `/api/tickets/validate-qr/` | Conductor/Staff | Validate QR token at boarding gate |
| | `POST` | `/api/tickets/board/` | Conductor/Staff | Commit passenger boarding (anti-fraud) |
| | `GET` | `/api/tickets/manifest/{trip_id}/` | Conductor/Staff | Get trip passenger manifest |
| **Cancellations** | `POST` | `/api/cancellations/estimate-refund/` | Authenticated | Calculate refund based on tiered policy |
| | `POST` | `/api/cancellations/cancel-booking/` | Owner/Staff | Cancel entire booking |
| | `POST` | `/api/cancellations/cancel-seats/` | Owner/Staff | Partial cancellation of specific seats |
| **Promotions** | `POST` | `/api/promotions/apply-coupon/` | Authenticated | Apply discount coupon |
| | `GET` | `/api/promotions/dynamic-price/` | Public | Query surge & dynamic pricing rules |
| **Reports** | `GET` | `/api/admin/reports/revenue/` | Operator/Admin | Financial revenue summaries |
| | `GET` | `/api/admin/reports/occupancy/` | Operator/Admin | Load Factor & passenger occupancy |
| | `GET` | `/api/admin/reports/agent-sales/` | Operator/Admin | Agent sales & commission tracking |
| | `GET` | `/api/admin/reports/export/` | Operator/Admin | Export data to CSV or Excel (`.xlsx`) |
| **Audit** | `GET` | `/api/admin/audit/logs/` | Admin | Review immutable system audit logs |

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
