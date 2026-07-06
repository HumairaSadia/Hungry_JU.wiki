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

# 4. User Interface — Screen Details, Visual Changes & Sounds

Each key screen below is mapped to the user story it implements (HJU IDs from the project backlog), so one Figma frame can be produced per story. The Figma connector was not available in this session; each specification below is written at a fidelity that can be transferred to a Figma frame directly (layout regions, states, and interactions are enumerated).

## S03 — Login & SignUp

- **Layout:** centered logo, one smart input ("Email or phone"), password field with show/hide eye icon, orange Log In button full-width, links "Forgot Password?" and "New here? Sign Up."
- **Visual changes:** input border turns red with inline message on invalid credentials; button shows a spinner while authenticating; after 5 failures, the button disables with a countdown chip ("Try again in 0:59").
- **Sounds:** soft click on button press; muted error thud on failed login; short success pop as Home slides in.


<p align='center'>
<img width="600" height="500" alt="WhatsApp Image 2026-07-06 at 8 03 32 PM" src="https://github.com/user-attachments/assets/78c2d2ec-fd9b-48d6-bb6d-18289e0cedc7" />
</p>
## S04–S05 — Register & Verify

- **Layout:** single scrolling form — Full Name, Email/Phone tabs, Password with live strength meter (red→amber→green bar), Confirm Password, Terms checkbox. Verify screen shows a 6-box OTP input or "Check your email" illustration with a Resend link and 60-second countdown.
- **Visual changes:** strength meter animates as the user types; each satisfied password rule gets a green check in a checklist; OTP boxes fill and auto-advance; on success a full-screen green check animation plays before redirecting to Login.
- **Sounds:** subtle tick when each password rule is satisfied; celebratory two-note chime on successful verification; error thud for a wrong OTP.

## S07 — Home / Order Dashboard

- **Layout:** top bar (logo, notification bell with badge, profile avatar); prominent search bar; horizontally scrolling filter chips (All ▸ Snacks ▸ Meals ▸ Drinks ▸ Available now); vendor cards in a 2-column grid — photo, name, ★rating, Open/Closed pill; floating cart button with item-count badge; bottom Mode Toggle pill ("Order ⇄ Deliver").
- **Visual changes:** if an order is active, a sticky banner at top shows its live status and pulses gently on each status change; closed vendors are desaturated with a grey "Closed" pill; pull-to-refresh spinner.
- **Sounds:** notification ding when the active-order banner updates; soft pop when toggling a filter chip.

<p align='center'>
<img width="600" height="500" alt="2 Order dashboard" src="https://github.com/user-attachments/assets/76271f09-4bc7-4531-b7d3-0a35542db432" />
</p>


## S08 — Search & Filter Results

- **Layout:** search bar stays focused at top; results list updates live (debounced) mixing item cards and vendor cards; a filter drawer slides up with category checkboxes, a dual-handle price slider, "Available now" toggle, and sort radio buttons.
- **Visual changes:** matched substrings highlighted in orange ("Khichuri"); skeleton shimmer rows while querying; friendly empty-state illustration + "No food items found matching your search"; invalid ranges (min > max) shake the slider and show an inline message.
- **Sounds:** none while typing (silence keeps search calm); soft pop on Apply Filters.

## S09 — Vendor Menu

- **Layout:** hero header with vendor photo, name, ★rating, open hours; sticky category tabs; item rows — thumbnail, name, description, price in ৳, orange + Add button.
- **Visual changes:** sold-out items greyed with "Sold out" ribbon and disabled Add; when the vendor is closed a translucent banner covers the header and all Add buttons disable; tapping + Add flies a small thumbnail into the cart icon, whose badge increments with a bounce.
- **Sounds:** signature "plop" on add-to-cart (the app's most-heard sound — keep it pleasant); error thud if a sold-out item is force-tapped.

## S10–S11 — Cart & Checkout

- **Layout:** Cart lists line items with − / qty / + steppers and a swipe-to-remove action; sticky totals card (Subtotal, Delivery fee, Total) and Checkout button. Checkout adds Hall dropdown + Room field, optional note, payment section (COD pre-selected, "Online payment coming soon" disabled row), and Place Order.
- **Visual changes:** totals animate (count up/down) on every change; adding an item from a second vendor pops a modal — "Your cart has items from Mamun's Stall. Clear it to order from here?"; Place Order button shows a spinner then transitions to S12.
- **Sounds:** tick on quantity change; modal alert bloop for the clear-cart prompt; order-placed fanfare (bright, 0.6 s) on success.

<p align='center'>
<img width="600" height="500" alt="wiki_2" src="https://github.com/user-attachments/assets/c51bf4c2-51cb-426e-acac-a06781eb1b7c" />
</p>

## S12 — Order Confirmation

- **Layout:** full-screen success — animated green check, Order ID, and a large 4-digit Delivery PIN in a dashed box captioned "Show this PIN to your delivery partner"; buttons Track Order and Back to Home.
- **Visual changes:** confetti burst plays once; PIN card has a copy icon that flashes "Copied!".
- **Sounds:** the fanfare carries over from checkout; no further sounds.

<p align='center'>
<img  width="600" height="500" alt="WhatsApp Image 2026-07-06 at 20 03 59" src="https://github.com/user-attachments/assets/97ffff2a-da0b-4f2b-912d-7ad88340619c" />
</p>


## S13 — Live Order Tracking

- **Layout:** vertical status stepper — Placed → Accepted → Preparing → Ready → Picked Up → Delivered — with timestamps; rider card (name, photo, ★rating) appears once assigned; Cancel Order button visible only in Placed/Accepted; delivery PIN reminder at bottom.
- **Visual changes:** current step pulses orange, completed steps turn green with checks; on each transition the new step animates in and the phone vibrates once (with the notification ding); Cancel opens a confirmation dialog stating the policy, and if the order becomes ineligible mid-dialog an amber toast explains why; a cancelled order collapses the stepper into a red "Cancelled" state.
- **Sounds:** notification ding per status change; distinct warmer chime + long vibration for Rider Arrived; error thud if cancellation is rejected.
<p align='center'>
<img width="600" height="500" alt="wiki_1" src="https://github.com/user-attachments/assets/08d58e3e-f9ad-4a40-a097-45b898e14245" />
</p>

## S17 — Available Deliveries

- **Layout:** availability switch ("You are online") at top; live-refreshing cards — vendor name & Bot Tola spot, drop-off hall, item count, bold green earning ৳25, and an Accept button.
- **Visual changes:** new orders slide in from the top with a green flash; tapping Accept shows a 1-s lock spinner; if another rider won the race, the card shakes, greys out with "Just taken," and disappears; on success the whole screen transitions to S18.
- **Sounds:** attention "new order" ding (slightly louder — riders may have the phone pocketed); success pop on winning an accept; muted thud on losing one.
<p align='center'>
<img width="600" height="500" alt="Available Orders" src="https://github.com/user-attachments/assets/2e72a428-eae8-4ae1-adb9-8e9b004933f7" />
</p>

## S18 — Active Delivery

- **Layout:** map-free, checklist-style stepper: Heading to vendor → Picked up → At customer's hall; big context button changes label per stage ("Mark Picked Up" → "I've Arrived" → "Enter Customer PIN"); customer card with hall/room and note; earnings reminder.
- **Visual changes:** PIN entry uses 4 large boxes; a correct PIN triggers a full-screen green check + earnings counter animating up; a wrong PIN shakes the boxes red (3 attempts, then contact-admin card).
- **Sounds:** click per stage advance; completion fanfare with the earnings animation; error thud on wrong PIN.
<p align='center'>
<img width="600" height="500" alt="Active Delivery" src="https://github.com/user-attachments/assets/1f115b11-7659-45fe-bd5a-5ed5b0333c4d" />
</p>

## S22 — Logout / Closing Screen

- **Layout:** the app's closing credits — a warm full-screen card: logo, "Thanks for using Hungry_JU 🍛 — see you at lunch!", order-count fun stat ("You've ordered 12 meals this month"), fading to the Login screen after 2.5 s or on tap.
- **Visual changes:** gentle fade-out of the dashboard behind the card.
- **Sounds:** soft descending two-note "goodbye" tone.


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

# 6. Assets

## Image / Visual Assets

| Asset | Where Used | Notes |
|---|---|---|
| Hungry_JU logo (full + icon-only mark) | Splash, top bar, closing screen, favicon | SVG; light & dark variants |
| Onboarding illustrations ×3 (browse / deliver-to-hall / earn) | S02 | Flat, warm-toned campus scenes |
| Default vendor cover photo & food-item placeholder | Vendor cards, menu rows | Used when a vendor uploads no photo |
| Avatar placeholder set (student / rider / vendor) | Profiles, rider card in tracking | Neutral, non-gendered default |
| Line-icon set: search, filter, cart, bell, star (filled/empty), location pin, clock, wallet/taka, bike/walk courier, eye show-hide, check, close | Global | One consistent stroke weight |
| Order-status icons ×6 (placed, accepted, preparing, ready, picked-up, delivered) | Tracking stepper, notifications | Also a red "cancelled" variant |
| Empty-state illustrations ×5: empty cart, no search results, no notifications, no available deliveries, no order history | S08, S10, S17, S15, S20 | Friendly, encourage the next action |
| Success assets: animated green check (Lottie/GIF), confetti burst | Verify, Confirmation, delivery completion | |
| Error/offline illustration | Network failures, 404 | Sad rickshaw or spilled plate motif |
| "Open/Closed" pills and "Sold out" ribbon graphics | Vendor cards, menu items | Can be pure CSS; listed for design parity |
| 4-digit PIN card background (dashed border style) | S12, S18 | |
| Category chip icons (snacks, meals, drinks, dessert) | Home filter chips | |
| Closing-screen background card | S22 | Warm gradient with subtle food doodles |


