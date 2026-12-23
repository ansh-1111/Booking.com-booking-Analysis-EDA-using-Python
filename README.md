# Hotel Booking Analysis | Python & pandas

**Python · pandas · Jupyter Notebook · Exploratory data analysis**

How does booking demand vary by season, hotel type and length of stay? This capstone project explores **119,390 records and 32 columns** from 2015–2017.

[Open the analysis notebook](Anshul___Hotel_Booking_Analysis.ipynb) · [Download the source workbook](Hotel%20Bookings%20Dataset%20%282%29.xlsx)

## Findings

| Observation from the analysis | What to investigate next |
| --- | --- |
| Roughly 60% of bookings were for the city hotel and 40% for the resort. | Compare room nights and revenue before making a capacity decision. |
| August had the most bookings and December the fewest. | Compare months with equal coverage across years and check the effect of cancellations. |
| About one quarter of stays were for one night. | Break down average daily rates by hotel type and length of stay. |

## Method

We used pandas to inspect missing values, correct data types, review duplicates and outliers, and derive fields for analysis. We then compared booking patterns across guest groups and examined cancellations and special requests.

**Interpretation.** Reservations measure booking demand. To estimate occupied room nights, exclude cancelled bookings and account for length of stay. An association between parking requests and cancellations does not establish causation.

## Reproduce the analysis

Open the hotel notebook in Jupyter or Colab. Update the original Drive path to your local dataset. The repository provides an Excel workbook, so use `pandas.read_excel` if loading it directly instead of a CSV export. Check the input dimensions before running the cleaning steps.
