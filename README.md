# ETL Pipeline Through Web Scraping and API Calling

## Project Overview

This project demonstrates the implementation of an **ETL (Extract, Transform, Load) pipeline** using Python, web scraping techniques, and API integration.

Data is collected from four different websites through web scraping and one weather forecasting API. The extracted data is cleaned, transformed, and loaded into an online Supabase PostgreSQL database using the **APPEND** method.

## Project Objectives

- Extract real-world data from multiple websites and an API.
- Perform data cleaning and transformation using Python.
- Store structured data in an online Supabase database.
- Understand and implement the complete ETL workflow.
- Verify successfully loaded records in the database.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Requests | HTTP requests |
| BeautifulSoup | Web scraping |
| Pandas | Data cleaning and transformation |
| SQLAlchemy | Database connectivity |
| PostgreSQL | Database |
| Supabase | Online database hosting |
| RapidAPI | Weather API integration |
| GitHub | Version control and project repository |

## Project Tasks

### Task 1: Watches for Men – Just Watches
**Method:** Web Scraping

Data extracted:
- Product Title
- Brand Name
- Review Count
- Star Rating
- Price

Transformations:
- Renamed columns.
- Converted review counts and prices into numeric formats.
- Converted star ratings into numeric values.
- Removed duplicate records.

Database table: `justwatches_products`

### Task 2: Second-Hand Furniture – SecondHandBazaar
**Method:** Web Scraping

Data extracted:
- Product Title
- Price in Rupees
- Address
- Uploaded Time
- Category

Transformations:
- Standardized column names.
- Cleaned price values.
- Processed uploaded-time information.
- Removed duplicate records.

Database table: `secondhand_furniture`

### Task 3: Hotels in Chennai – OYO
**Method:** Web Scraping

Data extracted:
- Hotel Title
- Address
- Price
- Star Rating
- Rating Count

Transformations:
- Standardized column names.
- Converted prices into numeric values.
- Converted ratings and rating counts into appropriate numeric formats.
- Removed duplicate hotel records.

Database table: `oyo_hotels_chennai`

### Task 4: 5G Mobile Phones – Flipkart
**Method:** Web Scraping

Data extracted:
- Mobile Title
- Price
- RAM
- ROM
- Rear Camera
- Front Camera
- Battery Capacity
- Processor
- Warranty

Transformations:
- Standardized column names.
- Extracted numeric values from RAM, ROM and battery specifications.
- Converted prices and warranty values into numeric formats.
- Removed duplicate records.

Database table: `flipkart_5g_mobiles`

### Task 5: Weather Forecast – RapidAPI
**Method:** API Calling

Data extracted:
- City
- Latitude and Longitude
- Forecast Date and Time
- Temperature
- Feels-like Temperature
- Minimum and Maximum Temperature
- Pressure
- Humidity
- Dew Point
- Weather Description
- Cloudiness
- Wind Speed and Direction
- Visibility
- Probability of Precipitation
- Rainfall

Transformations:
- Converted date and time into datetime format.
- Converted weather measurements into numeric formats.
- Removed duplicate city and forecast records.
- Removed records with missing city or datetime values.

Database table: `weather_forecast`

## ETL Architecture

The project follows three major stages:

1. **Extraction:** Collecting data from websites using Requests and BeautifulSoup, and retrieving weather data through RapidAPI.
2. **Transformation:** Cleaning, formatting, converting data types, standardizing column names, and removing duplicates using Pandas.
3. **Loading:** Loading the transformed datasets into Supabase PostgreSQL tables using SQLAlchemy with APPEND mode.

## Database

Supabase is used as the online PostgreSQL database.

Each task has a separate database table. Data is inserted using the append method to retain existing records.

Database verification is performed using SQL SELECT queries.

## Project Folder Structure

```text
FDE-ETL-Project/
│
├── notebooks/
│   ├── 01_Just_Watches.ipynb
│   ├── 02_Second_Hand_Furniture.ipynb
│   ├── 03_OYO_Hotels_Chennai.ipynb
│   ├── 04_Flipkart_5G_Mobiles.ipynb
│   └── 05_Weather_Forecast_API.ipynb
│
├── screenshots/
│   ├── extraction/
│   ├── transformation/
│   └── supabase/
│
├── README.md
└── .gitignore
```

## How to Run the Project

1. Open the required Jupyter Notebook in Google Colab.
2. Install the required Python libraries.
3. Configure Supabase database credentials and RapidAPI keys securely using Colab Secrets.
4. Execute the extraction cells.
5. Execute the transformation cells.
6. Execute the loading cells to insert records into Supabase.
7. Verify the loaded records using SQL queries.

## Conclusion

This project demonstrates the practical implementation of ETL pipelines using web scraping and API integration. It covers data extraction from multiple sources, data transformation using Python, and loading structured datasets into an online Supabase PostgreSQL database.

The project provides hands-on experience with data engineering concepts, Python libraries, API integration, database connectivity, and cloud-based data storage.

---

**Project:** Foundations of Data Engineering (FDE)  
**Project Title:** ETL Pipeline Through Web Scraping and API Calling  
**Repository:** FDE-ETL-Project
