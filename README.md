# MAT 301 Final Project — PPP Loans to New York Bodegas and Grocery Stores

**Author:** Mohammed Alkaifi

## Files
- `ppp_ny_bodega_loans.csv`: 7,479 Paycheck Protection Program (PPP) loans to New York convenience stores (NAICS 445120) and grocery stores (NAICS 445110). Borrower names and street addresses were removed.
- `HW4_PPP_NY_Bodega_Loans.ipynb`: Homework 4 milestone covering data gathering, cleaning, and wrangling.

## Source
U.S. Small Business Administration, *Paycheck Protection Program (PPP) FOIA* data (files dated September 30, 2024): https://data.sba.gov/dataset/ppp-foia

## Load the data
```python
import pandas as pd
url = "https://raw.githubusercontent.com/mokqamed/MAT301-final-project/main/ppp_ny_bodega_loans.csv"
df = pd.read_csv(url, dtype={"BorrowerZip": str, "ProjectZip": str, "ServicingLenderZip": str, "NAICSCode": str})
```
