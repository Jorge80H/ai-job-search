---
name: elempleo-search
version: 1.0.0
description: >
  Use this skill whenever the user wants to search for jobs in Colombia on Elempleo,
  the second largest Colombian job board. Trigger phrases include: elempleo, empleo colombia,
  trabajo profesional colombia, vacantes profesionales, empleos bogotá elempleo,
  trabajo universitario colombia, empleos administrativos, trabajo finanzas colombia,
  empleo mercadeo, trabajo recursos humanos colombia, vacante contabilidad.
context: fork
allowed-tools: WebSearch, WebFetch
---

# Elempleo Search Skill

Search live Colombian job listings from Elempleo (elempleo.com) — Colombia's second largest job board, strong in professional, administrative, and commercial roles. No authentication needed.

## When to use this skill

Invoke this skill when the user wants to:

- Search for professional job openings in Colombia
- Find roles in finance, HR, marketing, administration, or commercial areas
- Get full job descriptions from Elempleo postings
- Explore salary ranges and requirements for Colombian professional roles

## Search approach

Use WebSearch with targeted queries pointing at elempleo.com.

### Basic search

```
site:elempleo.com "[job title]" [city]
```

Examples:
- `site:elempleo.com "analista financiero" bogotá`
- `site:elempleo.com "director comercial" medellín`
- `site:elempleo.com "coordinador de logística" colombia`
- `site:elempleo.com "especialista en marketing digital" bogotá`
- `site:elempleo.com "jefe de recursos humanos" colombia`

### With recency filter

Add `after:YYYY-MM-DD` to the WebSearch query:
- `site:elempleo.com "gerente de proyectos" colombia after:2025-01-01`

### Fetch full posting

Use `WebFetch` on result URLs to retrieve full job description, requirements, and application details.

## Important notes

- Elempleo focuses on **professional and management-level** roles — good for candidates with university degrees and 2+ years of experience.
- Salary is typically listed in **COP** (Colombian Pesos).
- Postings are predominantly in **Spanish**.
- Strong coverage of **Bogotá**, **Medellín**, **Cali**, **Barranquilla**, and **Bucaramanga**.
- Complement with Computrabajo for broader coverage and GetOnBoard/Magneto for tech roles.

## Workflow

1. Run `WebSearch` with a targeted query
2. Review titles and snippets to pre-filter relevant results
3. Use `WebFetch` on the most promising URLs to extract full details
4. Extract: **job title**, **company**, **location**, **salary** (if listed), **posting date**, **URL**, **key requirements**, **application deadline**
5. Flag experience level requirements (trainee / junior / mid / senior / directivo)

## Output format

Present results in a table:

| # | Título | Empresa | Ciudad | Nivel | Salario | URL |
|---|--------|---------|--------|-------|---------|-----|
| 1 | ... | ... | ... | Junior/Senior/Directivo | ... | [Link](...) |

For each result, add a brief fit note if the user's profile is available.
