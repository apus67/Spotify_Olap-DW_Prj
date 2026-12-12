# Spotify 2020–2025 | Data Warehousing and OLAP Analysis

How do stream counts vary across markets and genres? How well can audio features such as tempo and energy, combined with release information, predict a track’s popularity?

We built a **SQL Server** data warehouse and used **SSIS** to extract, transform, and load 50,000 records. We analyzed streams across six dimensions using **SSAS**, **MDX**, and **Excel PivotTables**, visualized the results in **Power BI** and **Looker Studio**, and compared three classification models in **Python**.

[Project report (DOCX)](./Document/%5B27%5D_IS217.R12_24521351_24520960.docx) · [Dashboard preview (PDF)](./Source/Power%20BI%20%2B%20Looker/REPORT_SPOTIFY.pdf) · [Power BI dashboard](./Source/Power%20BI%20%2B%20Looker/Spotify.pbix) · [Machine learning notebook](./Source/Data%20mining%20project/olap_data_mining.ipynb)

## Project Structure

```text
Olap/
├── Data/
│   ├── spotify_artist_streaming_2020_2025.csv
│   └── CD_FI_Spotify.csv
├── Database/
│   └── Spotify_DataWarehouse.mdf
├── Document/
│   └── [27]_IS217.R12_24521351_24520960.docx
└── Source/
    ├── SSIS project/
    │   └── Spotify_SSIS/obj/Development/Package.dtsx
    ├── SSAS project/
    │   └── SSAS_Spotify.slnx
    ├── Excel Pivot file/       # Excel workbooks for 15 queries
    ├── Power BI + Looker/
    │   ├── REPORT_SPOTIFY.pdf
    │   └── Spotify.pbix
    └── Data mining project/
        └── olap_data_mining.ipynb
```

## Data and Scope of Analysis

Anshumaan Sharma’s [Spotify Streaming Data and Audio Feature dataset on Kaggle](https://www.kaggle.com/datasets/beamhonor0911/spotify-artist-streaming-analytics-20202025/) **simulates** music releases and streaming activity across 30 countries in six regions. The findings apply only to this dataset.

| File | Rows | Columns | Contents |
| --- | ---: | ---: | --- |
| [spotify_artist_streaming_2020_2025.csv](./Data/spotify_artist_streaming_2020_2025.csv) | 50,000 | 33 | Original data, including derived fields such as release quarter and popularity category |
| [CD_FI_Spotify.csv](./Data/CD_FI_Spotify.csv) | 50,000 | 20 | Preprocessed data covering tracks, artists, markets, audio features, and streaming metrics |

**Interpreting the metrics** — `stream_count` measures total streams. The classification labels come from the `popularity` score. The dataset records each track’s release date but has no timestamps for individual streams. A yearly total therefore counts all streams for tracks released that year, regardless of when listeners played them.

## Project Workflow

| Stage | Work completed | Project report |
| --- | --- | --- |
| Data preparation | Inspected the source data, removed derived columns, and prepared the CSV for loading. | Chapter 1 |
| Data warehousing | Used SSIS to populate dimension tables, stage records in `RAW_FACT_STREAMING`, load `FACT_STREAMING`, and validate foreign key constraints. | Chapter 2 |
| OLAP analysis | Built an SSAS cube and dimension hierarchies, wrote MDX queries, and explored the results in Excel PivotTables. | Chapter 3 |
| Visualization | Created three Power BI reports and three Looker Studio reports with interactive charts and filters. | Chapter 4 |
| Data mining | Examined class distributions, selected features, applied one-hot encoding, and trained and tuned Decision Tree, Random Forest, and XGBoost classifiers. | Chapter 5 |

### Data Warehouse Schema

The central `FACT_STREAMING` table connects to six dimensions. Analysts can drill down from total streams in a market to individual genres, artists, and tracks.

```mermaid
flowchart LR
    D[DIM_DATE · Release date] --- F[FACT_STREAMING]
    L[DIM_LOCATION · Geography] --- F
    G[DIM_GENRE · Genre] --- F
    F --- A[DIM_ARTIST · Artist]
    F --- T[DIM_TRACK · Track]
    F --- R[DIM_LABEL · Record label]
```

## Track Popularity Prediction

We evaluated six model configurations on the same **10,000-track test set** across four popularity classes — *Low*, *Medium*, *High*, and *Very High*. Only 49 tracks belonged to *Very High*. We therefore reported macro F1 alongside accuracy to give each class equal weight.

| Model configuration | Test results |
| --- | --- |
| XGBoost (default) | Achieved the highest accuracy at **48.92%** but missed all 49 *Very High* tracks. |
| XGBoost (tuned) | Achieved the highest macro F1 at **0.2878**. The F1 score for *Very High* remained low at **0.0395**. |
| Random Forest (tuned) | Achieved 46.84% accuracy and a macro F1 of 0.2835. |
| Decision Tree (tuned) | Achieved 47.10% accuracy with 73 leaf nodes. |

Overall accuracy masked how often the models missed the most popular tracks. To improve detection of these tracks, we propose testing additional features such as an artist’s past performance, playlist exposure, and social media engagement.

## Exploring the Results

- **Dashboards** — Preview the [PDF report](./Source/Power%20BI%20%2B%20Looker/REPORT_SPOTIFY.pdf) on GitHub. To explore interactive filters, download `Spotify.pbix` and open it in Power BI Desktop. Chapter 4 covers the Looker Studio reports.
- **ETL** — Review the [SSIS package](./Source/SSIS%20project/Spotify_SSIS/obj/Development/Package.dtsx) alongside the data loading steps in Chapter 2.
- **SSAS** — The [Visual Studio solution](./Source/SSAS%20project/SSAS_Spotify.slnx) references `SSAS_Spotify.dwproj`. Opening the project and deploying the cube require that file and the associated cube components. Chapter 3 covers the setup.
- **OLAP** — Open the [PivotTables](./Source/Excel%20Pivot%20file/) in Excel. Refreshing the data requires a connection to the corresponding SSAS cube.
- **Machine learning** — View the notebook on GitHub or open it in Jupyter and update the CSV path before rerunning it. Section 5.4.5 compares results before and after tuning.

## Project Team

**Huỳnh An Phú** and **Mai Thị Hoài Linh** · Data Warehousing and OLAP (IS217.R12), University of Information Technology, Vietnam National University Ho Chi Minh City, 2026.
