# COVID-19 in Poland and Iran

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
How did COVID-19 cases grow in Poland, where I live, and Iran, where I come from?

- When were the biggest waves in each country?
- How are they different from Germany and Italy?

## 2. Data and source
[Johns Hopkins University CSSE](https://github.com/CSSEGISandData/COVID-19) (CC BY 4.0), 22 January 2020 to 9 March 2023. I kept only four countries.

## 3. Tools
R, dplyr, tidyr, ggplot2

## 4. What I did
- Changed the table from one column per day to one row per day.
- Calculated new cases per day and a 7-day average.
- Used a log scale for the first months, because the cases grow very fast.
- Compared deaths with reported cases.

## 5. What I found
**Waves:** Iran had its biggest wave in August 2021 (about 39,800 new cases a day) and Poland in February 2022 (about 49,100).

![Waves](images/waves.png)

**First months:** Poland reached 100 cases 17 days after Iran.

![First months](images/first_months.png)

**Deaths:** for every 100 reported cases about 1.9 people died in Iran and in Poland, but only 0.4 in Germany.

![Deaths](images/deaths.png)

## 6. What was tricky in this project
- The data has more than 1,100 columns, one for every day. `pivot_longer` turns it into a table that ggplot can use.
- Fewer cases are reported at weekends, so the daily line jumps up and down. A 7-day average makes it readable.

## 7. Limits
- These are reported cases. Countries that tested less look better in cases and worse in deaths per case.
- The populations are different, so the total numbers cannot be compared directly.

## 8. How to run it
Open `covid_poland_iran.ipynb` in Jupyter with the R kernel, or in Kaggle or Google Colab (choose the R runtime), and run all cells. It needs the packages ggplot2, dplyr, readr and tidyr.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).
