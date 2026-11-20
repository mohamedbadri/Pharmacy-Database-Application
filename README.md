# Pharmacy Database Application

A Python application on top of a PostgreSQL pharmacy database, combining application-side queries with business logic pushed into a stored function.

## What it does

- **Customer analytics:** counts the unique customers of a given pharmacy.
- **Order lifecycle updates:** updates order statuses in bulk based on the current year.
- **Rule-based cleanup in the database:** a PL/pgSQL stored function deletes future-dated orders, working through suppliers in order of how many cancelled orders they have, and stops before exceeding a caller-supplied deletion limit. It returns how many orders it actually deleted.

## Design notes

- Parameterized queries through `psycopg2`, never SQL built by string concatenation.
- Logic that must be consistent across clients (the deletion rules) lives in the database as a stored function instead of in application code.
- Test cases exercise each function against a loaded sample dataset.

## Tech

Python, PostgreSQL, PL/pgSQL, psycopg2

## Source code

Built as UC Santa Cruz coursework, so the source is kept private to respect course policy. I'm happy to walk through it with recruiters on request: [LinkedIn](https://www.linkedin.com/in/mohamedsbadri/).
