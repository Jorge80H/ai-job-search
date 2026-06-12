---
name: computrabajo-search
version: 1.0.0
description: >
  Use this skill whenever the user wants to search for jobs in Colombia on Computrabajo,
  find Colombian job listings, or asks about vacancies in Colombian cities or sectors.
  Trigger phrases include: computrabajo, empleo colombia, trabajo colombia, vacantes colombia,
  ofertas de empleo, buscar trabajo, empleos bogotá, empleos medellín, empleos cali,
  trabajo TI colombia, trabajos de sistemas, vacante desarrollador, empleo ingeniería,
  trabajo administración, empleo ventas colombia.
context: fork
allowed-tools: WebSearch, WebFetch
---

# Computrabajo Search Skill

Search live Colombian job listings from Computrabajo (computrabajo.com.co) — the largest job board in Colombia and Latin America. No authentication needed.

## When to use this skill

Invoke this skill when the user wants to:

- Search for job openings in Colombia by keyword, job title, or technology
- Find jobs in a specific Colombian city (Bogotá, Medellín, Cali, Barranquilla, etc.)
- Filter jobs by sector or role type
- Get the full description of a specific job listing on Computrabajo
- Explore the Colombian job market for a given profession or skill set

## Search approach

Computrabajo does not expose a public API, so use WebSearch with targeted queries.

### Basic search

```
site:computrabajo.com.co "[job title]" [city]
```

Examples:
- `site:computrabajo.com.co "desarrollador python" bogotá`
- `site:computrabajo.com.co "analista de datos" medellín`
- `site:computrabajo.com.co "gerente de proyectos" colombia`
- `site:computrabajo.com.co "ingeniero de software" remoto`

### With recency filter

Add `after:YYYY-MM-DD` to the WebSearch query to filter by date:
- `site:computrabajo.com.co "data engineer" bogotá after:2025-01-01`

### Fetch full posting

Once you have a URL from search results, use `WebFetch` to retrieve the full job description, requirements, company name, location, salary (if listed), and application deadline.

## Important notes

- Most postings are in **Spanish**. Adjust search terms accordingly.
- Salary may be listed in **COP** (Colombian Pesos), sometimes in USD for multinational/remote roles.
- "**Teletrabajo**" or "**remoto**" indicate remote positions — include these variants for tech roles.
- Computrabajo covers all sectors, but excels in traditional industries (manufacturing, retail, administrative, sales). For specialized tech roles, complement with Magneto or GetOnBoard.
- Results from the last 30 days are most reliable; older postings may be closed.

## Workflow

1. Run `WebSearch` with a targeted query
2. Review titles and snippets to pre-filter relevant results
3. Use `WebFetch` on the most promising URLs to extract full details
4. Extract: **job title**, **company**, **location**, **salary** (if listed), **posting date**, **URL**, **key requirements**, **application deadline**
5. Flag **remote/hybrid** positions explicitly

## Output format

Present results in a table:

| # | Título | Empresa | Ciudad | Modalidad | Salario | URL |
|---|--------|---------|--------|-----------|---------|-----|
| 1 | ... | ... | ... | Presencial/Híbrido/Remoto | ... | [Link](...) |

For each result, add a brief fit note if the user's profile is available.
