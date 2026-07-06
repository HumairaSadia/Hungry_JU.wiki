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
