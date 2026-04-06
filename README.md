# 🛡️ Shield Insurance – Power BI Dashboard

A comprehensive Power BI analytics dashboard for **Shield Insurance**, designed to track business performance across revenue, customer growth, sales channels, and age-group demographics.

---

## 📊 Dashboard Overview

The dashboard is structured across **4 pages**, each serving a distinct analytical purpose:

### 🏠 Home
A navigation hub that provides a brief description of each report page. Users can jump directly to any section via action buttons. It also includes a **Help & Support** section with contact information and a link to download the user guide.

---

### 📈 General View
A high-level snapshot of overall business health.

**Key Metrics (KPI Cards):**
- Total Revenue
- Total Customers
- Daily Revenue Growth
- Daily Customer Growth
- Last Month (LM) comparisons for all key metrics

**Visualizations:**
- **Monthly Revenue Trend** – Line chart tracking revenue over time
- **Monthly Customer Trend** – Line chart for customer count changes
- **Customer Segmentation Matrix** – Pivot table breaking down customers by City and Age Group
- **Policy Sales Breakdown by Channel** – Clustered column chart showing sales distribution across channels

**Filters / Slicers:**
- Age Group
- Policy ID
- Sales Mode
- Month-Year (Date)

---

### 🛒 Sales Mode Analysis
Focuses on how different sales channels (Online, Offline, Agent, etc.) perform over time.

**Visualizations:**
- **Monthly Customer Trend** – Line chart by sales mode
- **Channel-wise Revenue Contribution** – Donut charts showing revenue share per channel
- **Policy Performance by Channel** – Pivot table comparing policies across channels
- **City-wise Sales by Channel** – Pivot table for geographic breakdown
- **Sales Mode MoM Performance** – Ribbon chart showing month-over-month rank changes by channel

**Filters / Slicers:**
- Age Group
- Policy ID
- Sales Mode
- Month-Year (Date)

---

### 👥 Age Group Analysis
Deep dives into customer demographics to understand how different age segments behave.

**Key Metrics (KPI Cards):**
- Highest Revenue Age Group
- Average Premium Paid (All Age Groups)
- Average Popular Premium Plan

**Visualizations:**
- **Monthly Customer Trend by Age Group** – Line chart showing customer trends per age segment
- **Customer Count Comparison by Age Group** – Clustered bar chart
- **Avg. Settlement % and Premium Distribution by Age Group** – Pivot table
- **Policy Performance by Age Group** – Pivot table for policy breakdown
- **Age Group vs Sales Mode** – Pivot table cross-referencing demographics with channels

**Filters / Slicers:**
- Age Group
- Policy ID
- Sales Mode
- Month-Year (Date)

---

## 🗂️ Data Model

The report is built on a **star schema** with the following tables:

| Table | Type | Description |
|---|---|---|
| `fact_premiums` | Fact | Core transactional data including premium amounts and sales mode |
| `dim_customer` | Dimension | Customer details including Age Group |
| `dim_policies` | Dimension | Policy catalogue and identifiers |
| `dim_date` | Dimension | Date table with Month-Year (`mmm_yy`) field |

---

## 🔧 Filters Available Across Pages

All analytical pages (General View, Sales Mode Analysis, Age Group Analysis) share the same set of interactive slicers:

- **Age Group** – Filter by customer age segment
- **Policy ID** – Filter by specific insurance policy
- **Sales Mode** – Filter by distribution channel (Online / Offline / Agent, etc.)
- **Month-Year** – Filter by time period

---

## 🛠️ Tools & Technologies

- **Tool:** Microsoft Power BI Desktop
- **File Format:** `.pbix`
- **Theme:** Power BI CY26SU02 Base Theme

---

## 🚀 Getting Started

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone or download this repository.
3. Open `Shield_Insurance.pbix` in Power BI Desktop.
4. Explore the dashboard using the navigation buttons on the **Home** page.

---

## 📁 Repository Structure

```
📦 shield-insurance-dashboard
 ┣ 📊 Shield_Insurance.pbix    # Main Power BI report file
 ┗ 📄 README.md                # Project documentation
```

---

## 📬 Support

For questions or assistance, refer to the **Help and Support** page within the dashboard, which includes direct contact details and a downloadable user guide.

---

> **Note:** This dashboard is intended for internal business analysis. Ensure data connections are updated to point to your live data source before publishing to Power BI Service.
