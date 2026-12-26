# Exploratory Data Analysis on Terrorism

In this project I did Exploratory Data Analysis (EDA) on a global terrorism dataset to find out the **hot zones of terrorism**, which means the countries, regions, years, targets and attack methods that appear the most in the data.

## Dataset

- File: `data.csv` (Global Terrorism Database, 1970 onwards)
- Size: **181,691 rows and 135 columns**
- It has information like country, region, state, city, attack type, target type, weapon type, group name, year, month, day and many more.

The file has to be read with `encoding='iso-8859-1'`, otherwise pandas gives an error.

> The dataset is not included in this repo because of its size. Download it and keep it at `./Dataset/data.csv`.

## Columns used

Out of 135 columns I kept only the 12 that were needed for the analysis and renamed them to make them easier to use:

New name           | Original column
Year, Month, Day   | iyear, imonth, iday
Country            | country_txt
Region             | region_txt
State              | provstate
City               | city
Attack_type        | attacktype1_txt
Target_type        | targtype1_txt
Target_subtype     | targsubtype1_txt
Gang_name          | gname
Weapon_type        | weaptype1_txt

## Steps I followed

1. Imported the libraries and loaded the data
2. Checked the shape, columns and datatypes
3. Renamed the important columns and selected only the required ones
4. Handled missing values
   - `Target_subtype` filled with `others`
   - `State` and `City` filled with `Unknown`
5. Shortened the long label "Vehicle (not to include vehicle-borne explosives...)" to `Vehicle`
6. Checked the unique values and the top 10 values of each column using `value_counts()`
7. Made count plots with Seaborn to find the trends and patterns
8. Wrote down the results

## Key findings

**Top countries by number of attacks**

Country     | Attacks
Iraq        | 24,636
Pakistan    | 14,368
Afghanistan | 12,731
India       | 11,960
Colombia    | 8,306

**Top regions:** Middle East & North Africa (50,474) is first and South Asia (44,974) is second.

**Other observations**
- Bombing/Explosion is the most common attack type (88,255 attacks), followed by Armed Assault.
- Explosives (92,426) and firearms (58,524) are the most used weapons.
- Private citizens & property are the most common target, then military and police.
- Baghdad is the most affected city, then Karachi.
- The most active known groups are the Taliban, ISIL, Shining Path and Al-Shabaab. For a very large number of attacks (82,782) the group name is "Unknown".
- The number of attacks was highest around 2014 and 2015, and started going down after that.
- Attacks are spread almost evenly over all the months and days.

## Visualizations

The notebook has count plots of attacks by:
- Weapon type
- Year, month and day
- Country and region
- Target type and attack type

## Tools used

- Python
- Pandas and NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## How to run

1. Clone this repo
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Install the libraries
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Put the dataset at `Dataset/data.csv`
4. Open the notebook and run all the cells
   ```bash
   jupyter notebook Exploratory_Data_Analysis_on_Terrorism.ipynb
   ```

## Project structure

```
├── Dataset/
│   └── data.csv
├── Exploratory_Data_Analysis_on_Terrorism.ipynb
└── README.md
```

## What I learned

- How to clean and prepare a big dataset (135 columns) for analysis
- How to use `value_counts()` and count plots to find patterns quickly
- That "Unknown" values can be a big part of real-world data and need to be handled carefully

## Limitations and future work

- The analysis counts the number of attacks only. Casualties (killed/wounded) were not analysed.
- Month and day have some `0` values in the data (when the exact date is not known), which can slightly affect the month/day plots.
- Next I want to add a world map of the attacks, year-wise trends for each region, and an interactive dashboard.
