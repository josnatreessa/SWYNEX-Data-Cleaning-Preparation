# SWYNEX Data Cleaning & Preparation: Udyam MSME Registrations, Kozhikode (Kerala)

Task 1 of the SWYNEX Technologies Data Analyst Internship (Data & AI). The goal was to take a raw public dataset, find its data quality problems, clean it, and document every change.

## Dataset

- **Source:** Open Government Data (OGD) Platform India, data.gov.in, "List of MSME Registered Units under UDYAM"
- **Filters used at download:** State = Kerala, District = Kozhikode
- **Downloaded on:** 27 November 2026 (the source is updated regularly, so a later download may differ)
- **Raw size:** 99,529 rows, 9 columns

**Raw columns:** LG_ST_Code, State, LG_DT_Code, District, Pincode, RegistrationDate, Enterprise Name, Communication Address, Activities

## Tool

Microsoft Excel (Power Query). Every step is recorded in the query's Applied Steps (see `power_query_steps_1.png` and `power_query_steps_2.png`).

## Problems found and how I fixed them

| Problem | What I did |
|---|---|
| Codes and pin codes stored as numbers | Changed LG State Code, LG District Code, Pin Code and NIC Code to **Text**, since they are identifiers, not quantities |
| Registration date format (dd-mm-yyyy) | Set the type to **Date** using the English (India) locale |
| Blank rows and rows not suitable for analysis | Removed them with row-filter and blank-row steps in Power Query |
| Extra spaces and invisible characters in text | Applied Trim and Clean, and replaced double spaces with single spaces in Enterprise Name |
| Inconsistent capitalization (for example EXACT SYSTEM, Biju K, pulari bakes) | Applied Capitalize Each Word to Enterprise Name |
| Duplicate records | Removed rows that were identical across all columns |
| Activities stored as JSON-style text | Parsed the JSON and extracted **Activity Description**, **NIC Code** and **Number of Activities** (see below) |
| Missing activity | Replaced empty Activity Description and NIC Code values with "Not Provided" (8 rows) |
| Pin code validity | Added a **Pin Code Check** column. 99,297 rows are valid (6 digits starting with 67, 68 or 69), 91 rows have a pin code outside Kerala (for example 193201, 342037, 363713) and 4 rows have no pin code. I kept these rows and flagged them, so they can be excluded from location analysis. |
| Enterprise names with no letters | 30 rows had an Enterprise Name made only of hyphens, numbers or symbols. I kept these rows and flagged them in a **Name Check** column (99,362 Valid, 30 Invalid), so they can be excluded from analysis by enterprise name. |
| Free-text address with placeholder values | Removed the Communication Address column (see Notes) |
| Inconsistent column names | Renamed columns to one style (LG State Code, LG District Code, Pin Code, Registration Date) |

## Row count

| Stage | Rows |
|---|---|
| Downloaded (raw) | 99,529 |
| After cleaning | 99,392 |
| Removed in total | 137 |

The 137 rows were removed by the row-filtering, blank-row and duplicate-removal steps in Power Query. Flagged rows (pin code, name) were kept, so they are not part of this number.

## Handling the Activities column

The original column held a JSON-style list, for example `[{"NIC5DigitId":"95210","Description":"Repair of consumer electronics"}]`, and many enterprises list more than one activity.

- I kept the **first listed activity** as **Activity Description** and **NIC Code**. The data does not say which activity is the main one, so this is the first one listed, not necessarily the primary one.
- **Number of Activities** records how many activities each enterprise listed.
- The original Activities column was removed from the cleaned file. The full lists are still in the raw file.
- Enterprises with no activity are labeled "Not Provided".

| Activities listed | Enterprises |
|---|---|
| 0 (none) | 8 |
| 1 | 88,692 |
| 2 | 6,122 |
| 3 | 2,300 |
| 4 | 907 |
| 5 | 493 |
| 6 to 10 | 731 |
| 11 or more | 139 |

About 89% of enterprises list one activity, and about 11% list two or more (the highest is 70).

## Final columns (12)

LG State Code, State, LG District Code, District, Pin Code, Registration Date, Enterprise Name, Activity Description, NIC Code, Number of Activities, Pin Code Check, Name Check

## Notes and limitations

- The Communication Address column was removed from the cleaned file. It was free text with an inconsistent structure and placeholder values (for example "0" or "-"), and it contains individuals' addresses. Pin Code is the location field to use for analysis.
- Enterprise names are as published in the source data, and many are the names of individuals or small businesses.
- Counting enterprises by their first listed activity understates the activities of the 11% with several.
- This is a snapshot from the download date.

## Files in this repository

- `udyam_msme_kozhikode_raw.zip`: the original download (includes the address column)
- `udyam_msme_kozhikode_cleaned.csv`: the cleaned dataset
- `power_query_steps_1.png`, `power_query_steps_2.png`: the cleaning steps in Power Query

## How I used AI

I used Claude (Anthropic) as a guide while working on this task:

- To suggest how to structure the cleaning, including parsing the JSON Activities column and removing duplicates across whole rows
- To help me think through data types, handling blanks, flagging invalid values instead of deleting them, and the limits of the Activities column
- To draft the structure of this README

I ran every step in Excel myself and checked the row counts and results against the data.

## Author

Josna Treessa PG
GitHub: https://github.com/josnatreessa
LinkedIn: https://www.linkedin.com/in/josnatreessa
