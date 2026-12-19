# Mobile Delivery App — Manual QA Test Suite & Bug Report Portfolio

**Author:** Devandra Danish Anaqi Syazzan Pradipta  
**Location:** Sidoarjo, East Java, Indonesia  
**Focus:** Manual QA Testing | AI Data Evaluation (Native Indonesian) | Data & Operations Support  
**Contact:** devandradanishku@gmail.com | +62 882-0092-32885

---

## Overview

This repository demonstrates practical **manual QA testing**, **edge-case analysis**, and **structured defect reporting** modeled on real-world last-mile delivery mobile app workflows (order acceptance, GPS pin verification, failed-delivery SOP logging, and proof-of-delivery sync).

All examples are anonymized sample scenarios created for portfolio demonstration — no proprietary company data is included.

---

## Test Environment

- **Device:** Android Smartphone (Android 13/14)
- **Network Conditions Tested:** 4G Mobile Data, Unstable/Low-Signal Outdoor Zone, Wi-Fi
- **App Type:** Mobile Order Dispatch & Proof-of-Delivery Application (Sample)
- **Testing Approach:** Exploratory Testing, Functional Testing, Boundary/Edge-Case Validation

---

## Sample Test Cases (8 Scenarios)

| TC ID | Module | Test Scenario | Precondition | Expected Result | Type |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TC-01 | Order Fulfillment | Accept incoming instant delivery order within timer | Driver status is `Online` | Order moves to `Active`, route preview loads cleanly | Positive |
| TC-02 | Geolocation | Verify recipient map pin vs. written street address | Active order opened | App displays accurate pin matching street name and house number | Functional |
| TC-03 | Proof of Delivery | Upload PoD photo with valid camera permission | At recipient location | Photo compresses, previews cleanly, and attaches to order record | Positive |
| TC-04 | Proof of Delivery | Attempt to complete order **without** PoD photo | Active order at drop-off step | Submit button blocked; clear validation prompt displayed | Negative |
| TC-05 | Offline Handling | Mark delivery completed in low-signal area | Network temporarily drops | App caches PoD locally and syncs automatically once online | Edge Case |
| TC-06 | Failed Delivery | Log failed delivery attempt with mandatory reason code | Recipient unreachable | User selects reason code, adds note, status updates to `Pending Retry` | Positive |
| TC-07 | Input Validation | Submit failed-delivery note with Indonesian special characters/emojis | Reason code selected | Text saves cleanly without encoding corruption or app crash | Edge Case |
| TC-08 | Status Sync | Refresh order list after completing drop-off | Order marked `Completed` | Completed count increments once; order does not reappear as `Active` | Regression |

---

## Sample Bug Reports (3 Reproducible Defects)

### BUG-001: Order Status Reverts to "Active" After Completing Drop-Off on Weak 4G
- **Severity:** High | **Priority:** High | **Status:** Open (Sample)
- **Module:** Status Sync / Proof of Delivery
- **Environment:** Android 13, 4G (1–2 bars), App vSample 4.2
- **Steps to Reproduce:**
  1. Open an active delivery order in a low-signal outdoor area.
  2. Capture and attach a valid Proof-of-Delivery (PoD) photo.
  3. Tap **Complete Delivery**.
  4. Pull down to refresh the order list within 3–5 seconds.
- **Expected Result:** Order status transitions cleanly to `Completed` (or `Pending Sync` while offline) and cannot be submitted twice.
- **Actual Result:** Confirmation toast appears briefly, but pulling to refresh resets the order to `Active`, prompting the user to re-upload the PoD photo.
- **Impact:** Risks duplicate status submissions, delayed SLA tracking, and wasted driver time during peak delivery hours.

### BUG-002: Map Pin Defaults to Sub-District Center When Street Number Contains Slash (`/`)
- **Severity:** Medium | **Priority:** Medium | **Status:** Open (Sample)
- **Module:** Geolocation & Address Parsing
- **Environment:** Android 14, Stable 4G, App vSample 4.2
- **Steps to Reproduce:**
  1. Open an order whose address contains a block/house slash format (common in Indonesia, e.g., `Blok A2/14`).
  2. Tap **Navigate**.
- **Expected Result:** Geolocation parser resolves the exact housing block and opens navigation near the recipient's street.
- **Actual Result:** Address parser drops the segment after `/` and centers the map pin at the sub-district office/center several kilometers away.
- **Impact:** Increases misrouting, late deliveries, and manual address confirmations with recipients.

### BUG-003: Mandatory Note Field Allows Whitespace-Only Submission on Failed Delivery
- **Severity:** Low | **Priority:** Medium | **Status:** Open (Sample)
- **Module:** Failed Delivery Form Validation
- **Environment:** Android 13, Wi-Fi, App vSample 4.2
- **Steps to Reproduce:**
  1. Open an active order and select **Report Failed Delivery**.
  2. Choose any reason code (e.g., *Recipient Unavailable*).
  3. Enter only spaces (`"   "`) into the mandatory notes field.
  4. Tap **Submit Exception**.
- **Expected Result:** Form trims whitespace and blocks submission with `"Please enter a valid description"`.
- **Actual Result:** Submission succeeds with an empty/blank note saved in the backend log.
- **Impact:** Creates incomplete exception records, forcing support agents to manually follow up with couriers.

---

## Next Planned Additions
- **Postman API Collection:** Basic REST API status-code & JSON schema checks (GET/POST/PUT/DELETE).
- **SQL Practice Queries:** Filtering, `JOIN`, and data-validation queries for operational datasets.
- **AI Evaluation Samples (Indonesian):** Structured rubric-based evaluation notes comparing LLM responses in Bahasa Indonesia.
