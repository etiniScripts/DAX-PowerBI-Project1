# DAX & Power BI Data Modeling (AdventureWorks)

## 📊 Project Overview

Clean analytical reporting starts with a well-structured data model. In this project, raw transactional and lookup tables from AdventureWorks were modeled into a classic **Star Schema**, followed by custom DAX expressions to flatten key attributes for reporting and standardize calendar hierarchies.

### Key Objectives
* **Star Schema Architecture:** Establish one-to-many (`1:*`) single-direction relationships between the central `Sales` fact table and four dimension tables (`Products`, `Region`, `Salesperson`, and `Date`).
* **Calculated Table Engineering:** Materialize an enriched analytical table combining transactional sales records with product color and fiscal year attributes across relationships.
* **Date Dimension Enrichment:** Expand the `Date` table (`1,461` rows spanning `2017–2020`) with standardized quarter and abbreviated month columns for time-intelligence slicing.

---

## 🗂️ Repository Contents

| File | Description |
| :--- | :--- |
| `dax-portfolio-showcase.pdf` | Visual slide deck walking through the schema design, DAX formulas, and model outputs |
| `Dax_Project_1.pbix` | Complete Power BI Desktop file containing the data model, relationships, and DAX expressions |
| `data.xlsx` | Source AdventureWorks workbook used to build the relational model |
| `assets/` | High-resolution screenshots of the Model View, Data View, and DAX formula bar |

---

## 🏗️ Data Model Architecture

The model centers on the **`Sales`** fact table connected via active one-to-many relationships to four lookup dimensions:
* **`Products`** (`ProductKey`) — Category, Subcategory, Product, Color, and Standard Cost
* **`Region`** (`SalesTerritoryKey`) — Region, Country, and Group
* **`Salesperson`** (`EmployeeKey`) — EmployeeID, Salesperson, Title, and UPN
* **`Date`** (`OrderDate` → `Date`) — Continuous calendar table (`1,461` daily records)

![Star Schema Model View](assets/01-star-schema.png)

---

## 🧮 DAX Implementations

### 1. Enriched Calculated Table (`Year Sales by Color`)
Uses `ADDCOLUMNS` paired with `RELATED` to traverse active many-to-one relationships from the `Sales` fact table into `Products` and `Date`, producing a materialized `3,616`-row table for multi-year color performance analysis:

```dax
Year Sales by Color = 
ADDCOLUMNS(
    Sales,
    "Color", RELATED(Products[Color]),
    "Year", RELATED('Date'[Year])
)
