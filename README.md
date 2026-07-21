# northstar-marketing-campaign-analysis.
excel, data-analysis, data-cleaning, power-query, marketing-analytics, pivot-tables, dashboard, roas

# Northstar Marketing Campaign Analysis

## Objective
Analyzed H1 2026 marketing campaign performance across 8 channels 
to inform H2 budget reallocation for a D2C outdoor apparel brand.

## Process
- Cleaned raw campaign export using Power Query (inconsistent channel 
  naming, mixed date formats, currency-as-text values, duplicate rows)
- Flagged and excluded ~1.6% of rows with missing spend/conversion data
- Built pivot tables for channel-level ROAS/CPA and monthly trend analysis
- Calculated ROAS from summed totals (not averaged ratios) to avoid 
  a common analyst mistake

## Key Findings
- Google Search delivered 12.85x ROAS, the strongest channel
- Google Display returned $0.13 per $1 spent consistently across 
  all 6 months — recommended for H2 budget cut
- Meta was the largest spend line ($60.8K) but only broke even (1.34x)
- TikTok showed a promising early ROAS (1.80x in March) that declined 
  sharply by May — flagged for investigation rather than an outright cut

## Recommendation
Shift H2 budget from Google Display/Influencer/YouTube toward 
Google Search and Email, with a closer look at Meta's efficiency 
given its budget size.

## Files
- `Northstar_Marketing_Campaign_Export.xlsx` — cleaned data + pivots + summary dashboard
- 'Data_analysis_simulation.xlsx'- final file of analysis
