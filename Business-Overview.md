## Problem Statement

Restaurants, cafés, and bars struggle with:
* Guest wait times for menus, orders, and staff attention
* Manual order workflows that delay kitchen/bar preparation
* Staff overload due to inefficient status tracking and communication
* Fragmented tools across menu management, staff access, and billing

---

## Our Solution: Bartender (Developed by MK2)
A modern, QR-based digital layer for table-centric hospitality. 

Every table becomes an interactive node where guests can:
* Scan a QR code to open a digital menu
* Place orders without waiting for staff
* Call staff or request the bill
* See real-time updates from the kitchen/bar

Meanwhile, staff and managers get:
* A clear overview of table statuses
* Instant notifications via SignalR and Redis
* Role-based access and accountability
* Menu/product management tailored to their place and business

---

## Target Users


| User        | Needs                                              |
| ----------- | -------------------------------------------------- |
| **Owner**   | Multi-place oversight, business subscription tiers |
| **Manager** | Staff control, menu edits, analytics               |
| **Waiter**  | Real-time order visibility, table actions          |
| **Guest**   | Scan → Order → Pay flow without installing apps    |

---

## Business Model

- **SaaS, multi-tenant** platform with centralized deployment
- Tiered subscriptions:
    - **Trial**: Time-limited onboarding
    - **Standard/Premium**: More tables, analytics, integrations
    - **Enterprise**: White-labeled, full control, plugin ecosystem
- Optional value-added modules (future):
    - Digital checkout & tips
    - Loyalty system
    - Custom analytics & dashboard export

---

## Go-to-Market Plan

- Start with cafés and bars in Zagreb (early adopters)
- Target cities with seasonal tourism (Croatian coast)
- Offer printed QR kits & onboarding packages at lower price
- Capture analytics insights to upsell tier upgrades
- Google Ads for visibility of public available parts

---

## SWOT Analysis

<table>
  <thead>
    <tr>
      <th colspan="2">SWOT Analysis</th>
    </tr>
    <tr>
      <th>Strengths</th>
      <th>Weaknesses</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Innovative and agile</strong><br>Small team can ship quickly and adapt fast</td>
      <td><strong>Limited resources</strong><br>Small budget, team multitasking, slower scaling</td>
    </tr>
    <tr>
      <td><strong>Local market focus</strong><br>Tailored for Croatian hospitality needs</td>
      <td><strong>Low brand recognition</strong><br>New name, untested by most customers</td>
    </tr>
    <tr>
      <td><strong>Lower operating costs</strong><br>Optimized infrastructure and tooling</td>
      <td><strong>MVP feature set</strong><br>Fewer features and integrations compared to veterans</td>
    </tr>
    <tr>
      <td><strong>Personal customer approach</strong><br>Direct support builds trust</td>
      <td><strong>Operational inexperience</strong><br>Limited exposure to scaling, legal, sales</td>
    </tr>
    <tr>
      <th colspan="2">Opportunities vs. Threats</th>
    </tr>
    <tr>
      <th>Opportunities</th>
      <th>Threats</th>
    </tr>
    <tr>
      <td><strong>Digital transformation</strong><br>Croatian SMEs adopting cloud/software fast</td>
      <td><strong>Big competitors</strong><br>Global SaaS players can enter local market easily</td>
    </tr>
    <tr>
      <td><strong>Lack of localized tools</strong><br>Many QR systems ignore Croatian specifics</td>
      <td><strong>Economic risk</strong><br>Inflation, budget cuts, new taxes may slow adoption</td>
    </tr>
    <tr>
      <td><strong>EU/startup funding</strong><br>Grants, incubators, cloud incentives available</td>
      <td><strong>Security & legal risks</strong><br>QR abuse, GDPR compliance, evolving laws</td>
    </tr>
    <tr>
      <td><strong>Scalable product</strong><br>Model can expand regionally or globally</td>
      <td><strong>Regulation changes</strong><br>New digital policies could affect delivery model</td>
    </tr>
  </tbody>
</table>


