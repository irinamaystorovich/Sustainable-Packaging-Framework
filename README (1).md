
# Technical Overview

This document outlines the technical aspects of the project focusing on the methodology, data collection, tools used, data analysis, and output generation.

## Methodology
This project implements a **systematic review process** to identify and analyze sustainable packaging solutions within the apparel and footwear industry.  
The process was carried out in **five key stages**:

1. **Planning the Search** – Defining criteria and data sources.  
2. **Executing the Search** – Using an automated Python web scraper to collect initial data.  
3. **Screening Records** – Filtering non-English and secondary sources.  
4. **Data Analysis** – Manual inspection and thematic clustering of data.  
5. **Synthesis & Reporting** – Generating final findings and framework.  

## Data Collection
- A **Python-based web scraper** was developed to gather data from official brand websites and sustainability reports.  
- The initial dataset included **574 websites**, later refined to **478 valid sources** after filtering.  
- Collected data included details on packaging materials, practices, and sustainability claims.

## Tools & Technologies
**Python Libraries:**
- `requests` and `BeautifulSoup` for web scraping.  
- `pandas` for data management and transformation.  
- `openpyxl` for Excel data handling.  

**Other Tools:**
- **Excel** – Used as the primary data storage format for manual review and annotation.

## Data Analysis
- **Thematic content clustering** was applied to group packaging practices into seven core sustainability strategies.  
- Two researchers conducted independent coding and reached consensus to ensure reliability.  
- Final thematic categories correspond to the **7R’s Framework**:  
  - Rethink  
  - Refuse  
  - Reuse  
  - Reduce  
  - Repurpose  
  - Recycle  
  - Rot (composting)

## Output
The project generates:
- **Cleaned and categorized datasets** in Excel/CSV format.  
- **Reports** summarizing the sustainable packaging strategies identified.  
- A **structured framework** for future application in sustainable packaging research.
