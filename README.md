# Denmark Hospital Utilisation Analysis (2017–2025)

An end-to-end Power BI portfolio project analyzing hospital utilisation patterns across six major Danish municipalities using official public health data from **Statistics Denmark (StatBank table SBR01)**.

## Dashboard Preview
![Report Overview](images/report1_report.png)

### Report Overview
* **Executive KPI Cards:** Displays `Total Population` (`2M` / `1,696,920` in the 2025 slice), `Hospitalised Patients` (`749K` / `749,253`), and overall `Hospitalisation Rate %` (`44.2%`). *(Note: `Total Population` represents the summed population count across the municipalities and age cohorts included in this StatBank `SBR01` extract rather than Denmark's full national census.)*
* **Hospital Utilisation by Sex:** Compact summary table comparing `Total Population`, `Hospitalised Patients`, and `Hospitalisation Rate %` across women (`49.1%`) and men (`39.0%`).
* **Hospitalised Patients by Year and Sex:** Stacked bar chart tracking patient volume (`0.42M` women, `0.33M` men in 2025) across years.
* **Hospitalisation Rate % by Age Group:** Horizontal bar chart highlighting demographic utilisation—from infants (`0 years` at `98.1%`) and seniors (`80–84 years` at `71.1%`, `85+` at `70.4%`) down to school-age children (`5–9 years` at `27.2%`).
* **Interactive Hierarchy Slicer (`Year, Region`):** Enables dynamic filtering across years (`2017–2025`) and Danish administrative regions.

---

## Data Preparation (Power Query)
* **Source & Geographic Scope:** Statistics Denmark (`SBR01` — Hospital utilisation by municipality, metric, age group, and sex, 2017–2025), scoped to six major Danish municipalities spanning all five administrative regions: **Copenhagen, Roskilde, Odense, Esbjerg, Aarhus, and Aalborg**.
* **Transformations:**
  * Promoted headers and cleaned raw table metadata rows.
  * Filled down hierarchical dimension labels (`Municipality`, `Metric`, `Age_Group`, `Sex`).
  * Unpivoted yearly columns (`2017`–`2025`) into a normalized `Year` column and `Persons` value column.
  * Cleaned non-numeric values and enforced strict data types (`Whole Number` and `Text`).

---

## Data Model
![Model View](images/report1_model.png)

* **Fact Table (`Fact_HospitalUtilisation`):** Contains yearly population and hospitalised patient counts across `Municipality`, `Metric`, `Age_Group`, `Sex`, and `Year`.
* **Dimension Table (`Dim_Municipality`):** Maps Danish municipalities (`Municipality`) to their parent administrative regions (`Region`).
* **Relationship:** One-to-many (`1:*`) on `Municipality` with single-direction cross-filtering from `Dim_Municipality` to `Fact_HospitalUtilisation`.
* **Measures Table (`_Measures`):** Dedicated container isolating all DAX calculations.

---

## Core DAX Measures
```dax
Total Population =
CALCULATE(
    SUM(Fact_HospitalUtilisation[Persons]),
    Fact_HospitalUtilisation[Metric] = "Total number of persons"
)

Hospitalised Patients =
CALCULATE(
    SUM(Fact_HospitalUtilisation[Persons]),
    Fact_HospitalUtilisation[Metric] = "All durations (number of persons with hospital stays)"
)

Hospitalisation Rate % =
DIVIDE([Hospitalised Patients], [Total Population])
```
