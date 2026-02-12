# FixMyHome — V1 Product Plan

A marketplace where homeowners post jobs around the house with a target budget, and local handymen submit bids to win the work.

---

## 1) Product Vision

**One-line pitch:**
> "Post your home task, set your budget, compare bids, hire confidently."

**Who this is for:**
- Homeowners and renters who need small-to-medium home services (repairs, installation, painting, furniture assembly, yard help).
- Independent handymen and small crews looking for local jobs.

**Core problem solved:**
- Homeowners struggle to find trusted help quickly and compare fair pricing.
- Handymen struggle to discover qualified leads without paying high platform fees.

---

## 2) Scope Decision (Keep V1 Small + Real)

### Must-have in V1
1. Homeowner authentication
2. Handyman authentication
3. Post a job request with:
   - title
   - description
   - photos
   - location (ZIP/city)
   - target budget
   - preferred date window
4. Browse/search open jobs (for handymen)
5. Submit a bid:
   - quote amount
   - message
   - estimated timeline
6. Homeowner compares bids and accepts one
7. Job status lifecycle:
   - Open → In Review → Awarded → Completed
8. In-app messaging thread per bid/job
9. Basic ratings after completion (1–5 stars + short review)

### Add later (V2+)
- In-app payments/escrow
- Insurance/license verification flow
- Smart bid recommendations
- Push notifications + SMS
- Dispute management center
- Subscription plans/lead credits

---

## 3) User Stories (V1)

### Homeowner
- As a homeowner, I can create an account and post a job with my budget so I can receive bids.
- As a homeowner, I can compare bids by price, message, and ETA so I can choose the best handyman.
- As a homeowner, I can award one bid and mark work complete when done.
- As a homeowner, I can rate the handyman after the job.

### Handyman
- As a handyman, I can create a profile and browse matching jobs in my area.
- As a handyman, I can submit a quote and explain my approach.
- As a handyman, I can chat with the homeowner before award.
- As a handyman, I can receive ratings that improve trust for future jobs.

---

## 4) V1 Feature Spec

## Authentication & Roles
- Email/password login (or magic link)
- Role selected at signup: `homeowner` or `handyman`
- Profile setup fields:
  - Homeowner: name, location
  - Handyman: name/business, skills, service radius, hourly guideline, bio

## Job Posting
- Form with validation:
  - Required: title, category, description, location, budget
  - Optional: up to 5 photos, preferred date
- Jobs visible only after successful publish
- Editable while status is `Open`

## Job Marketplace
- Handyman feed filters:
  - distance/location
  - category
  - budget range
  - newest
- Job detail page with budget, photos, timeline, and homeowner notes

## Bidding
- One bid per handyman per job (can update before award)
- Bid fields: amount, message, estimated duration
- Homeowner sees sorted bids and can short-list

## Awarding + Status
- Homeowner accepts one bid (others auto-marked declined)
- Status transitions tracked with timestamps
- Completion requires homeowner confirmation

## Messaging
- Threaded messages between homeowner and each bidder
- No external contact info shown in V1 to keep interactions on-platform

## Ratings
- Rating unlocked after `Completed`
- 1–5 stars + short review text
- Display average rating on handyman profile

---

## 5) Technical Plan (Plain Language)

### Recommended stack
- **Frontend:** Next.js (React + TypeScript)
- **Backend/API:** Next.js API routes or NestJS
- **Database:** PostgreSQL
- **Auth:** Clerk/Auth.js/Supabase Auth
- **Storage:** S3-compatible object storage for photos
- **Hosting:** Vercel (web) + managed Postgres

### Why this stack
- Fast iteration for V1
- Strong ecosystem for auth, file uploads, and deployment
- Easy path to scale and add mobile later

### Core data model
- `users` (id, role, name, email, location)
- `handyman_profiles` (user_id, skills, bio, radius, rating_avg)
- `jobs` (id, homeowner_id, title, description, budget, status, location, category)
- `job_photos` (job_id, url)
- `bids` (id, job_id, handyman_id, amount, message, eta_days, status)
- `messages` (id, job_id, bid_id, sender_id, body, created_at)
- `reviews` (id, job_id, reviewer_id, handyman_id, stars, text)

### Security and trust basics for V1
- Role-based access control
- Server-side validation on all writes
- Rate limiting for posting/bidding
- Basic moderation/report flag on jobs and users

---

## 6) Build Plan (2-Week Sprint Version)

### Week 1
1. Project setup, auth, role onboarding
2. Database schema + migrations
3. Job posting + job list/feed
4. Bid submission flow

### Week 2
5. Bid comparison + award flow
6. Messaging thread MVP
7. Job completion + ratings
8. QA, bug fixes, and production deploy

**Checkpoint at end of each milestone:**
- Demo
- Quick usability feedback
- Approve/adjust next milestone

---

## 7) Complexity Estimate

- **Overall:** Medium
- **Why:**
  - Multi-role logic + workflow state handling
  - Real-time-ish messaging needs careful UX
  - Trust/safety edge cases require clear guards

---

## 8) Decisions Needed From You (Product Owner)

1. **Market focus first:** one city, one state, or nationwide?
2. **Initial categories:** (e.g., plumbing, electrical, painting, general handyman)
3. **Revenue model at launch:** free, fee per awarded job, or subscription for handymen?
4. **Identity checks in V1:** none, light verification, or strict verification?
5. **Do we include in-app payments now or later?** (recommend later)

---

## 9) Immediate Next Step

Create an issue titled: `V1 inputs for FixMyHome` and answer:
- Launch location:
- Top 3 service categories:
- Ideal homeowner persona:
- Ideal handyman persona:
- Revenue preference:
- Verification preference:

Once you provide those answers, we’ll convert this plan into:
1. Finalized product requirements
2. Database schema and API contracts
3. Build tasks ready to implement
