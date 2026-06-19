# Web Crawling of Programming Languages

Academic project developed in Python for collecting data from Wikipedia using web crawling and web scraping techniques.

## Objective

The objective of this project is to automatically collect information about programming languages from Wikipedia, extract relevant attributes from their infoboxes, and store the results in a SQLite database for analysis through SQL queries.

---

## Technologies

* Python
* urllib
* BeautifulSoup4
* Pandas
* SQLite
* SQLAlchemy

---

## Workflow

```text
Wikipedia Programming Languages List
                ↓
       Collect Language Links
                ↓
      Visit Individual Pages
                ↓
      Extract Infobox Data
                ↓
          Build DataFrame
                ↓
       Store in SQLite DB
                ↓
          Execute SQL Queries
```

---

## Database Structure

### Table: linguagens

| Column        | Description               |
| ------------- | ------------------------- |
| id            | Primary key               |
| nome          | Programming language name |
| ano_criacao   | Creation year             |
| criador       | Creator                   |
| paradigma     | Programming paradigm      |
| tipagem       | Type system               |
| url_wikipedia | Source URL                |

### Table: paginas_visitadas

| Column       | Description        |
| ------------ | ------------------ |
| id           | Primary key        |
| url          | Visited URL        |
| http_status  | HTTP response code |
| timestamp    | Visit date/time    |
| linguagem_id | Related language   |

### Table: erros_scraping

| Column    | Description     |
| --------- | --------------- |
| id        | Primary key     |
| url       | URL with error  |
| tipo_erro | Error type      |
| mensagem  | Error message   |
| timestamp | Error date/time |

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/CodeByGiovanna/programming-languages-web-scraper.git
```

2. Install dependencies

```bash
pip install pandas beautifulsoup4 sqlalchemy
```

3. Open the notebook

4. Execute all notebook cells

---

## Results

### Data Collection Summary

* Pages visited: 20
* Languages collected: 15
* Scraping errors: 0

### SQL Queries Performed

#### Query 1

Search for programming languages created from 1990 onwards.

Result:

The query returned no records because the creation year could not be extracted from the processed pages.

#### Query 2

Verification of scraping errors.

Result:

No errors were recorded.

#### Query 3

Distribution of programming languages by paradigm.

Result:

Paradigms were successfully grouped and counted.

---

## Author

Giovanna de Oliveira

