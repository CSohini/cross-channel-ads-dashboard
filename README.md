Cross-channel ads dashboard

A unified marketing analytics dashboard built on real advertising data from Facebook, Google, and TikTok.

**Overview**
This project transforms raw advertising exports from three major platforms into a single unified dataset and visualizes cross-channel performance through an interactive Looker Studio dashboard.

The goal is to answer four key business questions:

How much are we spending per platform?
Which platform converts best?
Which platform is most cost-efficient?
How is video engagement trending?


**Tools used**
Google Sheets — data unification and standardization
Looker Studio — interactive dashboard and visualizations
Big Query - didn't have the premium version to go ahead so had to use Looker Studio

**Dashboard**
View live dashboard — Looker Studio link - https://lookerstudio.google.com/reporting/1177996f-7793-448d-a588-1205666796c9

Video walkthrough
Watch the video - https://drive.google.com/file/d/1TCmCNTjqo1rciFJBjnksw7YZ4UTD1qji/view?usp=drive_link

Data sources
FilePlatformRows01_facebook_ads.csvFacebook Ads11002_google_ads.csvGoogle Ads11003_tiktok_ads.csvTikTok Ads110unified_ads.csvAll platforms combined330

What was built
1. Unified dataset
The three platform exports were standardized and merged into a single 12-column table with consistent naming, calculated metrics, and a platform identifier column.

Key transformations:
Renamed platform-specific column names to a common schema (ad_set_name → ad_group_name, cost → spend etc.)
Added platform column to identify data source per row
Added calculated metrics — click_through_rate (clicks / impressions), cpc (spend / clicks), cpa (spend / conversions)
Platform-exclusive fields set to NULL where not applicable

Full details in data_transformation_log.docx
2. Dashboard
A one-page Looker Studio dashboard with:

  7 scorecards — total spend, impressions, clicks, conversions, avg CTR, avg CPC, avg CPA
  Spend vs conversions over time by platform
  Conversions by platform bar chart
  CTR, CPC, CPA efficiency bar charts by platform
  Video views — Facebook vs TikTok comparison
  CPA treemap — campaign spend sized by budget, colored by cost efficiency
  Campaign breakdown table — all metrics by campaign
  Filters — platform, date range, campaign name


Key insights

TikTok consumed 57% of total budget but had the highest CPA ($11.00)
Facebook was the most cost-efficient platform with the lowest CPA ($7.64)
Google's Search Brand Terms campaign had the best CPA across all platforms ($5.10)
Google's Search Generic Terms was the worst performing campaign with a CPA of $24.80
TikTok drove 23M+ video views vs Facebook's 1.6M — strongest for top-of-funnel awareness
