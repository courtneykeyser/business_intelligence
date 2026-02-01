# Airbnb Market Analysis: Columbus vs New York

## Author
[Courtney Keyser]

## Project Overview
This project analyzes Airbnb listing data to compare the Columbus, Ohio, and New York City markets. The goal is to help renters decide the best neighborhoods and nights to stay, and to guide potential hosts on areas to create their listings and what characteristics they need in their Airbnb.

## Research Questions

1. How do price and ratings correspond? Do higher-priced listings per night also have higher reviews? (This helps renters decide if spending extra money is worth it)
2. Does setting a minimum stay impact how expensive a listing is? (Helps hosts decide if/how high to set their minimum stay)
3. How does the average nightly cost differ between neighborhoods with multiple listings versus neighborhoods with few listings? (Helps renters decide where to book their stay)
4. What are the characteristics of listings with a higher average nightly cost? (Helps renters understand what they are paying for and helps hosts decide how to set their prices)
5. How do average listings per neighborhood differ between Columbus and New York? (Helps potential hosts decide where the hotspots are for listings when they want to create a new listing)

## Data Source Mapping

| # | Question | Data Needed | Source | Data Type |
|:-:|:---------|:------------|:-------|:----------|
| 1 | [ How do price and ratings correspond? Do higher-priced listings per night also have higher reviews? ] | Price, rating descriptions | listings.csv, free-form reviews | Structured, unstructured] |
| 2 | [ Does setting a minimum stay impact how expensive a listing is? ] | Minimum nights, price | listings.csv | Structured |
| 3 | [ How does the average nightly cost differ between neighborhoods with multiple listings versus neighborhoods with few listings? ] | Price per night, neighborhood, count of listing ID | listings.csv | Structured |
| 4 | [ What are the characteristics of listings with a higher average nightly cost? ] | Price, listing characteristics | listings.csv, text descriptions, images | Structured, unstructured |
| 5 | [ How do average listings per neighborhood differ between Columbus and New York? ] | Neighborhood, count of listing ID | listings.csv (both cities) | Structured |

## Data Overview
- **Columbus, Ohio:** [2877] listings (as of Sept 26, 2025)
- **New York City:** [36261] listings (as of Dec 4, 2025)
- **Primary data source:** [Inside Airbnb](http://insideairbnb.com/get-the-data)

## Project Status
- [x] Initial data exploration
- [x] Research questions defined
- [x] Data sources mapped
- [ ] Data downloaded and cleaned
- [ ] Analysis complete
- [ ] Visualizations created