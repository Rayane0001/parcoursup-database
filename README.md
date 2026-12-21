# Parcoursup Database

A PostgreSQL database built from the open data of Parcoursup, the French platform for university admissions. University project (SAE) of my computer science degree.

![Entity-relationship diagram of the database](images/schema.png)

The source is a single CSV file of about 12,000 rows, normalised into six tables: regions, departments, academies, institutions, programmes, and the admission figures of each programme.

## Content

| File | Role |
|---|---|
| [`creation_tables.sql`](creation_tables.sql) | Schema, keys and constraints |
| [`requetes.sql`](requetes.sql) | Commented analysis queries, such as the institutions that admit more vocational than general students |
| [`fonctions.sql`](fonctions.sql) | PL/pgSQL functions, such as the number of institutions in a department |
| [`mise_a_jour.sql`](mise_a_jour.sql) | Statistics table by academy |
| [`MLD.pdf`](MLD.pdf) | Full logical model (the diagram above shows the main columns) |

## Team

Rayane Rousseau and [MeijiRestored](https://github.com/MeijiRestored).
