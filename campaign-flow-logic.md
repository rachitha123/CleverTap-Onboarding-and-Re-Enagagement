# Campaign Flow Logic – Onboarding & Re-Engagement

## App Context

**App Name:** QuickBite (fictional food delivery app)  
**Platform:** CleverTap  
**Campaigns:** 2 (Onboarding Journey + Re-Engagement Campaign)  
**Channels Used:** Push Notification, Email, In-App Message  

---

# Campaign 1 – Onboarding Journey

## Overview

| Setting | Value |
|---|---|
| Campaign Type | Journey (Triggered / Automated) |
| Entry Trigger | Event: App Installed |
| Entry Frequency | Once per user |
| Campaign Goal | Event: Order Placed (within 7 days of install) |
| Goal Window | 7 days |

---

## Entry Criteria

- User triggers the **App Installed** event
- User property: **First Time User = True**
- Suppression: Exclude users who have already placed an order (edge case for reinstalls)

---

## Step 1 – Welcome Push Notification (Day 0)

**Send Time:** Immediately on journey entry  
**Channel:** Push Notification  
**Message:**

> **Title:** Welcome to QuickBite! 🎉  
> **Body:** Your first order is on us. Use code WELCOME100 for ₹100 off. Order now!  
> **CTA Button:** Order Now  
> **Deep Link:** quickbite://home  

**Personalisation:** None at this step (user is brand new, limited data available)

---

## Wait + Goal Check (Day 0 → Day 2)

- CleverTap waits **2 days** after Step 1
- **Goal Check:** Has the user triggered **Order Placed**?
  - **Yes →** User exits the journey. Goal marked as **Achieved**
  - **No →** User proceeds to Step 2

---

## Step 2 – Onboarding Email (Day 2)

**Send Time:** 2 days after App Install (if no order placed)  
**Channel:** Email  
**Subject Line:** Your ₹100 coupon is waiting, {{first_name}}!  
**Preview Text:** Don't let your welcome offer go to waste — order in minutes.

**Email Content Summary:**
- Personalised greeting: "Hi {{first_name}},"
- Reminder of the ₹100 welcome offer with coupon code
- 3 simple steps to place a first order (visual step guide)
- CTA Button: "Claim Your ₹100 Off"
- Social proof: "Join 5 lakh+ happy QuickBite customers"

**Personalisation Fields Used:**

| Token | CleverTap Property | Example Output |
|---|---|---|
| {{first_name}} | User Property: Name | "Hi Priya," |
| {{city}} | User Property: City | "Delivering in Bangalore" |

---

## Wait + Goal Check (Day 2 → Day 5)

- CleverTap waits **3 days** after Step 2
- **Goal Check:** Has the user triggered **Order Placed**?
  - **Yes →** User exits the journey. Goal marked as **Achieved**
  - **No →** User proceeds to Step 3

---

## Step 3 – In-App Message (Day 5)

**Send Time:** Triggered on next **App Opened** event after Day 5  
**Channel:** In-App Message  
**Format:** Full-screen interstitial with image  

**Message:**

> **Headline:** ⏰ Your welcome offer expires soon!  
> **Body:** Use WELCOME100 before it's gone. ₹100 off — only for first-time orders.  
> **Primary CTA:** Order Now  
> **Secondary CTA:** Remind Me Later  

---

## Journey Exit Rules

| Condition | Exit Type |
|---|---|
| User places an order at any step | Goal Achieved – Exit immediately |
| User reaches Day 7 without ordering | Journey ends – No further messages |
| User unsubscribes from push/email | Removed from all future steps |
| User uninstalls app | Suppressed from push; email steps continue |

---
---

# Campaign 2 – Re-Engagement Campaign

## Overview

| Setting | Value |
|---|---|
| Campaign Type | Segment-triggered Campaign |
| Trigger | User joins the "Inactive 30 Days" segment |
| Entry Frequency | Once every 90 days per user |
| Campaign Goal | Event: App Opened or Order Placed (within 12 days) |
| Goal Window | 12 days |

---

## Entry Criteria

- User property: **Last Seen** more than **30 days ago**
- User has placed **at least 1 order** historically (we know they were once active)
- Suppression: Exclude users who have unsubscribed from marketing communications

---

## Step 1 – Re-Engagement Push Notification (Day 30)

**Send Time:** When user enters the Inactive 30 Days segment  
**Channel:** Push Notification  
**Send Time Optimisation:** Use CleverTap's Intelligent Delivery (send at the user's historically most active hour)  

**Message:**

> **Title:** We miss you, {{first_name}}! 🍕  
> **Body:** It's been a while. Enjoy 20% off your next order — just for you.  
> **CTA Button:** See My Offer  
> **Deep Link:** quickbite://offers  

**Personalisation:**

| Token | Source | Example |
|---|---|---|
| {{first_name}} | User Property: Name | "We miss you, Arjun!" |

---

## Wait + Goal Check (Day 30 → Day 35)

- CleverTap waits **5 days** after Step 1
- **Goal Check:** Has the user triggered **App Opened** or **Order Placed**?
  - **Yes →** User exits. Goal marked as **Achieved (Re-engaged)**
  - **No →** User proceeds to Step 2

---

## Step 2 – Re-Engagement Email (Day 35)

**Send Time:** 5 days after push (if user still inactive)  
**Channel:** Email  
**Subject Line:** Last chance – your exclusive offer expires soon, {{first_name}}  
**Preview Text:** Come back and enjoy 20% off. We saved your favourites.

**Email Content Summary:**
- Personalised subject and greeting
- "We saved your favourites" section — shows the user's last ordered cuisine category
- Urgency messaging: offer expires in 48 hours
- CTA Button: "Claim 20% Off Now"
- Option to update communication preferences (reduce frequency instead of unsubscribing)

**Personalisation Fields Used:**

| Token | Source | Example Output |
|---|---|---|
| {{first_name}} | User Property | "Hi Rohit," |
| {{last_cuisine}} | Last event property from Order Placed | "Your favourite Chinese food is waiting" |
| {{last_order_date}} | Event property | "You last ordered on 20 Nov 2023" |

---

## Exit Rules

| Condition | Exit Type |
|---|---|
| User opens app or places order at any point | Goal Achieved – Exit immediately |
| User reaches Day 42 with no response | Marked as Churned – Exit journey |
| User unsubscribes | Removed and suppressed from future re-engagement |
| User opts for "fewer emails" | Frequency capped; not fully suppressed |

---

## Notes

- This campaign logic is based on best practices learned through the CleverTap University certification
- All user data and app scenarios are fictional, created for learning and portfolio demonstration purposes
- No live CleverTap account was used in this project
