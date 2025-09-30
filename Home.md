# MouseAlerts

MouseAlerts is the smarter, faster way to secure Disney dining reservations.  
We monitor openings 24/7 and instantly notify guests when their dream table becomes available.  

## Quick Links
- [[Vision & Overview]]
- [[Personas & Use Cases]]
- [[Feature List]]
- [[Roadmap]]
- [[Business Model]]
- [[Competitive Analysis]]
- [[Tech Architecture (Non-Technical)]]
- [[Operations & Costs]]
- [[Legal & Branding Notes]]

# Vision & Overview

**Problem:** Disney dining reservations are stressful and competitive. Guests waste hours refreshing the site, only to miss tables.

**Solution:** MouseAlerts sends instant alerts when a reservation opens, with AI assistance to simplify setup. Guests type what they want in plain English (“princess dining Thursday at 7 pm”), and we handle the rest.

**Why Now:** Disney trips are at record demand. Families are spending thousands on vacations; missing key dining experiences hurts the overall trip. Current tools exist but are clunky, spammy, or slow. MouseAlerts fixes those pain points.


# Personas & Use Cases

**Family Planner**  
- Wants character dining for kids.
- Needs multiple alerts across dates.
- Values simplicity.

**Casual Visitor**  
- Wants one or two sit-down meals.
- Prefers a daily digest instead of multiple alerts.

**Hardcore Disney Fan**  
- Plans multiple trips per year.
- Needs unlimited alerts, backups, and premium features.
- Values analytics (when restaurants usually open).

# Feature List

### Core Features
- Instant reservation alerts
- Push, SMS, and email notifications
- Trip Profiles (set up entire vacation at once)
- Duplicate protection

### Smart AI Features
- AI Prompt Bar ("Princess dining Thursday at 7 pm")
- Smart Suggestions & Backups
- Success Tips & probability badges

### Flexibility & Convenience
- Custom time windows
- Party size control
- Calendar sync
- Digest mode

### Premium Features
- Unlimited alerts
- Priority notifications
- Expanded search (multi-park, backup days)
- Concierge mode

### Trust & Transparency
- “Why this alert?” explanations
- Success probability insights
- Clear, simple pricing

# Roadmap

**Phase 0 – Foundation**  
Repo, hosting, CI/CD, basic auth.  

**Phase 1 – Core Alerts MVP**  
Create alerts → worker finds openings → notify → deep link to Disney site.  

**Phase 2 – AI Prompt Bar**  
Plain-English setup → suggested alerts + upsells.  

**Phase 3 – Premium & Payments**  
Stripe integration, tiered plans, upsells live.  

**Phase 4 – Push-First PWA**  
Instant mobile notifications, installable app.  

**Phase 5 – Beta Cohort**  
Private beta with early adopters; feedback loop.  

**Phase 6 – Public Launch**  
Marketing site, support, PR push.


# Business Model

### Pricing Tiers
- Free: 2 active alerts, email only, delayed notifications.
- Premium ($9.99/mo): unlimited alerts, instant push, calendar sync.
- Family/Pro ($19.99–29.99/mo): multiple profiles, concierge mode.

### Revenue Goals
- Year 1: $100K ARR (~800–1,000 paying users).
- Year 2: Expand to $250–500K ARR with Universal, cruises, and upsells.

### Additional Revenue
- Affiliate partnerships (dessert parties, hotels).
- Upsells (priority notifications, backup-day expansions).


# Competitive Analysis

| Feature             | MouseWatcher | MouseDining | MouseAlerts |
|---------------------|--------------|-------------|-------------|
| Instant push        | No           | Limited     | Yes         |
| AI setup            | No           | No          | Yes         |
| Duplicate protection| Weak         | Mixed       | Strong      |
| Transparency        | Limited      | Limited     | Clear badges|
| Trip Profiles       | No           | No          | Yes         |
| Pricing             | Per alert    | Subscription| Hybrid tiered|


# Tech Architecture (Non-Technical)

MouseAlerts runs in three layers:

1. **Watcher Workers**  
   Continuously check Disney’s reservation site for openings.

2. **Database**  
   Stores user alerts, restaurants, and notification history.

3. **Notification Engine**  
   Instantly sends push, SMS, or email with a booking link.

**User Flow**
1. User creates alert (manual or AI prompt).
2. Worker finds a match → sends notification.
3. User taps → Disney’s official site/app opens to complete booking.


# Operations & Costs

### MVP Stage
- Hosting (Render/Fly): $20–$50/mo
- Postgres/Redis: $25–$50/mo
- Email/SMS: $25–$50/mo
- AI calls: <$10/mo
- Total: ~$100–$150/mo

### Scaling Stage (1k–5k users)
- Hosting + workers: $200–$400/mo
- Notifications (SMS heavy): $200–$600/mo
- Total: ~$400–$1,000/mo


# Legal & Branding Notes

- **Name:** MouseAlerts (descriptive, but check trademark/IP conflicts with Disney).
- **IP Caution:** Avoid Disney characters, logos, or fonts.
- **Compliance:** MouseAlerts only notifies, never auto-books. Users finish bookings on Disney’s official site.