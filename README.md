# Web Crawling of Programming Languages

Academic project developed in Python for collecting data from Wikipedia using web crawling and web scraping techniques.

## Technologies

* Python
* urllib
* BeautifulSoup
* Pandas
* SQLite
* SQL

## Project Overview

The crawler accesses the Wikipedia list of programming languages and visits individual language pages.

Information extracted:

* Name
* Creation year
* Creator
* Programming paradigm
* Typing discipline
* Wikipedia URL

The collected data is stored in SQLite tables and analyzed through SQL queries.

## Database Tables

### linguagens

Stores the extracted information for each programming language.

### paginas_visitadas

Stores information about visited pages and HTTP status codes.

### erros_scraping

Stores scraping errors and exceptions.

## Results

* 20 pages visited
* 15 programming languages collected
* 0 scraping errors recorded

## Author

Giovanna de oliveira
