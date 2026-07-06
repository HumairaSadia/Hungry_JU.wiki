# Welcome to the Hungry_JU Campus Food Delivery System

# 1. Team and Title Details


Batch 51, Department of Computer Science & Engineering, Jahangirnagar University, Bangladesh


## Team Members:

1. Md Kobir Hossain(MKH)-346
2. Md Shihab Hossen(MSH)-352
3. Farhan Fuad(FF)-358
4. Sanjida Akter Akhi(SAA)-390
5. Kashfia Tabassum Surovi(KTS)-392
6. Humaira Sadia Orin(HSO)-393

# 2. Overview of the Project

## The Story

Students at Jahangirnagar University depend on the Bot Tola food vendors because hall canteen food is poor — but reaching Bot Tola means lost time, long peak-hour queues, and real hardship when a student is sick or the weather is bad.

Hungry_JU turns the campus itself into the solution: a student opens the app, browses every Bot Tola vendor in one place, orders Khichuri to their hall room, and another student — earning money between classes in Deliver Mode — picks it up and brings it over. Food arrives, the customer reads out a confirmation PIN, and both sides rate each other.

It is a food-delivery marketplace built by students, delivered by students, for students.

## Target Platform

Mobile-first responsive web application (works in Chrome/Firefox on Android and iOS phones, and on desktop). Designed at a 360–480 px baseline because nearly all orders happen from phones between classes. A native Android app is planned as a later phase on the same API.

## Visual Style

Clean, appetizing, card-based "food-app" aesthetic:

- **Palette:** warm appetite-orange primary (#F26B1D), fresh green accent (#2E9E5B) for success/availability, charcoal text (#212121) on off-white (#FAFAF7); JU-inspired deep green in headers.
- **Shapes & type:** rounded 12 px cards, soft shadows, large tap targets; friendly geometric sans-serif (e.g., Poppins/Inter) with Bangla-capable fallback (Noto Sans Bengali).
- **Imagery:** real food photos on vendor cards; flat, warm-toned illustrations for empty states and onboarding; status icons in a single consistent line-icon set.

## Audio Style

Minimal, functional UI audio — no background music.

- Short, soft "pop/click" feedback for taps and add-to-cart
- A bright two-note chime for order placed and delivery completed
- A gentle "ding" for notifications
- A low muted "thud" for errors

All sounds under 0.5 s, mutable in Settings, and never blocking (visual feedback always accompanies audio).


# 3. Project Flow — Screens and Navigation

## 3.1 Screen Inventory

| # | Screen | Purpose |
|---|---|---|
| S01 | Splash | Brand moment while the session/token is checked. |
| S02 | Onboarding (3 slides) | First-run only: "Browse Bot Tola → Order to your hall → Earn by delivering." |
| S03 | Login | Email/phone + password entry. |
| S04 | Register | Account creation form. |
| S05 | Verify Account | Email-link / OTP confirmation. |
| S06 | Forgot Password | Reset request + new password. |
| S07 | Home / Order Dashboard | Vendor grid, search bar, filter chips, cart icon, active-order banner. |
| S08 | Search & Filter Results | Live results as the student types/filters. |
| S09 | Vendor Menu | One vendor's profile, rating, categorized items. |
| S10 | Cart | Line items, quantity steppers, totals. |
| S11 | Checkout | Delivery hall/room, note, COD confirmation. |
| S12 | Order Confirmation | Order ID + 4-digit delivery PIN ("breaking-news" style success moment). |
| S13 | Live Order Tracking | Status stepper Placed → Delivered, rider info, Cancel (when eligible). |
| S14 | Rate Vendor & Rider | Post-delivery stars + comment. |
| S15 | Order History | Past orders, Reorder button. |
| S16 | Mode Toggle | Switch between Order Mode and Deliver Mode. |
| S17 | Available Deliveries | Rider's live feed of unassigned orders with earnings. |
| S18 | Active Delivery | Pickup/drop-off details, status advance, PIN entry. |
| S19 | Earnings & Delivery History | Today/week/total earnings, past deliveries, rider rating. |
| S20 | Notifications | Chronological in-app notification feed. |
| S21 | Profile & Settings | Name, photo, hall/room, sound toggle, logout. |
| S22 | Logout / Closing Screen | "Thanks for using Hungry_JU" card → returns to Login (the app's closing credits). |

## 3.2 Flow Diagram

The diagram below shows every screen and the paths between them. Colour key: orange = entry/authentication, blue = Order Mode, green = Deliver Mode, grey = shared screens, peach = exit.

<p align="center">
  <img
    width="700"
    height="500"
    alt="Hungry_JU Screen Flow"
    src="https://github.com/user-attachments/assets/958d3dcd-ce94-491d-84c5-2a95b22f116b"
  />
</p>


## 3.3 Flow Narrative

1. **Entry:** Splash checks for a saved session. First-time visitors see Onboarding → Login; returning verified users jump straight to Home.
2. **Authentication loop:** Login ↔ Register ↔ Verify ↔ Forgot Password all resolve back to Login; only a successful, verified login reaches Home.
3. **Order loop (blue):** Home → (Search →) Vendor Menu → Cart → Checkout → Confirmation → Tracking → Rate → back to Home. Order History re-enters Tracking for an active order or offers Reorder for past ones.
4. **Deliver loop (green):** From Home, the Mode Toggle switches to Available Deliveries → Accept → Active Delivery → PIN confirmed → Earnings → back to the feed. Toggling back returns to Home.
5. **Shared:** Notifications and Profile are reachable from the persistent top bar on every post-login screen (dashed edges). Profile → Logout → Closing Screen → Login.


***


# 5. Usage — Mechanics, Rules and Events

## 5.1 What Happens on Login

A successful login:

1. Credentials are validated against the stored bcrypt hash.
2. A JWT session token is issued and stored.
3. The user's role and verification status are checked — unverified users are diverted to S05.
4. The student is routed to Home with their cart, active orders, and unread notifications preloaded.
5. The login is written to the audit log.

A failed login increments a counter; the 5th consecutive failure locks the form behind a cooldown timer.

**Needed:** validation rules, error/success sounds, lock-countdown UI.

## 5.2 What Makes a "Legal" Checkout

Checkout is permitted only when all of these rules hold, re-validated server-side at the moment Place Order is tapped:

1. The user is authenticated and verified.
2. The cart is non-empty and every item belongs to one vendor (single-vendor cart rule).
3. That vendor is currently Open and every item is still marked available.
4. Every quantity ≥ 1 and within available stock.
5. Prices are re-read from the database; if any changed, the user must re-confirm a diff screen.
6. A delivery hall and room/gate are provided.

If any rule fails, no order is created, the cart is preserved, and a specific message explains which rule broke.

On success the order is created atomically (status = Placed), a unique Order ID and 4-digit delivery PIN are generated, the cart is emptied, the vendor is notified, and a countdown timer starts for vendor acceptance.

**Needed:** rule engine on the server, diff-confirmation UI, order-placed fanfare, confetti image/animation.

## 5.3 Order Lifecycle Events

Every order moves through a strict state machine:

**Placed → Accepted → Preparing → Ready → Picked Up → Delivered**

with **Cancelled** reachable only from Placed/Accepted and **Rejected** only from Placed.

Each transition:

- (a) is validated against the allowed-transition table
- (b) is timestamped and audit-logged
- (c) triggers a notification to every affected party (student, vendor, rider)
- (d) updates the tracking stepper in ≤ 5 s

If the vendor neither accepts nor rejects within the configured timeout, the system auto-cancels and apologizes to the student.

**Needed:** transition table, scheduler job, notification ding sound, stepper icons.

## 5.4 Delivery Acceptance Mechanics (the Race)

Available orders are broadcast to all online riders. Accepting performs an atomic first-accept-wins update: exactly one rider's request succeeds; all others receive "Just taken." The winner is bound to the order (one active delivery per rider), the customer sees the rider's card appear in tracking, and the order vanishes from every other feed.

A rider may Release an accepted order in an emergency — it returns to the pool and the rider's reliability score drops.

**Needed:** conditional database update, louder new-order ding, shake animation for lost races.

## 5.5 Delivery Completion & Payment (MVP: COD-Direct)

On arrival the rider taps "I've Arrived" (customer gets the warm arrival chime), collects cash for the full total (food price + delivery fee), and enters the customer's 4-digit PIN. A correct PIN — and only a correct PIN — marks the order Delivered, credits the delivery fee to the rider's earnings, and prompts both parties to rate.

The rider settles the food price with the vendor on returning to Bot Tola. Because completion requires the customer's PIN, a rider can never mark an undelivered order as delivered.

**Needed:** PIN generator/validator, earnings counter animation, completion fanfare.

## 5.6 Cancellation Mechanics

Cancel is offered only while the order is Placed or Accepted. The user confirms a policy dialog; the server re-checks eligibility at that instant (the vendor may have just started Preparing).

On success the order becomes Cancelled (terminal), the vendor and any assigned rider are notified, the rider returns to the available pool, and the order files into history in red.

Repeated unexplained cancellations (e.g., 3) temporarily block new orders — protecting vendors from wasted food.

**Needed:** eligibility check, confirmation dialog, red cancelled state, alert bloop.

## 5.7 Rating Mechanics

After Delivered, the student rates the vendor and the rider once each (1–5 stars + optional comment). Ratings recalculate the displayed averages on vendor cards and rider profiles and are moderated by the admin against abuse.

**Needed:** star icons (filled/empty), one-time-per-order rule, gentle submit pop.

***

