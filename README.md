# 📱 Google Play Store — Exploratory Data Analysis

## Overview
This notebook performs a full **data cleaning + EDA pipeline** on the Google Play Store dataset covering 10,000+ apps across categories.

The goal is to understand the app market landscape — which categories dominate, which apps lead in installs, and how ratings are distributed.

## Dataset
- **Source:** Kaggle — Google Play Store Apps
- **Records:** ~10,000 apps (after deduplication)
- **Features:** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver

## Data Cleaning Steps

| Issue | Fix Applied |
|-------|-------------|
| Corrupt row at index 10472 | `df.drop(index=10472)` |
| `Reviews` had non-numeric value | Filtered with `str.isnumeric()`, cast to `int` |
| `Size` had 'M' and 'k' suffixes | Replaced 'M' with '000', stripped 'k', cast to `float` |
| `Installs` had '+' and ',' characters | Loop-replaced across columns, cast to `float` |
| `Price` had '$' prefix | Same loop cleaning, cast to `float` |
| `Last Updated` was string | `pd.to_datetime()` → extracted `Day`, `Month`, `Year` |
| Duplicate apps | `drop_duplicates(subset=['App'], keep='first')` |

## Key Insights
| Finding | Detail |
|---------|--------|
| Most installed category | **GAME** — ~35 Billion total installs |
| Most apps listed | **FAMILY** category |
| Most popular game | **Subway Surfers** |
| Most popular communication app | **Hangouts** |
| Most popular productivity app | **Google Drive** |
| Most popular social app | **Instagram** |
| Rating distribution | Left-skewed — most apps rated 4.0–4.5 |
| Free vs Paid | Vast majority of apps are free |

## Libraries
`pandas` · `numpy` · `matplotlib` · `seaborn`

## Files
| File | Description |
|------|-------------|
| `playstore.ipynb` | Full EDA notebook |
| `googleplaystore.csv` | Dataset |

---
