# 🌍 Countries in the World by Population (2026) – Web Scraping Project
📌 Project Overview:

This project extracts the latest population data (2026) for all countries from Worldometer using Python web scraping techniques.
The data is cleaned and exported into an Excel file for further analysis.

🔗 Source Website: https://www.worldometers.info/world-population/population-by-country/

🎯 Project Objectives:

Scrape real-time population data from a public website.
Extract structured tabular data using BeautifulSoup.
Store the extracted data in a Pandas DataFrame.
Export the dataset to an Excel file for analysis.

🛠️ Tools & Technologies Used:

Python

requests → To send HTTP requests

BeautifulSoup → To parse HTML content

pandas → To structure and clean data

Excel → To save final dataset

📊 The dataset includes:

Country (or dependency),
Population 2026,
Yearly Change,
Net Change,
Density (P/Km²),
Land Area (Km²),
Migrants (net),
Fertility Rate,
Median Age,
Urban Population %,
World Share

⚙️ How It Works

Send a request to the webpage using requests.
Parse HTML using BeautifulSoup.
Locate the main population table.
Extract column headers dynamically.
Loop through table rows and extract country data.
Store data in a Pandas DataFrame.
Export the dataset to Excel

💡 Key Skills Demonstrated

Web Scraping

HTML Parsing

Data Extraction

Data Cleaning

Data Export (Excel)

Working with Structured Web Data

