# Segment Definitions – QuickBite CleverTap Project

## Overview

Segments in CleverTap are dynamic audience groups that update in real time based on user behaviour (events) and user properties. This document defines the 5 segments used across the Onboarding and Re-Engagement campaigns.

---

## Segment 1 – New Users (Onboarding Target)

**Segment Name:** `SEG_NEW_USERS`  
**Used In:** Onboarding Journey (Campaign 1)  
**Purpose:** Identify brand new users who have just installed the app and not yet placed an order

### Conditions

| Condition Type | Rule | Value |
|---|---|---|
| Event | Has done: **App Installed** | In the last **7 days** |
| Event | Has NOT done: **Order Placed** | Ever |
| User Property | **First Time User** | = True |

### Expected Behaviour
- A user enters this segment the moment they install the app
- They exit this segment automatically once they trigger **Order Placed**
- This is a **dynamic segment** — it updates in real time

---

## Segment 2 – Inactive Users – 30 Days (Re-Engagement Target)

**Segment Name:** `SEG_INACTIVE_30D`  
**Used In:** Re-Engagement Campaign (Campaign 2)  
**Purpose:** Identify users who were once active but have gone quiet for 30+ days

### Conditions

| Condition Type | Rule | Value |
|---|---|---|
| User Property | **Last Seen** | More than **30 days** ago |
| Event | Has done: **Order Placed** | At least **1 time** — Ever |
| Event | Has NOT done: **App Opened** | In the last **30 days** |
| User Property | **Unsubscribed** | = False |

### Expected Behaviour
- User enters this segment 30 days after their last app session
- If they return and open the app, they exit this segment
- Entry into this segment triggers the re-engagement campaign

---

## Segment 3 – Engaged Users (Loyal Base – Exclusion List)

**Segment Name:** `SEG_ENGAGED_USERS`  
**Used In:** Suppression list for re-engagement campaign  
**Purpose:** Identify highly active users to exclude them from re-engagement messaging (they don't need it)

### Conditions

| Condition Type | Rule | Value |
|---|---|---|
| Event | Has done: **App Opened** | At least **3 times** in the last **14 days** |
| Event | Has done: **Order Placed** | At least **1 time** in the last **30 days** |

### Expected Behaviour
- This segment acts as a suppression list
- If a user qualifies as Engaged, they are excluded from the Inactive campaign even if they meet basic inactivity criteria
- Protects the user experience of loyal customers

---

## Segment 4 – First Order Completed (Onboarding Goal Achieved)

**Segment Name:** `SEG_FIRST_ORDER_DONE`  
**Used In:** Journey exit trigger for Onboarding Campaign  
**Purpose:** Identify users who have successfully placed their first order (journey goal met)

### Conditions

| Condition Type | Rule | Value |
|---|---|---|
| Event | Has done: **Order Placed** | Exactly **1 time** — Ever |
| User Property | **First Time User** | = True |

### Expected Behaviour
- When a user places their first order, they join this segment
- CleverTap Journey Builder detects this and immediately exits the user from the Onboarding Journey
- The goal is marked as **Achieved** in campaign analytics

---

## Segment 5 – Churned Users (Long-Term Inactive)

**Segment Name:** `SEG_CHURNED_60D`  
**Used In:** Reporting and exclusion from all active campaigns  
**Purpose:** Identify users with very low probability of returning — to stop spending messaging budget on them

### Conditions

| Condition Type | Rule | Value |
|---|---|---|
| User Property | **Last Seen** | More than **60 days** ago |
| Event | Has NOT done: **App Opened** | In the last **60 days** |
| Event | Has NOT done: **Order Placed** | In the last **60 days** |

### Expected Behaviour
- Users in this segment are excluded from all active campaigns
- They may be targeted with a one-time "win-back" campaign once a quarter with a high-value offer
- This segment is also used for reporting to monitor overall app health (churn rate)

---

## Segment Summary Table

| Segment Name | Key Trigger | Used In | Type |
|---|---|---|---|
| SEG_NEW_USERS | App Installed, no order yet | Onboarding Journey | Dynamic |
| SEG_INACTIVE_30D | Last Seen > 30 days ago | Re-Engagement Campaign | Dynamic |
| SEG_ENGAGED_USERS | 3+ opens + 1 order in 30 days | Suppression List | Dynamic |
| SEG_FIRST_ORDER_DONE | First Order Placed | Journey Goal Exit | Dynamic |
| SEG_CHURNED_60D | No activity for 60+ days | Exclusion + Reporting | Dynamic |

---

## Notes

- All segments are **dynamic** — they update in real time as users trigger events or their properties change
- Segment logic is based on best practices from the **CleverTap University** Mobile Marketing Course
- All data is fictional and created for portfolio and learning purposes
