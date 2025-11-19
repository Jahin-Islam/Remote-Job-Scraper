🌍 Remote Job Market Analysis (Remote.co Scraper)

📋 Overview

This project performs an end-to-end analysis of the remote job market by scraping data from Remote.co. The goal was to aggregate job postings across various tech sectors, clean the noisy data, standardize salary information, and visualize trends regarding job demand and compensation.

The project is split into two distinct phases: Data Extraction (web scraping) and Data Analysis (cleaning and visualization).

📂 Project Structure

data-extraction.ipynb: The scraping engine. It handles HTTP requests, downloads HTML files locally to ensure data integrity, parses the DOM using BeautifulSoup, and exports raw data.

data-analysis.ipynb: The processing engine. It handles data cleaning (removing duplicates), feature engineering (salary normalization), and visualization.

raw-data.txt: (Generated) The intermediate CSV file containing the scraped raw data.

⚙️ Methodology

1. Data Extraction

We target specific job categories including Web Development, App Development, Data Scientist, Cloud Engineer, DevOps Engineer, and Cybersecurity Engineer.

The extraction process follows a two-step approach to ensure robustness:

HTML Mirroring: First, we download the raw HTML pages using requests and save them locally. This prevents data loss if the connection drops and minimizes load on the target server during parsing.

Parsing: We use BeautifulSoup to iterate through the local HTML files and extract:

Job Title & Time Posted

Company/Location

Work Type (Remote/Hybrid)

Employment Type (Full-time/Contract)

Salary Information (if available)

Note: During the scraping phase, approximately 300,000 data points were collected. However, due to pagination issues on the source website, significant duplication occurred. These were handled in the analysis phase.

2. Data Cleaning & Analysis

The raw data required significant preprocessing:

Deduplication: Reduced the dataset from ~300k entries to unique, distinct job postings.

Salary Normalization:

Converted various currencies (Euro, CAD) to USD.

Standardized pay frequencies (Hourly, Monthly) into an Annual Salary.

Extracted numerical bounds to create lower_range and upper_range columns.

Imputed missing salary values using the mean of their respective job categories.

📊 Key Insights

Based on the visualization logic in the notebooks:

Job Demand: "Data Scientist" roles currently show the highest volume of postings compared to other tech categories.

Salary Trends: Detailed analysis of average salary midpoints reveals distinct earning tiers between Cloud/DevOps engineering and standard Web Development roles.

Employment Type: The vast majority of listings are for Full-Time positions, with Contractor/Part-time roles being a minority in the remote sector.

🛠️ Technologies Used

Python

BeautifulSoup4: HTML Parsing.

Requests: HTTP Client.

Pandas / NumPy: Data Manipulation.

Seaborn / Matplotlib: Data Visualization.

Regular Expressions (Re): Salary string pattern matching.

🚀 How to Run

Clone the repository:

git clone [https://github.com/yourusername/remote-job-scraper.git](https://github.com/yourusername/remote-job-scraper.git)


Install dependencies:

pip install pandas numpy matplotlib seaborn requests beautifulsoup4
