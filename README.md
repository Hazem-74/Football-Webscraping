# Football Webscraping

This project automates the extraction of football team and player data from [Transfermarkt](https://www.transfermarkt.com), focusing on both **local Egyptian clubs** and **international tournament teams**. The scripts use Python-based web scraping with `requests`, `BeautifulSoup`, and `pandas` to collect structured player information, such as name, age, position, nationality, and market value, and export it to Excel spreadsheets.

---

## Project Overview

### 1. `Local Teams.ipynb`

**Purpose:**
Scrape detailed player data for all clubs participating in the Egyptian Premier League (2023 season).

**Methods and Logic:**

* Uses a predefined list of Transfermarkt URLs for Egyptian clubs.
* Sends HTTP GET requests with a user-agent header to mimic a browser.
* Parses HTML using `BeautifulSoup` to extract:

  * Player names (`<img alt="Player Name">`)
  * Ages from table cells with class `zentriert`
  * Playing positions via CSS classes (`bg_Torwart`, `bg_Abwehr`, etc.)
  * Nationalities extracted from flag tooltips
* Aggregates all data into a Pandas DataFrame.
* Saves each club’s data into a separate `.xlsx` file named after the team (e.g., `zamalek-sc_player_data.xlsx`).

**Output:**
Multiple Excel files containing structured player rosters for each Egyptian club.

---

### 2. `International Team.ipynb`

**Purpose:**
Collect player data for all clubs competing in major European tournaments (UEFA Champions League and UEFA Europa League) during the 2023 season.

**Methods and Logic:**

* Dynamically extracts all team links from each competition’s Transfermarkt page.
* Iteratively visits each team’s page and scrapes the same set of data fields as in the local teams script.
* Writes each team’s roster to a separate sheet in one Excel workbook per tournament (`UEFA_Champions_League.xlsx` and `UEFA_Europa_League.xlsx`).
* Ensures compatibility with Excel’s sheet name limits (≤31 characters).

**Output:**

* `UEFA_Champions_League.xlsx`
* `UEFA_Europa_League.xlsx`

Each workbook contains one sheet per team, with standardized player data.

---

## Requirements

| Dependency       | Purpose                                    |
| ---------------- | ------------------------------------------ |
| `requests`       | Send HTTP requests to fetch page content   |
| `beautifulsoup4` | Parse and extract data from HTML           |
| `pandas`         | Structure and export scraped data          |
| `xlsxwriter`     | Write Excel workbooks with multiple sheets |

---

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Hazem-74/Football-Webscraping.git
cd Football-Webscraping
pip install -r requirements.txt
```

If no `requirements.txt` file exists, install manually:

```bash
pip install requests beautifulsoup4 pandas xlsxwriter
```

---

## How to Run

Run the Jupyter notebooks interactively or execute them from the command line:

### Option 1 – Run in Jupyter

```bash
jupyter notebook
```

Open either:

* `Local Teams.ipynb` → scrapes Egyptian Premier League data
* `International Team.ipynb` → scrapes European competition data

### Option 2 – Convert to script and run directly

```bash
jupyter nbconvert --to script "Local Teams.ipynb"
python3 "Local Teams.py"
```

---

## Output Files

| File                         | Description                                     |
| ---------------------------- | ----------------------------------------------- |
| `*_player_data.xlsx`         | Individual team player data (local clubs)       |
| `UEFA_Champions_League.xlsx` | Multi-sheet workbook for Champions League teams |
| `UEFA_Europa_League.xlsx`    | Multi-sheet workbook for Europa League teams    |

---

## Notes and Limitations

* Transfermarkt occasionally changes HTML structure, which may break parsing logic.
* Excessive requests may trigger rate-limiting; adding delays or rotating user-agents can mitigate that.
* Some player ages or nationalities may appear missing due to inconsistent site markup.

---

## Future Improvements

* Add automatic retry and throttling to avoid IP bans.
* Expand to include player market values and match statistics.
* Integrate with a database (e.g., SQLite or PostgreSQL) for long-term storage.
* Add CLI arguments for target league, season, and output format.

---

**Author:** [Hazem-74](https://github.com/Hazem-74)
**License:** MIT
**Project:** Football Webscraping — Structured football data extraction from Transfermarkt.

