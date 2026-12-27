# AI & ML Jobs Analysis | Power BI Dashboard

An interactive **Power BI dashboard project** exploring job-market patterns across Artificial Intelligence and Machine Learning roles. The report analyzes job postings by role, company, experience level, location, salary, remote-work arrangement, and skill requirements.

The dashboard is organized into four report pages: **Overview**, **Company & Role Insight**, **Location Insight**, and **Skill & Hiring Insight**.

> **Project file:** `Jobs Case Studyt.pbix`  
> **Tool:** Microsoft Power BI  
> **Report pages:** 4

---

## Table of Contents

- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Key Performance Indicators](#key-performance-indicators)
- [Dashboard Pages](#dashboard-pages)
- [Key Observations](#key-observations-from-the-dashboard)
- [Filters and Interactivity](#filters-and-interactivity)
- [Tools and Skills](#tools-and-skills)
- [Project Structure](#project-structure)
- [How to Use the Project](#how-to-use-the-project)
- [Business Value](#business-value)
- [Data and Metric Notes](#data-and-metric-notes)

---

## Business Problem

The Artificial Intelligence and Machine Learning job market includes a wide range of roles, skills, experience requirements, salary levels, locations, and work arrangements. Job seekers, recruiters, and workforce planners need a clear way to understand how these factors vary across the available job postings.

This project uses Power BI to explore questions such as:

- How many AI and ML job postings are represented in the report?
- What are the average and median salary levels?
- How does salary vary across experience levels and job titles?
- Which companies and countries appear in the job-posting data?
- How are jobs distributed across entry, mid, and senior experience levels?
- What remote, hybrid, and on-site work arrangements are represented?
- Which technical skills appear in the job data, and how does skill usage vary by experience level?
- How do job counts and salary measures differ by region, country, and city?

The goal is to transform job-posting data into an interactive report that makes employment and hiring patterns easier to explore.

## Project Objectives

1. Summarize the job market using high-level KPIs.
2. Compare job postings across companies, job titles, and experience levels.
3. Explore salary patterns across roles, seniority levels, and locations.
4. Examine remote, hybrid, and on-site work arrangements.
5. Identify the technical skills represented in the job data.
6. Provide interactive filters to support focused analysis by region, experience level, and time.
7. Present findings in a clear dashboard suitable for exploratory analysis and business discussion.

---

## Key Performance Indicators

The following values are visible on the supplied **Overview** screenshot. They represent the displayed report state and may change when filters are applied.

| KPI | Displayed value | Description |
|---|---:|---|
| Total Jobs | **10** | Total job postings represented in the displayed view |
| Average Salary | **93.40K** | Average salary measure |
| Median Salary | **102.50K** | Median salary measure |
| Average Salary by Experience | **92.33K** | Average salary measure shown for the experience analysis |
| Remote Job % | **10.00%** | Remote-job percentage displayed on the overview page |

The Skill & Hiring Insight page also displays **29** as the Sum of `skills_count` in its shown state.

---

## Dashboard Pages

### 1. Overview

This page provides a high-level summary of the AI and ML job market.

![AI and ML Jobs Report Overview](/Overview.png)

**Visuals included:**
- KPI cards for Total Jobs, Average Salary, Median Salary, Average Salary by Experience, and Remote Job Percentage.
- Total Jobs by Month Name.
- Experience Level distribution.
- Job Posted by Experience Level and work arrangement.
- Count of Country by City and Salary.

**Purpose:** Give users a quick understanding of the job-posting volume, salary measures, experience mix, and work-arrangement patterns.

### 2. Company & Role Insight

This page examines the companies and job roles represented in the dataset.

![Company and Role Insight](/Company%20and%20Role%20insight.png)

**Visuals included:**
- Company-wise jobs by experience level.
- Job Title versus Total Jobs and Experience Level.
- Country-wise average company rating.
- Remote Ratio versus Salary, Job Title, and Skill Usage.

**Purpose:** Explore how job opportunities and salary measures vary by company, job title, and experience level, while also examining the remote-work dimension.

### 3. Location Insight

This page focuses on geographic patterns in job postings and salary.

![Location Insight](/Location.png)

**Visuals included:**
- Region, Experience Level, and Year-Month filters.
- Country-wise Total Jobs treemap.
- Country, Total Jobs, and Average Salary visual.
- Geographic map showing location-related job information and remote-work categories.
- Region, Country, and City-wise Average Salary matrix, split by Entry, Mid, and Senior levels.

**Purpose:** Compare job opportunities and salary measures across geographic areas and experience levels.

### 4. Skill & Hiring Insight

This page explores technical skill usage and hiring patterns.

![Skill and Hiring Insight](/Skill%20&%20Hiring%20Insight.png)

**Visuals included:**
- Skill Name versus Usage by experience level.
- Skill usage comparison across Entry, Mid, and Senior levels.
- Job Title versus Average Salary and Seniority Level.
- Remote-work arrangement, Skill Name, and Salary treemap.
- Experience-wise Skill Count.
- Sum of Skills Count KPI.

**Skills visible in the report include:**
- Python
- SQL
- Machine Learning
- Deep Learning
- Cloud Computing
- Computer Vision
- Data Visualization
- NLP
- TensorFlow
- PyTorch

**Purpose:** Understand the technical skills represented in the job data and compare their usage across experience levels and work arrangements.

---

## Key Observations from the Dashboard

The following observations are based only on the values and labels visible in the supplied screenshots. They describe the displayed report state, not necessarily the full underlying dataset.

### Job market and salary
- The Overview page displays **10 total jobs**.
- The displayed average salary is **93.40K**, while the median salary is **102.50K**.
- Average Salary by Experience is displayed as **92.33K**.
- The remote-job percentage shown is **10.00%**.

### Experience and work arrangement
- The report compares Entry, Mid, and Senior experience levels.
- Work arrangements shown across the report include Remote, On-site, Hybrid, and Hybrid + Remote.
- The Overview page visualizes job postings by experience level and work arrangement.

### Geographic distribution
- The Location Insight page includes job locations such as the UK, USA, India, Canada, and Germany.
- The map and matrix allow geographic comparisons across regions, countries, and cities.
- The salary matrix separates Entry, Mid, and Senior salary measures.

### Skills and hiring
- The Skill & Hiring Insight page includes technical skills such as Python, SQL, Machine Learning, Deep Learning, NLP, Computer Vision, and Cloud Computing.
- Skill usage is compared across Entry, Mid, and Senior levels.
- The page displays a total skills count of **29** in the shown state.

These observations can guide further investigation into role demand, compensation, geographic distribution, work arrangements, and skill requirements.

---

## Filters and Interactivity

The report includes interactive filtering and exploration features.

| Filter or interaction | Purpose |
|---|---|
| Region | Focus on a geographic region |
| Experience Level | Compare Entry, Mid, and Senior roles |
| Year-Month | Explore job postings over time |
| Company and role visuals | Select companies or job titles to explore related measures |
| Country and location visuals | Investigate geographic job and salary patterns |
| Skill visuals | Explore skill usage and experience-level patterns |

The exact slicers and interactions available vary by report page. Users can select visual elements to explore cross-filtering and cross-highlighting behavior.

---

## Tools and Skills

**Tool used**
- Microsoft Power BI Desktop

**Power BI capabilities demonstrated**
- KPI cards
- Stacked column and bar charts
- Line charts
- Donut charts
- Treemaps
- Map visualizations
- Scatter/bubble charts
- Matrix and table visuals
- Slicers and interactive filtering
- Cross-filtering and cross-highlighting
- Dashboard layout and data storytelling

**Analysis skills demonstrated**
- Job-market analysis
- Salary analysis
- Experience-level comparison
- Geographic analysis
- Skill-demand exploration
- Remote-work analysis
- KPI reporting
- Translating business questions into dashboard visuals

> The supplied screenshots establish the report pages, displayed metrics, labels, and visual types described above. They do not independently establish the original data source, data-cleaning workflow, relationship design, or exact DAX formulas, so those implementation details are not assumed in this README.

---

## Project Structure

```text
AI-ML-Jobs-Analysis/
│
├── Jobs Case Studyt.pbix
├── README.md
│
└── assets/
    ├── Overview.webp
    ├── Company and Role insight.webp
    ├── Location.webp
    └── Skill & Hiring Insight.webp
```

---

## How to Use the Project

1. Download or clone this repository.
2. Open `Jobs Case Studyt.pbix` using **Microsoft Power BI Desktop**.
3. Navigate through the four report pages:
   - Overview
   - Company & Role Insight
   - Location Insight
   - Skill & Hiring Insight
4. Use the available filters to explore region, experience level, and year-month.
5. Select chart elements to investigate related job, salary, company, location, and skill measures.

---

## Business Value

This dashboard can support job-market exploration by helping users:

- Monitor job-posting and salary KPIs.
- Compare salary measures across roles and experience levels.
- Explore geographic differences in job opportunities and compensation.
- Understand the work arrangements represented in job postings.
- Review the technical skills appearing in the dataset.
- Investigate hiring patterns through interactive filters and visual comparisons.

**Potential users and applications**
- Job seekers exploring roles, skills, and salary patterns.
- Recruiters reviewing role and skill trends.
- Workforce planners examining geographic and experience-level patterns.
- Analysts building an exploratory view of AI and ML employment data.

The dashboard is an exploratory reporting tool. The displayed results should be interpreted in the context of the dataset's coverage, definitions, and size.

---

## Data and Metric Notes

- This README is based on the supplied Power BI report screenshots and the `.pbix` project file.
- The original dataset name, source URL, refresh date, and data dictionary were not visible in the screenshots. Add these details if available.
- The Overview screenshot displays **10 total jobs**. This is a small displayed count, so avoid generalizing the results to the entire AI/ML job market without checking the full dataset.
- Salary values are displayed in abbreviated form (for example, `93.40K`). The currency, salary period (annual/monthly), and unit should be confirmed from the underlying data before making external comparisons.
- The exact definitions of Remote Job %, Average Salary by Experience, and `skills_count` should be checked in the Power BI model before using them for formal reporting.
- Some visual labels are truncated in the screenshots; this README uses only labels that can be read with reasonable confidence.

---

**If you find this project useful, feel free to star the repository.**
