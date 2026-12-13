# COVID Portfolio Project

A SQL portfolio project exploring COVID-19 case, death, and vaccination data. The analysis uses two input datasets joined on country and date:

- `deaths` - case counts, death counts, population, and location data
- `vaccinations` - new and cumulative vaccination counts

The primary project file is [`Covid portfolio work.sql`](Covid%20portfolio%20work.sql).

## Analysis Included

The SQL script contains queries for:

- Death percentage over time and by location
- Percentage of the population infected
- Countries with the highest infection rates
- Countries with the highest death counts
- Death totals grouped by continent
- Global new cases and deaths by date
- Population versus vaccination totals
- Rolling vaccination totals using a window function
- Reusable CTE and temporary-table examples
- A `Populationvaccinations` view for downstream visualization

## Requirements

- A SQL database containing `deaths` and `vaccinations` tables
- Columns referenced by the queries, including:
  - `deaths.location`
  - `deaths.date`
  - `deaths.population`
  - `deaths.total_cases`
  - `deaths.new_cases`
  - `deaths.total_deaths`
  - `deaths.new_deaths`
  - `deaths.continent`
  - `vaccinations.location`
  - `vaccinations.date`
  - `vaccinations.total_vaccinations`
  - `vaccinations.new_vaccinations`

The script uses SQL Server-style syntax, including `#` temporary tables, `CAST(... AS int/float)`, `DATETIME`, and window functions. Most analytical queries can be adapted to other SQL dialects, but the temporary-table example is SQL Server-specific.

## Getting Started

1. Import the COVID-19 deaths and vaccinations data into tables named `deaths` and `vaccinations`.
2. Ensure both tables contain matching `location` and `date` values.
3. Open `Covid portfolio work.sql` in SQL Server Management Studio or another SQL Server-compatible editor.
4. Run individual queries or groups of queries as needed.

Example join used throughout the project:

```sql
SELECT *
FROM deaths d
JOIN vaccinations v
  ON d.location = v.location
 AND d.date = v.date;
```

## Visualization

The final section creates a reusable view:

```sql
CREATE VIEW Populationvaccinations AS
SELECT d.continent,
       d.location,
       d.date,
       d.population,
       v.new_vaccinations,
       SUM(v.new_vaccinations) OVER (
           PARTITION BY d.location
           ORDER BY d.location, d.date
       ) AS rollingpeoplevaccinated
FROM deaths d
JOIN vaccinations v
  ON d.location = v.location
 AND d.date = v.date;
```

This view can be used as a data source in BI tools such as Tableau or Power BI.
