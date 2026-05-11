# Hotel and Tourism Reservation System - Stored XSS via Booking Form

## Vulnerability Details

| Field | Details |
|-------|---------|
| **Title** | Hotel and Tourism Reservation System - Stored Cross-Site Scripting (XSS) |
| **CVE ID** | Pending Assignment |
| **Vendor** | code-projects.org |
| **Product** | Hotel and Tourism Reservation System |
| **Version** | 1.0 |
| **Vulnerability Type** | Stored Cross-Site Scripting |
| **CWE** | CWE-79 |
| **CVSS Score** | 8.3 (High) |
| **CVSS Vector** | CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:L |
| **Affected Endpoint (Injection)** | `/ht/tour.php` |
| **Affected Endpoint (Trigger)** | `/ht/admin/tour_reserves.php` |
| **Authentication Required** | No (injection) / Yes (trigger) |
| **Remote Exploitable** | Yes |

---

## Description

A stored Cross-Site Scripting (XSS) vulnerability exists in the tour booking functionality of Hotel and Tourism Reservation System 1.0. An unauthenticated attacker can inject arbitrary JavaScript into the booking form fields (name, contact details, etc.) at `/ht/tour.php`. The malicious payload is stored in the database without sanitization. When an administrator subsequently visits the tour reservations management page at `/ht/admin/tour_reserves.php`, the stored payload executes in the admin's browser context, enabling session hijacking, credential theft, or admin account takeover.

---

## Attack Chain
