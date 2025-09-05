# GTC ML Project 1 - Hotel Bookings

This project explores and cleans the **Hotel Bookings dataset** as part of the GTC Machine Learning program.

## Repository Contents
- `project1.ipynb`: Jupyter/Colab notebook with full analysis and cleaning.
- `hotel_bookings.csv`: Dataset used.
- `README.md`: Project documentation.

## Steps Performed
1. **EDA**: Summary statistics, missing values, outlier detection.
2. **Data Cleaning**:  
   - Handled missing values (`company`, `agent`, `country`, `children`).  
   - Removed duplicates.  
   - Capped outliers in `adr`.  
   - Fixed data types.
3. **Feature Engineering**: Created `total_guests`, `total_nights`, `is_family`.  
   Encoded categorical variables (`meal`, `market_segment`).
4. **Data Preparation**: Removed leakage columns (`reservation_status`, `reservation_status_date`).  
   Split dataset into **train/test** sets.

## How to Run
1. Open the notebook in Google Colab or Jupyter.  
2. Run cells step by step to reproduce the analysis.  

---

**Author**: Ibrahim mohamed
  