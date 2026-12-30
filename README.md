# Global Airbnb Performance Dashboard

A Power BI dashboard analysing Airbnb listings, hosts, guest ratings and reviews across 10 major cities. The dashboard is organised into three pages: Overview, Ratings and Reviews.

It covers listing growth, city-level market share, pricing, guest satisfaction, reviewer activity and host verification.

![Overview](Overview.png)

## Dataset Overview

The dataset contains the following records and attributes:

| Metric | Value |
|---|---:|
| Listings | 279,712 |
| Cities | 10 |
| Hosts | 182,024 |
| Property types | 144 |
| Reviews | 5.37 million |

**Cities covered:** Paris, New York, Sydney, Rome, Rio de Janeiro, Istanbul, Mexico City, Bangkok, Cape Town and Hong Kong.

## Dashboard Pages

### 1. Overview

![Overview](Overview.png)

This page provides an overview of the Airbnb market and its growth over time.

**Visuals and features:**
- KPI cards showing total listings, cities, hosts, property types and reviews.
- Line chart showing new listings by host-joined year, split by room type.
- Business lifecycle annotations covering Introduction, Growth, Maturity, Decline, Reinvention and COVID-19.

**Key findings:**
- New listings peaked in 2015.
- Listing growth slowed in 2016 and 2017, followed by renewed growth from 2018.
- The COVID-19 pandemic interrupted this growth.
- Entire places and private rooms account for almost all listing volume.

### 2. Ratings

![Ratings](Ratings.png)

This page compares listing distribution, pricing and guest satisfaction across cities.

**Visuals and features:**
- Pareto chart showing listings by city, split between superhost and non-superhost listings, with a cumulative percentage line.
- Average price comparison across room types.
- Ratings matrix covering Accuracy, Cleanliness, Communication, Location and Value.
- Conditional formatting to compare rating scores across cities.
- Bookmark-based toggle between Overall and Detailed rating views.

**Key findings:**
- Paris, New York and Sydney together account for 48.4% of listings and approximately 48% of reviews.
- Paris has the highest number of listings and reviews.
- Hotel rooms have the highest average price ($800), followed by entire places ($673), shared rooms ($580) and private rooms ($462).
- Mexico City and Rio de Janeiro have the highest average ratings, while Hong Kong and Istanbul have the lowest.
- Cleanliness and value for money generally receive lower scores than the other rating categories.

### 3. Reviews

![Reviews](Review.png)

This page examines reviewer activity, monthly review patterns and host verification.

**Visuals and features:**
- Review frequency combination chart showing the number of reviewers by the number of reviews written, along with a cumulative percentage line.
- Ribbon chart showing the monthly share of reviews by city.
- Host verification breakdown comparing identity verification and profile picture availability.

**Key findings:**
- 86.3% of reviewers wrote only one review.
- 98.8% of reviewers wrote three or fewer reviews.
- The highest individual review count is 283.
- Paris and Rome account for a larger share of reviews between April and August.
- New York's review share increases during November and December.
- 66.9% of hosts are verified and have a profile picture.
- 0.3% of hosts are unverified and have no profile picture, while 0.1% are verified without a profile picture.

## Data Model

The Power BI data model contains two related tables.

| Table | Description |
|---|---|
| `Listings` | One row per listing, containing city, room type, property type, price, host information, verification status, host joining date and review scores. |
| `Reviews` | One row per review, containing `review_id`, `listing_id`, `reviewer_id` and review date. |

**Relationship:**

`Listings[listing_id]` → `Reviews[listing_id]`

The relationship connects each listing to its associated reviews.

## DAX Measures and Calculations

The dashboard uses DAX measures and calculated columns for reviewer analysis, cumulative percentages, pricing and ratings.

### Reviewer Count

Counts unique reviewers within the current filter context.

```dax
Reviewers =
DISTINCTCOUNT( Reviews[reviewer_id] )
```

### Reviews per Reviewer

Calculated column in the `Reviews` table. Counts the total reviews written by each reviewer.

```dax
Reviews per Reviewer =
CALCULATE(
    COUNT( Reviews[review_id] ),
    ALLEXCEPT( Reviews, Reviews[reviewer_id] )
)
```

### Cumulative Reviewers

Calculates the number of unique reviewers who have written the current number of reviews or fewer.

```dax
Cumulative Reviewers =
VAR CurrentReviews =
    MAX( Reviews[Reviews per Reviewer] )
RETURN
CALCULATE(
    DISTINCTCOUNT( Reviews[reviewer_id] ),
    FILTER(
        ALL( Reviews[Reviews per Reviewer] ),
        Reviews[Reviews per Reviewer] <= CurrentReviews
    )
)
```

### Show in Review Frequency Chart

Calculated column used to control the X-axis of the review frequency chart. It retains reviewers with 1–6 reviews and those with more than 85 reviews.

```dax
Show in Review Frequency Chart =
IF(
    Reviews[Reviews per Reviewer] <= 6
        || Reviews[Reviews per Reviewer] > 85,
    1,
    0
)
```

### Percentage of Total Reviewers

Calculates the percentage of reviewers relative to the total number of reviewers.

```dax
% of Total Reviewers =
DIVIDE(
    DISTINCTCOUNT( Reviews[reviewer_id] ),
    CALCULATE(
        DISTINCTCOUNT( Reviews[reviewer_id] ),
        ALL( Reviews )
    )
)
```

### Percentage of Monthly Reviews

Calculates each city's share of reviews within the selected cities.

```dax
% of Monthly Reviews =
DIVIDE(
    [Total Reviews],
    CALCULATE(
        [Total Reviews],
        ALLSELECTED( Listings[city] )
    )
)
```

### Rating Metric

The following pattern is used for the individual rating measures: Accuracy, Cleanliness, Communication, Location and Value.

```dax
Value =
AVERAGE( Listings[review_scores_value] )
```

Other measures used in the dashboard include:

- `Superhost Listings`
- `No Superhost Listings`
- `Cumulative %`
- `Avg Price`
- `Avg Rating`
- `Verified_Profile %`
- `Verified_NoProfile %`
- `NotVerified_Profile %`
- `NotVerified_NoProfile %`

## Power BI Techniques Used

- Combo charts with secondary axes for Pareto and review frequency analysis.
- Cumulative calculations using `CALCULATE`, `FILTER` and `ALL`.
- Calculated columns and visual-level filters for controlling chart categories.
- Ribbon charts for monthly seasonality analysis.
- Bookmarks and buttons for switching between rating views.
- Conditional formatting with colour scales in matrix visuals.
- Custom report layout, Airbnb-inspired colour palette and annotations to explain key findings.

## Tools and Technologies

- **Power BI Desktop:** Data modelling, report development and visualisation.
- **DAX:** Measures, calculated columns, filter context and cumulative calculations.

## Data Source

The dataset is available on Maven Analytics Data Playground:

[Airbnb Listings and Reviews Dataset](https://mavenanalytics.io/data-playground/airbnb-listings-reviews)

## How to Open the Dashboard

1. Clone or download this repository.
2. Locate `Airbnb Dashboard.pbix` in the project folder.
3. Open the file using Power BI Desktop.
4. Navigate through the Overview, Ratings and Reviews pages using the tabs at the bottom.
5. Use the available buttons and report interactions to explore the visuals.

**Note:** The Power BI file must be included in the repository to open and interact with the dashboard. `Overview.png`, `Ratings.png` and `Review.png` are used as report screenshots in this README.

## Author

**Tanmay Wadekar**
