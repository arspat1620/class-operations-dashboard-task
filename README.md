# Class Operations Dashboard (Power BI)

## Overview
An interactive Power BI dashboard for a chain of gyms and yoga studios. It tracks class start-time SLAs, delays and capacity, and is designed for a non-technical manager. As real operational data was unavailable, six months of class data (July to December 2026) was simulated in Python, with delay patterns built in by instructor and class type.

## Key Metrics
- **On-time rate:** share of classes that started within 5 minutes of the scheduled time.
- **SLA target:** 90% on-time (an assumed target, adjustable with a slider in the dashboard).
- **Fill rate:** total attendance divided by total available spots.
- **Average delay when late:** average minutes late among classes that missed the grace period.

## Dashboard Pages
**Overview**
- On-time rate and fill rate cards (the on-time card turns red below target and green at or above it)
- SLA gauge with an adjustable target slider
- Bar charts ranking instructors and class types by on-time rate
- Studio and date-range slicers that filter every visual

**Weekly:** on-time rate by week against the target line.

**Daily:** on-time rate by day. This view is noisy because each day has few classes, so it is best used for checking specific dates.

## Key Findings
- Only about 61% of classes started on time, well below the assumed 90% target.
- Spin (about 15% on time) and HIIT (about 36%) are the worst class types.
- Two instructors are far below the rest (about 13% and 23% on time), while others exceed 85%.
- The weekly on-time rate stays between roughly 50% and 70% with no improving trend, so the problem is persistent, not occasional.
- Fill rate is about 68%.
- One studio showed a much lower on-time rate, but this is explained by the instructors and class types scheduled there. Studio comparisons should be checked against the instructor and class-type charts before conclusions are drawn.

## Data Model
| Table | Purpose | Key columns |
|:--|:--|:--|
| `class_schedule` | The planned classes | class_id, class_name, class_type, instructor, studio, scheduled_start, duration_min, capacity |
| `sessions` | Each actual class occurrence | session_id, class_id, session_date, scheduled_start, actual_start, actual_end, attendance |

The tables are linked by `class_id` (one class, many sessions). Delay, late flag and week start are calculated columns, and the on-time rate, fill rate and average delay are DAX measures, so the dashboard always recalculates for whatever filter is applied.

## Repository Contents
- `class_operations_dashboard.pbix`: the Power BI dashboard
- `class_operations_data.ipynb`: the notebook that generates the simulated data

## Tools
Python, pandas, NumPy, Google Colab, Power BI Desktop, DAX

## How to Use
Open the `.pbix` file in Power BI Desktop. Click a studio to filter the page, drag the date slider to change the period, and move the Target slider to test a different SLA target. To regenerate the data, run the notebook and reload the two CSV files it produces.

## Limitations
The data is simulated, so the patterns reflect the rules used to generate it, and the 90% target is an assumption. The dashboard should be connected to real class records and the target agreed with the business before it is used for decisions.
