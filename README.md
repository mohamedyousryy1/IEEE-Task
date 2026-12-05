# House Prices — Cleaning & EDA

Cleaning and exploratory data analysis of Indian house prices: **68,192 listings, 21 columns** (`house_prices1.csv.gz`).

## Files

- `House_Prices_Cleaned_EDA.ipynb` — the completed notebook: all 19 template steps executed, with code, outputs, and charts.
- `house_prices_cleaned.csv` — the cleaned dataset: **67,043 rows × 20 columns, 0 missing values, 0 duplicated rows**.

## What was cleaned

- Dropped useless columns: `Index`, `Dimensions` and `Plot Area` (100% empty), `Status` (single value), `Description` (repeats the title).
- `Amount (in rupees)`: parsed `Lac` (×100,000) and `Cr` (×10,000,000); `Call for Price` → NaN, then filled with the city median.
- `Price (in rupees)` (price per sqft): removed impossible values (0 or > 100,000); missing values filled with the median of the same city.
- `Carpet Area` / `Super Area`: one shared function converting sqft, sqyrd, sqm, marla, kanal, acre (and more) to sqft.
- `Floor` → `floor_number` + `total_floors` (`Ground` = 0); `Bathroom` / `Balcony`: `"> 10"` → 11; `Car Parking` → `parking_count` + `parking_type`.
- Categorical columns (`location`, `transaction`, `furnishing`, `facing`, `overlooking`, `society`, `ownership`): missing values filled with the mode or `"Unknown"`.

## Key findings

1. Prices are strongly right-skewed: median 5,022 rupees/sqft and 6.5M rupees total — the median describes a typical listing far better than the mean.
2. Mumbai is by far the most expensive city (median 20,923/sqft, ~4× the overall median), followed by New Delhi and Thane.
3. Bigger flats cost more: median amount rises from 2.7M rupees (1 bathroom) to 9.1M (3 bathrooms) to 20M (4 bathrooms).
4. Area looks unrelated to price only because of 12 absurd areas (up to 65M sqft); excluding areas above 10,000 sqft, the correlation is a strong 0.63.
5. Strongest price drivers: total amount, bathrooms, and BHK count.

## Run it

```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook House_Prices_Cleaned_EDA.ipynb
```
