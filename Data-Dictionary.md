# Source Data
For the most up to date and specific information on source tables please visit the [Mount Sinai Data Portal](https://data.mountsinai.org/p/mshs-plp) and navigate to the glossary. From the glossary select the "Section" dropdown and enter the table name to learn more about any column in the dataset. The business owner of that data can be reached out to for any clarifications.

## MSX_IP_OUTPUT
Hospital Inpatient Longitudinal Billing Data Mart - at the hospital encounter level, meaning one row per encounter. Developed by the Enterprise Analytics Team in collaboration with Enterprise Decision Support.

## OE_CHARGE_DETAIL
Inpatient charge detail table. This table provides billing detail for encounters. Encounters are then able to be linked back to the main encounter table (MSX_IP_OUTPUT). The main charges of interest for this project are bed charges which allow the simulation to trace patient movement throughout the health system day to day. In future work, the model will look to incorporate charges for ancillary services such as Radiology, Lab and Pharmacy to simulate demand in these areas.

## Nursing Finance Dashboard - Census Summary
[Tableau Dashboard](https://tableau.mountsinai.org/#/workbooks/13975/views) authored by Juliet Montague. This project leverages the census summary dashboard which provides unit capacity by day and allows us to align with nursing's internal definitions of unit type.
### DASHBD_USER.CLARITY_DEP_REF
This is an underlying mapping table within the nursing finance dashboard that allows us associate IP units with their service grouping (unit type) as defined by nursing to ensure alignment with how IP units are defined.