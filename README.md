# Snus Market Price Analysis 🇸🇪📊

## Overview
As a newcomer to Sweden, I was curious about the pricing dynamics of the Swedish Oral Nicotine Delivery (OND) market. I analyzed ~3,200 publicly listed online retail prices across 5 online retailers (`nettotobak`, `snusbolaget`, `snuset`, `snussidan`, `tobax`) to compare **White Snus** (nicotine pouches) vs. **Brown Snus** (traditional tobacco snus)—moving from macro category distributions in **Part 1** to brand-level price ladders in **Part 2**.

## Tools Used
- **Python** (`pandas`, `numpy` for data manipulation, cleaning, and percentile/IQR calculations)
- **Seaborn & Matplotlib** (for KDE/distribution plots and median-sorted brand boxplots)
- **Jupyter Notebook** (`snus_analysis.ipynb`)

## Key Findings

### Part 1: Macro Category Structure (White vs. Brown Snus)
- **White Snus:** Concentrated around a ~39.00 SEK median (`38.57 SEK` raw mean / `38.75 SEK` in initial macro run, `~6.12 SEK` std dev), pointing to a competitive, tightly priced mainstream corridor—with occasional `14.90 SEK` promotional/trial listings pulling down minimums.
- **Brown Snus:** Wider dispersion (`39.00 SEK` median, `42.41 SEK` mean, `9.32 SEK` std dev), stretching up to `68.49 SEK` across heritage and value tiers.

### Part 2: Brand-Level Price Positioning (Top 10 Flagship Brands per Segment)
To avoid small-sample noise or skewed averages, I separated White and Brown Snus, filtered for the **Top 10 flagship brands by online listing count** in each segment (excluding sub-lines such as *VELO Shift* to isolate core lines), and sorted each segment by **median price per can (SEK)** alongside its **Interquartile Range (IQR: 25th–75th percentile)**:
- **White Snus — Tight Mainstream Corridor (`4.00 SEK` median spread):** Medians sit compressed between **36.90 SEK** (*Après*) and **40.90 SEK** (*VELO*). *VELO* (`IQR: 1.49 SEK`) and *LOOP* (`IQR: 1.99 SEK`) show tight core price discipline, while *ZYN* (`IQR: 7.09 SEK`) and *77* (`IQR: 7.01 SEK`) show wider middle-50% spread.
- **Brown Snus — Multi-Tier Price Ladder (`22.91 SEK` median spread):** Medians span from **30.99 SEK** (*Kapten*) up to **53.90 SEK** (*Skruf*), splitting into value (*Kapten*, *Kaliber*, *LD*), mid-tier (*Knox*, *Göteborgs Rapé*, *Catch*, *Vargarda*), and upper/heritage tiers (*General*, *G.3*, *Skruf*).

## Data Notes & Disclaimer
- Verified `14.90 SEK` single-can listings (`65` rows) as genuine promotional/trial listings rather than scrape errors, using **median + IQR** so everyday shelf positioning isn't distorted by outliers.
- Publicly listed online retail prices were collected strictly for independent educational and analytical portfolio research; no proprietary or confidential company data is included.

## Visualizations
<img width="3008" height="1868" alt="Top 10 White Snus Brands (Sorted by Median Price)" src="https://github.com/user-attachments/assets/bf641fc5-1fab-46e9-a821-4b1576f4bc8b" />
<img width="3008" height="1930" alt="Top 10 Brown Snus Brands (Sorted by Median Price)" src="https://github.com/user-attachments/assets/c0123cb6-a05b-4e84-949b-1cfb5cfc6937" />

## The Code
The full analysis, data checks, and visualization code can be found in `snus_analysis_part2.ipynb`.
