# CleverTap – Onboarding & Re-Engagement Lifecycle Campaign

## Project Overview

This is a practice project built to demonstrate foundational knowledge of **CleverTap**, a mobile marketing and customer engagement platform. The project simulates two real-world campaign flows for a fictional food delivery app called *QuickBite*:

1. **Onboarding Journey** – Guides new users through their first order experience
2. **Re-Engagement Campaign** – Wins back users who have gone inactive for 30+ days

---

## Platform & Features Used

| CleverTap Feature | Purpose |
|---|---|
| Event Tracking | Capturing user actions (App Opened, Order Placed, etc.) |
| User Segments | Grouping users by behaviour and properties |
| Journeys | Automated multi-step campaign flows |
| Push Notifications | Re-engaging users on mobile |
| Email Campaigns | Sending onboarding and re-engagement emails |
| In-App Messages | Showing contextual prompts inside the app |
| Campaign Goals | Measuring success (first order, return visit) |

---

## Campaign 1 – Onboarding Journey (3 Steps)

### Goal: Get new users to place their first order within 7 days

```
[User Signs Up / App Installed]
          |
          v
  [Step 1 – Day 0]
  Welcome Push Notification
  "Welcome to QuickBite! 🎉 Here's ₹100 off your first order."
          |
          v
  [Wait – 2 Days]
  Check: Has user placed an order? (Event: Order Placed)
          |
       [No] ──────────────────────────────────────────────────────────────
          |                                                               |
          v                                                          [Yes → Exit: Goal Met]
  [Step 2 – Day 2]
  Onboarding Email
  Subject: "Your ₹100 coupon is waiting, {{first_name}}!"
          |
          v
  [Wait – 3 Days]
  Check: Has user placed an order?
          |
       [No]                                                         [Yes → Exit: Goal Met]
          |
          v
  [Step 3 – Day 5]
  In-App Message (shown on next app open)
  "Don't miss out! Your welcome offer expires in 48 hours."
          |
          v
  [Exit Journey – Day 7]
```

---

## Campaign 2 – Re-Engagement Campaign (2 Steps)

### Goal: Bring back inactive users (no activity in 30+ days)

```
[User has not opened app in 30 days]
          |
          v
  [Step 1 – Day 30]
  Re-engagement Push Notification
  "We miss you, {{first_name}}! 🍕 Here's 20% off your next order."
          |
          v
  [Wait – 5 Days]
  Check: Has user opened the app? (Event: App Opened)
          |
       [No] ──────────────────────────────────────────────────────────────
          |                                                               |
          v                                                     [Yes → Continue to Email]
  [Step 2 – Day 35]
  Re-engagement Email
  Subject: "Last chance – your exclusive offer expires soon"
  Content: Personalised with user's last ordered cuisine
          |
          v
  [Exit – Mark as Churned if no response after 7 more days]
```

---

## Segment Definitions

See [`segment-definitions.md`](./segment-definitions.md) for detailed audience segment logic used in both campaigns.

---

## Sample User Event Data

See [`user-events-sample.csv`](./user-events-sample.csv) for sample event data showing how CleverTap tracks user actions across the app lifecycle.

---

## Campaign Flow Details

See [`campaign-flow-logic.md`](./campaign-flow-logic.md) for detailed step-by-step logic, trigger conditions, message content, and exit rules for both campaigns.

---

## Key Learnings

- Understood how CleverTap tracks **events and user properties** to build behavioural profiles
- Learned how to define **audience segments** using event-based and property-based conditions
- Practised designing **multi-channel journeys** combining Push, Email, and In-App messages
- Understood the role of **campaign goals** and how to measure onboarding and re-engagement success
- Learned the difference between **one-time campaigns** (re-engagement blasts) and **triggered journeys** (onboarding flows)
- Understood **suppression logic** to avoid messaging users who have already converted

---

## About This Project

This is a documentation and simulation project built as part of self-directed learning through the **CleverTap University Mobile Marketing Course**. All user data is fictional. No live CleverTap account was used.

**Tools used for documentation:** Markdown, CSV  
**Certification completed:** CleverTap University – Mobile Marketing Course
