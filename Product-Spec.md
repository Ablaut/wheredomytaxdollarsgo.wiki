## 🧠 Overview

We’re building a simple, open-source website that tells people:

1. **How much is spent per person** in their location on government-funded services (e.g., education, infrastructure, public safety).
2. **Given how much they contribute in taxes**, what is the regional[still deciding] and federal tax allocation.

The goal is to **increase transparency and awareness** of public spending using real data and simple UI.

---

## 🎯 Goals

- Interactive map where you can click around for different geographies
- Show per-capita public spending in that area by category
- Estimate annual taxes paid (federal, state, local) based on typical income
- Visualize the spending/budget
- Link to data sources for transparency

---

## 🛠 Features / Functionality

| Feature              | Description                                                                 |
|----------------------|-----------------------------------------------------------------------------|
| Per-capita spending  | Pulls from government budget + census population                            |
| Tax estimate         | Based on user input                                                         |
| Breakdown UI         | Bar graph or pie chart of spending categories (health, education, etc.)     |
| Source citations     | Data source links on hover or below each value                              |

---

## 🧪 Non-Goals

- ❌ Personalized income/tax modeling
- ❌ Full audit of local taxes or fees
- ❌ Historical spending trends

---

## 🖼 Wireframes / Mockups

_TODO: Add low-fidelity mockups in Figma or draw basic layout_

**Rough layout:**
- Header with site name + description
- location dropdown
- Result section:
  - Spending per person: `[Health: $X] [Education: $Y]`
  - Estimated taxes: `[Federal: $X] [State: $Y]`
- Footer with data sources

---

## 📊 Data Needs

| Source                          | Use                                                 |
|----------------------------------|------------------------------------------------------|
| Census API                      | Population per ZIP                                   |
| IRS / state tax data            | Tax brackets + rates per state/ZIP                   |
| USASpending.gov / local budgets | Government spend per category by county/state        |
| BEA / BLS income data           | Median income for estimates                          |

---

## 📝 Open Questions

- What’s the best data source for localized government spending?
- How granular should we go geographically 
- Should we allow users to input income manually?

---
