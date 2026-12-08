![Hotel Booking Demand Analysis](hotel-booking-demand-python.png)

# Hotel Booking Demand Analysis

End-to-end exploratory data analysis of about 119,000 hotel bookings from two hotels in Portugal (a Resort Hotel and a City Hotel, 2015 to 2017). The project answers 10 business questions for 5 stakeholders (General Manager, Revenue Manager, Marketing, Operations, Sales) and ends with 5 data-driven recommendations.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## What is in this repo

| File | Description |
|---|---|
| `Hotel_Booking_Demand__hamsahani.ipynb` | The full analysis notebook (setup, cleaning, 10 business questions, statistics, executive summary) |
| `Hotel Booking Demand Report.pdf` | An 8-page written report with the approach, findings and recommendations |
| `hotel-booking-demand-python.png` | The banner image at the top of this page |

## Business questions answered

1. What is the average lead time?
2. Which hotel type receives more bookings?
3. Which months have the highest reservations?
4. What factors affect cancellations (deposit type, lead time, market segment)?
5. Which countries generate the most bookings?
6. Which distribution channel generates the highest revenue?
7. How does length of stay affect ADR and cancellation rate?
8. Which room types are most in demand and most profitable?
9. Do special requests predict cancellation and loyalty?
10. How do repeat guests differ from first-time guests?

## Method

1. **Setup and loading:** downloaded the two source files (Resort and City hotel) and merged them into one DataFrame.
2. **Cleaning:** checked missing values (under 0.5%, removed), removed zero-night stays, ordered the month column chronologically.
3. **Feature engineering:** `total_nights`, `total_guests`, `total_revenue`.
4. **Analysis and visualization:** 10 business questions answered with Pandas groupby and Matplotlib/Seaborn charts.
5. **Statistics:** descriptive statistics, correlation heatmap and ADR seasonality.
6. **Executive summary:** KPIs and recommendations.

## Selected findings

- Lead time is right-skewed (mean above median), so the median is the more reliable "typical" value.
- The City Hotel receives more bookings than the Resort Hotel, and also has a higher cancellation rate.
- Cancellations rise with lead time and with prior cancellations, and fall as the number of special requests rises.
- Direct bookings show a higher ADR and a lower cancellation rate than TA/TO channels, which still drive the most revenue by volume.
- Repeat guests cancel less and prefer direct channels, but they are only about 3% of bookings.

## Recommendations

1. Add stricter deposit or confirmation policies for Online TA bookings with lead times above 90 days.
2. Use dynamic pricing in peak months (July and August).
3. Stimulate off-season demand with packages for high-value markets (UK, Germany, France).
4. Grow direct bookings to reduce dependence on travel agencies.
5. Build a simple loyalty program to capture repeat business.

## Run it yourself

1. Open the notebook in Jupyter or Google Colab.
2. Run all cells. The notebook downloads the dataset automatically with `kagglehub`.

## Data source

[Hotel Booking Demand Datasets](https://www.kaggle.com/datasets/pattae/hotel-booking-demand-datasets) on Kaggle (by pattae).

## Author

Hamsa Hani Elassal · [Portfolio](https://hamsa-elasaal.github.io/) · [LinkedIn](https://www.linkedin.com/in/hamsa-h-el-assal-881882213)
