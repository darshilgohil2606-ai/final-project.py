# final-project.py
# COVID-19 Data Analysis and Visualization

## 📌 Project Description
The COVID-19 Data Analysis and Visualization project is developed using Python. It analyzes global COVID-19 data, including confirmed cases, deaths, and recovered cases.

The project downloads historical COVID-19 datasets automatically from GitHub, processes the data using Pandas, and creates different graphical visualizations using Matplotlib and Seaborn.

## 🎯 Objectives
- Analyze global COVID-19 data.
- Display total confirmed cases, deaths, and recovered cases.
- Identify the top 10 countries with the highest confirmed cases.
- Identify the top 10 countries with the highest deaths.
- Understand relationships between COVID-19 data using a correlation heatmap.
- Represent data through different graphs.

## 🛠️ Technologies Used
- **Python:** Main programming language.
- **Pandas:** Data cleaning, processing, and analysis.
- **Matplotlib:** Creating graphs and visualizations.
- **Seaborn:** Creating correlation heatmaps.
- **Pathlib:** Managing files and folders.
- **Urllib:** Downloading COVID-19 datasets from the internet.

## 📂 Project Structure

```text
COVID-19-Data-Analysis/
│
├── main.py
├── confirmed.csv
├── deaths.csv
├── recovered.csv
│
└── graphs/
    ├── global_trends.png
    ├── top_10_countries.png
    ├── top_10_deaths.png
    └── correlation_heatmap.png
```

## 📊 Project Features

### 1. Download COVID-19 Data
Automatically downloads three CSV datasets:
- Confirmed Cases
- Deaths
- Recovered Cases

### 2. Global COVID-19 Trends
Displays a line chart showing global confirmed cases, deaths, and recovered cases over time.

### 3. Top 10 Countries by Confirmed Cases
Displays a horizontal bar chart showing the 10 countries with the highest reported confirmed cases.

### 4. Top 10 Countries by Deaths
Displays a horizontal bar chart showing the 10 countries with the highest reported deaths.

### 5. Correlation Heatmap
Displays the correlation between confirmed cases, deaths, and recovered cases across countries using Seaborn.

## 📦 Required Libraries

Install the required Python libraries using:

```bash
pip install pandas matplotlib seaborn
```

## ▶️ How to Run the Project

**Step 1:** Install Python on your computer.

**Step 2:** Install the required libraries.

**Step 3:** Open the project folder in VS Code.

**Step 4:** Open the terminal and run:

```bash
python main.py
```

**Step 5:** The program automatically downloads the CSV files if they are not already available.

**Step 6:** After successful execution, all graphs will be saved inside the `graphs` folder.

## 📈 Output Graphs

1. `global_trends.png` – Global COVID-19 trends.
2. `top_10_countries.png` – Top 10 countries by confirmed cases.
3. `top_10_deaths.png` – Top 10 countries by deaths.
4. `correlation_heatmap.png` – Correlation between COVID-19 statistics.

## ⚠️ Note
This project uses historical reported COVID-19 data from the Johns Hopkins University CSSE GitHub repository. The recovery dataset may be incomplete for later dates, so recovery statistics should be interpreted carefully.

## 👨‍💻 Conclusion
This project helps understand how Python libraries can be used for real-world data analysis and visualization. It provides a simple way to analyze COVID-19 statistics and represent important information through different types of graphs.

---

**Project Name:** COVID-19 Data Analysis and Visualization  
**Language:** Python  
**Project Type:** Data Analysis and Visualization


https://drive.google.com/file/d/17o9ommKfmllImn-jM-qYpEE9FebadwSE/view?usp=sharing
