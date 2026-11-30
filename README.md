# Personal-Spotify-History-Analysis
This is a personal project where I analyzed all my Spotify History Data, (acquired directly via Spotify) spanning the years 2016 through 2026 using **Power BI**, **Power Query (M)**, and **DAX**. My goal was to simply highlight my own personal listening trends over the years, and to visualize my all-time top artists through the years instead of relying on Spotify's Wrapped. Along the way, I actually found a large block of fake listening time that messed with my data (which in turn messed with my head for a few hours). This anomaly turned out to come from a Spotify linked alarm app, where tracking it, and then cleaning it out of my data became the most interesting part of the project. 

## Project Overview
My personal Spotify's Extended Streaming History export delivers raw playback telemetry split across dozens of individual JSON files (`Audio` and `Video` schemas spanning 2016 through 2026). This is an end-to-end data engineering and visualization project built in **Power BI**, **Power Query (M)**, and **DAX** that consolidates around 10 years of my personal Spotify JSON streaming logs I acquired by reaching out to Spotify (**10,459+ cleaned listening hours**) into an interactive 5-page analytical report.

## Key Findings & Anomaly Discovery
* **11-Year Listening Volume:** Across **10,459.47 cleaned hours** (where each track was displayed in milliseconds), my annual listening peaked in **2017** (`1,703.90 hrs`) and **2018** (`1,404.09 hrs`), with a secondary surge in **2022** (`1,313.32 hrs`).
* **Seasonal Listening Patterns:** Across all years combined, **August** (`1,069.31 hrs`) and **October** (`1,031.32 hrs`) represent the highest-volume listening months, while **March** (`685.59 hrs`) and **February** (`724.68 hrs`) displayed my lowest activity.
* **Top All-Time Artists (Cleaned):** **Seven Lions** (`231.01 hrs` / `32.76%` of Top 5 share) leads overall listening, followed by **Bullet For My Valentine** (`142.97 hrs`), **Rise Against** (`114.36 hrs`), **Borgeous** (`110.31 hrs`), and **Josh Abbott Band** (`106.56 hrs`).

## The Anomaly
During my exploratory analysis I uncovered **276.51 hours** of non-music background/silent loop playback (`Silent Meditation, No Sound Pause Breaks` at `136.09 hrs` and `Caelum Quietude` at `140.42 hrs`) which was concentrated in **2023** and **January 2024**. This is where I was thrown off pretty hard.

To find the cause, I compared timestamps, device platform, IP address, and the reason each track started and ended. After reading multiple articles over Spotify's crackdown on scams by people taking advantage of songs listened to, I eventually discovered that my skewed data was actually caused by a third-party iOS alarm app I used years ago. To keep iOS from suspending it in the background overnight, the app loops silent Spotify tracks as a keep-alive until the alarm is dismissed. If I started playing music while it was still running, it took the queue back to keep its audio stream alive.

It was a relief to discover that this was not a security or scam issue, so I treated these rows of data as noise. I filtered them out of the cleaned pages and kept one page that shows the results with the anomaly included, just to quickly display the large effect it had on my totals.

Auditing raw JSON telemetry (`ip_addr`, `conn_country`, `platform`, and `ts`) verified the streams originated from iOS background playback rather than external account compromise, allowing them to be cleanly filtered out so true music rankings remained intact.

## Data Engineering & Modeling Pipeline
1. **Multi-File JSON Consolidation (Power Query M):** Standardized raw Spotify JSON schemas (`ts`, `ms_played`, `master_metadata_track_name`, `master_metadata_album_artist_name`, `master_metadata_album_album_name`, `reason_end`) across 2016–2026 files and unified them via `Table.Combine` (**Append Queries**).
2. **Data Cleaning & Type Transformation:** Converted millisecond playback durations (`ms_played`) into minutes and hours, parsed ISO timestamps (`TimeStamp (ts)`) into date hierarchies, and removed unused diagnostic metadata columns (`offline_timestamp`, `spotify_episode_uri`) to optimize model performance.
3. **DAX Measures & Custom Formatting:** Engineered custom DAX measures (`Total Hours Listened`, `Total Minutes Listened`, `Total Tracks Played`) and configured conditional gradient color scales for heatmap analysis.
4. **Anomaly Governance:** Applied targeted visual and page-level filtering to separate verified music listening from automated silent/ambient background loops while preserving an explicit comparison page to document the data-cleaning impact.

## Report Structure & Visuals
1. **Interactive Dashboard (`Dynamic Spotify Listening Dashboard`):** Executive overview featuring a multi-year tile slicer (`2016–2026`), monthly listening trend line, and Top 5 artist column breakdown.
2. **Monthly Heatmap (`Total Hours Listened From Available Data (2016 to 2026)`):** Conditional-formatted matrix comparing monthly listening intensity across all 11 years with row and column totals.
3. **Yearly Trend (`Total Hours Listened by Year (2016–2026)`):** Chronological column chart illustrating year-over-year listening volume after removing background audio anomalies.
4. **Top Artists (Cleaned) (`Top 5 Artists by Listening Hours (Cleaned)`):** Part-to-whole pie chart displaying verified top music artists by total hours and share percentage.
5. **Top Artists (Anomalies) (`Top 5 Artists by Listening Hours (With Anomalies)`):** Diagnostic comparison chart highlighting how `Silent Meditation, No Sound Pause Breaks` (`136.09 hrs` / `18.52%`) distorted 2023–2024 rankings prior to filtering.

## Visual Preview

### 1. Interactive Dashboard
![Interactive Dashboard](images/Page%201%20-%20Interactive%20Dashboard.png)

### 2. Monthly Heatmap
![Monthly Heatmap](images/Page%202%20-%20Monthly%20Heatmap.png)

### 3. Yearly Trend
![Yearly Trend](images/Page%203%20-%20Yearly%20Trend.png)

### 4. Top Artists (Cleaned)
![Top Artists Cleaned](images/Page%204%20-%20Top%20Artists%20(Cleaned).png)

### 5. Top Artists (Anomalies)
![Top Artists Anomalies](images/Page%205%20-%20Top%20Artists%20(Anomalies).png)

## Tools & Skills Demonstrated
* **Power BI Desktop:** Multi-page report architecture, interactive tile slicers, conditional matrix formatting, and cross-page color consistency.
* **Power Query (M):** Multi-file JSON ingestion, schema alignment, `Table.Combine` appending, and data-type optimization.
* **DAX & Exploratory Data Analysis (EDA):** Custom aggregation measures, anomaly root-cause investigation, and before/after data hygiene validation.
