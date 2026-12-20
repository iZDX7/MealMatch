# MealMatch

MealMatch is a data-science project examining food waste in a school canteen and how observed patterns may help inform food preparation and meal review.

## Problem

Canteen supervisors need to estimate appropriate daily preparation quantities. Comparing prepared and wasted food across meals and school days can help identify patterns worth reviewing. The analysis is descriptive and observational; it does not establish that any factor causes food waste.

## Data Question

> What factors are associated with higher food waste per student in the canteen, and how can they be leveraged to optimize preparation quantities and review meal types?

## Project Links

- **Website preview:** [MealMatch preview](https://id-preview--e5eebc11-385f-4f15-ba71-beb6c81549d5.lovable.app/)
- **Analysis notebook:** [MealMatch Canteen Food Waste (Google Colab)](https://colab.research.google.com/drive/1T0dccbSH1sfRUEFeD9SXQHzXtfdpL3Wa)
- **Project Drive folder:** [MealMatch Project](https://drive.google.com/drive/folders/1RNdsFUWrOdH5Xbdx5JJaz4bh_ucBDGRn)
- **Original data source:** [Canteen food waste Google Sheet](https://docs.google.com/spreadsheets/d/1RTmD55FbzxsmecX5Tmq-bhOc9wt6k1xjEJqzWzeaGA4/edit)

The website URL is a preview only and is not a source-code repository. Website source files are not currently included here. The Google Sheet is linked as the source; no dataset files are stored in this GitHub repository.

## Tools

The analysis notebook uses Python, pandas, NumPy, and Matplotlib, and is hosted in Google Colab.

## Data Handling and Limitations

The notebook preserves the original data and creates a separate cleaned working dataset. Its documented cleaning steps include removing three exact duplicate records, converting waste measurements to kilograms, standardizing meal-name spellings, and leaving missing temperature and rating values unimputed.

The record with `students_served = 2300` is retained. The notebook flags this value and treats the student count as missing only for analyses that require a valid student count; the other measurements in that record are retained. The dataset covers one canteen and a limited period, so findings should be interpreted cautiously and as associations rather than causal conclusions.

The supplied cleaned CSV and the notebook-generated cleaned output differ for the 2026-10-19 `food_wasted_kg` value (`12.01` versus `12.1`). This discrepancy has not been resolved. The cleaned CSV is therefore not included or represented here as an approved final dataset.

## Team

Group: **HADR**

The notebook identifies the following roles; member names are not available in the reviewed copy:

- Data Lead
- Data Analyst
- Website Designer
- Story and Poster Lead
