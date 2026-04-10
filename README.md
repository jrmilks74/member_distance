# Kettering SDA Family Giving Unit Distance Analysis

This script analyzes a church directory export to estimate how many **family giving units** live within specified distances of **Kettering Seventh-day Adventist Church**.

It was written to support a leadership question:

- How many family giving units are in the church overall?
- How many of those are local enough to realistically attend in person?

The script uses each household’s ZIP code, converts it to a ZIP centroid latitude/longitude, and calculates straight-line distance from the church using the **Haversine formula**.

---

## Purpose

The analysis is designed to produce counts such as:

- total family giving units
- family giving units within **50 miles**
- family giving units within **75 miles**
- optional distance bands such as:
  - 0–25 miles
  - 25–50 miles
  - 50–75 miles
  - 75–100 miles
  - 100+ miles

This gives leadership a more meaningful picture than simply counting members by state.

---

## Definitions

### Family giving unit
A **family giving unit** is defined as one unique `FamilyID`.

The directory may contain multiple people in the same household, but for this analysis each `FamilyID` is counted once.

### Local
For this analysis, “local” is defined by distance from the church:

- **within 50 miles**
- **within 75 miles**

These thresholds can be changed in the script.

---

## Church location

The church coordinates used in this analysis are:

- **Latitude:** `39.692724`
- **Longitude:** `-84.191001`

These correspond to:

**Kettering Seventh-day Adventist Church**  
3939 Stonebridge Rd  
Kettering, OH 45419

---

## Required files

The script expects two CSV files:

### 1. Church directory file
Example:

- `church_directory.csv`

This file should include at least:

- `FamilyID`
- `DefaultPostalCode`
- `StreetPostalCode`
- `MailPostalCode`

It may also include helpful reporting fields such as:

- `PrimaryContactFirstName`
- `PrimaryContactLastName`
- `DefaultCity`
- `DefaultStateProv`
- `DefaultCountry`

### 2. U.S. ZIP code reference file
Example:

- `uszips.csv`

This file should include at least:

- ZIP code column
- latitude column
- longitude column

The script assumes these are named:

- `zip`
- `lat`
- `lng`

If your ZIP reference file uses different column names, update the script accordingly.

---

## How the script works

### 1. Deduplicate to one row per family unit
The script keeps one record per `FamilyID`.

### 2. Choose the best available postal code
It uses postal code fields in this order:

1. `DefaultPostalCode`
2. `StreetPostalCode`
3. `MailPostalCode`

### 3. Clean ZIP codes
Because the directory contains a mix of formats, the script standardizes ZIPs by:

- converting values to character
- trimming whitespace
- treating blanks as missing
- extracting the first 5-digit ZIP from values such as:
  - `45458`
  - `45458-9711`

This allows ZIP+4 and plain ZIP formats to be handled consistently.

### 4. Join to ZIP centroid data
The cleaned 5-digit ZIP is joined to the ZIP reference file to get:

- latitude
- longitude

### 5. Calculate distance
The script computes distance from the church to the ZIP centroid using the **Haversine formula** in miles.

### 6. Classify distance bands
Each family unit is grouped into a band such as:

- 0–25 miles
- 25–50 miles
- 50–75 miles
- 75–100 miles
- 100+ miles
- Missing ZIP / unmatched ZIP

---

## Important limitations

### ZIP centroid distance is approximate
This script does **not** use exact street-level geocoding. It uses the geographic center of the ZIP code.

That means:

- distances are approximate
- some edge cases near thresholds may shift slightly
- results are still appropriate for church planning and leadership estimates

### Missing address data
Some family units may have:

- no address information
- incomplete address information
- international addresses
- postal codes that do not match the U.S. ZIP reference file

These households are placed in:

- `Missing ZIP / unmatched ZIP`

They are not included in radius-based local counts unless usable U.S. ZIP data exists.

### Distance is straight-line, not driving time
The Haversine formula measures “as the crow flies” distance, not road travel time.

A 75-mile radius is being used here as a practical approximation for members who may drive roughly an hour or somewhat more.

---

## Interpreting the results

The script supports several related but different questions.

### Total family giving units
This is the count of all unique `FamilyID`s in the directory.

### Local family units
These are family units within a chosen radius, such as:

- 50 miles
- 75 miles

### Remote but known households
Households beyond the local radius may still be active through:

- livestream participation
- Zoom Sabbath School classes
- hybrid church involvement

So “not local” does **not** necessarily mean “inactive.”

### Missing or unmatched households
Households with no usable address should usually be interpreted as a **data quality gap**, not automatically as inactive members. That said, in this directory many of those records appear to have no address information at all, and a few are international.

---

## Recommended reporting language

A good leadership summary is usually something like:

> We identified `N` total family giving units in the church directory.  
> Based on available ZIP-code location data, `X` family units live within 50 miles of the church and `Y` live within 75 miles.

If needed, you can add:

> Households without usable U.S. ZIP information were excluded from distance-based counts.

That wording is both clear and analytically honest.

---

## Example outputs

The script produces:

### `summary_counts`
A one-row summary table with fields such as:

- `total_family_units`
- `matched_zip_family_units`
- `unmatched_zip_family_units`
- `family_units_within_50_miles`
- `family_units_within_75_miles`
- `family_units_50_to_75_miles`
- `family_units_over_75_miles`

### `distance_bands`
A count of family units by band:

- 0–25 miles
- 25–50 miles
- 50–75 miles
- 75–100 miles
- 100+ miles
- Missing ZIP / unmatched ZIP

### `family_distance_analysis.csv`
An optional exported file listing each family unit with:

- cleaned ZIP
- ZIP centroid coordinates
- calculated distance
- radius flags such as `within_50` and `within_75`

---

## Example assumptions in this project

In this version of the analysis:

- the church location is fixed at Kettering SDA
- one `FamilyID` = one family giving unit
- ZIP+4 values are reduced to their 5-digit ZIP
- 50-mile and 75-mile thresholds are used as practical ministry planning cutoffs

---

## Dependencies

This script uses the **Tidyverse**.

Required package:

```r
library(tidyverse)
