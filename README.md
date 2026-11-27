# The Sound of Streaming: Decoding the Science of a Hit

An interactive Power BI dashboard (with Python data preparation) that analyses 114,000 Spotify track records across 114 genres to understand what is associated with track popularity.

## Dashboard preview

| Music Universe | Genre Wars |
|---|---|
| ![Page 1](screenshots/page1_music_universe.png) | ![Page 2](screenshots/page2_genre_wars.png) |

| The Hit Formula | Artist Spotlight |
|---|---|
| ![Page 3](screenshots/page3_hit_formula.png) | ![Page 4](screenshots/page4_artist_spotlight.png) |

## Questions explored

1. Which genres have the highest average popularity?
2. Is any audio characteristic associated with popularity?
3. How do explicit and non-explicit tracks compare?
4. Which artists and tracks stand out?

## Key findings

- **Genre matters far more than sound.** Average popularity by genre ranges from 2.2 (iranian) to 59.3 (pop-film). Top genres: pop-film, k-pop, chill, sad, grunge.
- **Audio features are only weakly associated with popularity.** All correlations are 0.13 or less (unique tracks). Instrumentalness is the strongest, at -0.128; loudness (+0.072) and danceability (+0.064) are weakly positive.
- **Explicit tracks average 36.9 popularity vs 32.9 for non-explicit**, though genre mix likely explains part of the gap.
- **Artist rankings need a minimum-track threshold.** Without it, single-track artists fill the top spots. With a minimum of 5 tracks, the top artists are Olivia Rodrigo (87.4), One Direction (83.0), Lil Nas X (82.8), Eminem (82.7) and Måneskin (82.6).

Correlation does not establish causation. These are associations in this dataset only.

## Data preparation (Python / pandas)

Starting data: 114,000 rows x 21 columns. Result: 113,549 rows x 24 columns.

- Dropped `Unnamed: 0` (identical to the row index).
- Dropped 1 row with missing artist, album and track name.
- Removed 450 exact duplicate rows (same track, same genre, identical values).
- **Kept** 16,299 tracks that legitimately appear under multiple genres.
- Set 157 zero-tempo values to blank (a real track cannot have 0 BPM).
- Kept `popularity = 0` rows (14% of rows), since 0 is a valid score.
- Added `duration_min`, `primary_artist`, `explicit_label`, and `is_first_occurrence` (one row per `track_id`, used for artist and track analysis to avoid double counting multi-genre tracks).

## Power BI model

- One flat table (`spotify`) plus a small `feature_corr` table with feature correlations calculated in Python. No star schema is needed.
- 15 DAX measures, including Total Track Records, Unique Tracks, Unique Genres, Average Popularity, Explicit / Non-Explicit Tracks, and Artist Avg Popularity with a 5-track minimum.
- Calculated columns for popularity bands.
- Custom dark theme (Spotify-inspired green and purple).

## Limitations

- `popularity` is a Spotify score from 0 to 100, **not** a stream count.
- The dataset is a sample with exactly 1,000 rows per genre, so genre sizes are artificial.
- `primary_artist` is the first listed artist only; featured artists are not counted separately.
- There is no release date, so no time-trend analysis is possible.

## Repository structure

```
data/         spotify_clean.csv, feature_correlations.csv
notebooks/    data inspection, cleaning and EDA notebook(s)
powerbi/      The_Sound_of_Streaming.pbix, SoundOfStreaming_Theme.json
screenshots/  dashboard page screenshots
```

## Tools

Python (pandas, NumPy), Power BI Desktop, DAX, Power Query.

## How to open

Download `powerbi/The_Sound_of_Streaming.pbix` and open it in Power BI Desktop (Windows).
