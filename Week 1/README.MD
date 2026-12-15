# Week 1 – Canadian Institution Data

## Project Overview

**Project:** Canadian Postsecondary Institution Directories and Enrollment Sources  
**Internship:** Swatcloud / NexGenKlick – College Outreach Analytics  
**Role:** Intern 2 – Canadian Institution Data  
**Program:** Data Analytics and Artificial Intelligence – Herzing College

## 1. Objective

The objective of Week 1 was to identify authoritative Canadian postsecondary institution directories, provincial and territorial registries, and Statistics Canada enrollment sources. The work also involved exploring a practice dataset and conducting preliminary data-quality checks.

## 2. Work Completed

- Identified Statistics Canada postsecondary enrollment tables and relevant provincial and territorial education department websites.
- Prepared a Canadian institution source map to guide future data validation and collection.
- Loaded and explored a practice dataset using Python and Pandas.
- Filtered and examined 300 Canadian practice records.
- Reviewed institution categories and geographic distribution.
- Conducted preliminary checks for duplicate institution IDs, duplicate names, and missing values.
- Prepared provincial summary tables and exported cleaned and summarized datasets.
- Developed an initial analytics dashboard concept.

## 3. Data Sources Identified

- Statistics Canada Table 37-10-0277-01.
- Statistics Canada Table 37-10-0086-01.
- Statistics Canada Table 37-10-0018-01.
- Provincial and territorial education department websites.
- Official institution directory and registry starting points.

These sources are documented for further review and validation. Their inclusion in the source map does not mean that all records have been extracted or integrated.

## 4. Initial Dataset and Quality Checks

| Metric | Result |
|---|---:|
| Canadian practice records | 300 |
| Duplicate institution IDs | 0 |
| Duplicate institution names | 0 |
| Missing values | 0 |
| Jurisdictions represented | 6 |
| Missing jurisdictions | 7 |

## 5. Data Limitations

**Important:** The 300 institution records are simulated practice data. Institution names and associated records must not be interpreted as verified real-world Canadian institutions.

The source map is an initial discovery document. Further work is required to validate official institution records, extract available enrollment information, confirm source coverage, and document missing jurisdictions.

## 6. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- CSV data files

## 7. Week 1 Deliverables

- `Intern2_Canadian_Institution_Data.ipynb` – Jupyter Notebook.
- `Intern2_Canadian_Institution_Data.html` – HTML export.
- `Week1_Canadian_Institution_Source_Map.docx` – Canadian source map.
- `canadian_institution_summary.csv` – Provincial and institution-type summary.
- `canadian_institutions_clean.csv` – Cleaned Canadian practice dataset.

## 8. Next Steps

- Review and validate provincial and territorial institution registries.
- Examine Statistics Canada table dimensions, reporting periods, and methodology.
- Identify records that can be matched to authoritative sources.
- Document source IDs, reporting years, coverage gaps, and validation status.
- Continue developing the Canadian institution data pipeline.

---

*Prepared as part of the Swatcloud College Outreach Analytics Internship – Week 1.*
