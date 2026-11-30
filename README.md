# Destination Change - Streamlit Package

## Main files
- destination_change_streamlit_app.py - Streamlit entry point
- destination_change_unified_flow.py - backend logic
- requirements.txt - dependencies

## New Firm Target behavior
Priority Mode = FIRM now supports a warehouse-level Firm Target.
- Target < Original Firm: reduce Firm from the warehouse using SS% highest first, then redistribute PCS to eligible same-item warehouses.
- Target = Original Firm: no Firm redistribution for that warehouse.
- Target > Original Firm: add Firm to the warehouse using lowest SS% recipient logic, funded by eligible donor warehouses with higher SS%.
- Existing Hard Lock / HB / Priority Rank / Sequential Firm Waterfall behavior remains in place.


## PSW Calendar Mapping Guard
- PSW weekly columns contain mm/dd only. Year is anchored to the selected Target/Firm PO Week.
- December to January rollover increments the calendar year by +1 (for example 12/26/2026 -> 1/2/2027).
- A safety guard validates that every adjacent PSW week maps to exactly 7 calendar days. If not, the flow stops with a clear calendar-mapping error instead of silently assigning the wrong year.
