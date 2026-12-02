# 🚗 Automobile Sales & Performance Analysis Dashboard | Tableau

## 📌 Project Overview

The **Automobile Sales & Performance Analysis Dashboard** is an interactive Tableau data visualization project designed to analyze automobile pricing, manufacturer performance, vehicle specifications, and fuel efficiency.

The project uses the Cars93 dataset to explore automobile market characteristics through KPIs, comparative charts, performance analysis, and interactive dashboard filters.

The dashboard helps users understand pricing differences across vehicle categories, compare manufacturer performance, and explore relationships between vehicle specifications such as horsepower, engine size, and fuel efficiency.

## 🎯 Project Objectives

- Analyze automobile prices across different vehicle categories.
- Compare average horsepower across manufacturers.
- Understand vehicle distribution by manufacturer and type.
- Analyze fuel efficiency for city and highway driving.
- Explore the relationship between horsepower and vehicle price.
- Compare engine size and horsepower.
- Identify pricing variations across automobile categories.
- Build an interactive Tableau dashboard for business analysis.

## 🛠️ Tools & Technologies

- **Tableau Desktop:** Dashboard development and data visualization.
- **Microsoft Excel / CSV:** Dataset management.
- **Data Analysis:** Exploratory data analysis and KPI calculations.

## 📂 Project Files

| File | Description |
|---|---|
| `Automobile Sales & Performance Analysis Dashboard.twbx` | Packaged Tableau workbook |
| `Cars93 (2).csv` | Automobile dataset |
| `README.md` | Project documentation |

## 📊 Dataset Information

The Cars93 dataset contains 93 automobile records and 28 columns covering vehicle pricing, manufacturer information, engine specifications, performance, dimensions, and fuel efficiency.

### Important Dataset Columns

| Column | Description |
|---|---|
| Manufacturer | Automobile manufacturer |
| Model | Vehicle model |
| Type | Vehicle category |
| Price | Vehicle price |
| Min.Price | Minimum vehicle price |
| Max.Price | Maximum vehicle price |
| Horsepower | Engine horsepower |
| EngineSize | Engine displacement |
| MPG.city | City fuel efficiency |
| MPG.highway | Highway fuel efficiency |
| Cylinders | Number of engine cylinders |
| DriveTrain | Vehicle drivetrain |
| Origin | USA or non-USA |
| Weight | Vehicle weight |
| Passengers | Passenger capacity |

## 📈 Dashboard Features & Visualizations

The Tableau workbook includes the following analytical worksheets:

### 1. KPI Cards
Displays important automobile performance indicators:
- Total Cars
- Average Price
- Average Horsepower
- Average City MPG

### 2. Manufacturer Analysis
- Average Horsepower by Manufacturer
- Average Price by Manufacturer
- Number of Cars by Manufacturer

### 3. Vehicle Category Analysis
- Average Car Price by Type
- Car Distribution by Vehicle Type
- Price Variation by Type

### 4. Performance Analysis
- Engine Size vs Horsepower
- Horsepower vs Price
- Fuel Efficiency Analysis
- MPG Difference by Type
- Horsepower per Liter

### 5. Pricing Analysis
- Price Distribution
- Average Price Comparison
- Price Variation Across Vehicle Categories

## 🎛️ Interactive Dashboard Features

The dashboard provides interactive filtering options:

- **Manufacturer Filter:** Analyze selected automobile manufacturers.
- **Vehicle Type Filter:** Compare Small, Compact, Midsize, Large, Sporty, and Van categories.
- **Origin Filter:** Compare USA and non-USA vehicles.
- **Maximum Price Filter:** Analyze vehicles within a selected price range.

Dashboard actions also allow users to explore data through selections and comparisons.

## 📌 Key Performance Indicators (KPIs)

| KPI | Calculation |
|---|---|
| Total Cars | COUNT of vehicle records |
| Average Price | AVG(Price) |
| Average Horsepower | AVG(Horsepower) |
| Average City MPG | AVG(MPG.city) |
| Average Highway MPG | AVG(MPG.highway) |
| Horsepower per Liter | Horsepower / EngineSize |
| MPG Difference | MPG.highway - MPG.city |

## 💡 Business Insights

1. The dataset contains 93 automobile records from 32 manufacturers.
2. Midsize vehicles represent the largest vehicle category, with 22 records.
3. Small vehicles have the lowest average price among the six

📁 Repository Structure

Automobile-Sales-Performance-Analysis/
│
├── Automobile Sales & Performance
│   Analysis Dashboard.twbx
│
├── Cars93 (2).csv
│
└── README.md

🚀 How to Run the Project

Clone or download the GitHub repository.

Install Tableau Desktop or Tableau Reader.

Open the packaged workbook (.twbx) in Tableau.

If required, reconnect the data source to Cars93 (2).csv.

Open the Automobile Performance & Price Analysis dashboard.

Explore the KPIs, visualizations, and interactive filters.

📚 Skills Demonstrated

Tableau Dashboard Development

KPI Creation

Data Visualization

Calculated Fields

Data Analysis

Manufacturer Performance Analysis

Automobile Price Analysis

Fuel Efficiency Analysis

Interactive Filters and Dashboard Actions

Business Insights and Reporting


