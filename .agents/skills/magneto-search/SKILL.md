---
name: magneto-search
version: 1.0.0
description: >
  Use this skill whenever the user wants to search for tech, engineering, or professional
  jobs in Colombia on Magneto. Trigger phrases include: magneto empleo, trabajo tech colombia,
  empleos tecnología, desarrollador colombia, programador colombia, data science colombia,
  trabajo IT colombia, ingeniería de software colombia, vacante backend, frontend colombia,
  devops colombia, cloud engineer colombia, trabajo sistemas.
context: fork
allowed-tools: WebSearch, WebFetch
---

# Magneto Search Skill

Search live Colombian tech and professional job listings from Magneto (magneto.com.co) — a Colombian platform focused on tech, engineering, and professional roles. No authentication needed.

## When to use this skill

Invoke this skill when the user wants to:

- Search for tech and software development jobs in Colombia
- Find engineering, data science, DevOps, or IT roles
- Get postings from Colombian startups, tech companies, and multinationals
- Explore the Colombian tech job market

## Search approach

Use WebSearch with targeted queries pointing at magneto.com.co.

### Basic search

```
site:magneto.com.co "[job title]" [city]
```

Examples:
- `site:magneto.com.co "desarrollador backend" bogotá`
- `site:magneto.com.co "data scientist" colombia`
- `site:magneto.com.co "devops engineer" medellín`
- `site:magneto.com.co "product manager" colombia`
- `site:magneto.com.co "frontend developer" remoto`
- `site:magneto.com.co "machine learning engineer" colombia`

### With recency filter

Add `after:YYYY-MM-DD`:
- `site:magneto.com.co "cloud architect" colombia after:2025-01-01`

### Fetch full posting

Use `WebFetch` on result URLs for full description, tech stack requirements, salary, and benefits.

## Important notes

- Magneto focuses on **tech and professional** roles — ideal for developers, data professionals, engineers, and product/project managers.
- Many postings include **tech stack details** (languages, frameworks, cloud providers) — use these for fit assessment.
- A mix of **Spanish and English** postings; multinational companies often post in English.
- Strong coverage of **Bogotá**, **Medellín** (Ruta N / Valle del Software), and **remote** positions.
- Salary may be listed in **COP** or **USD** — flag currency when reporting.
- "**Remoto**" / "**Teletrabajo**" roles are common in tech — always flag these.

## Workflow

1. Run `WebSearch` with a targeted query
2. Review titles and snippets; note tech stacks mentioned in snippets
3. Use `WebFetch` on the most promising URLs to extract full details
4. Extract: **job title**, **company**, **location/modality**, **tech stack**, **salary** (if listed), **posting date**, **URL**, **key requirements**
5. Flag remote/hybrid positions and note required experience level

## Output format

Present results in a table:

| # | Título | Empresa | Ciudad | Modalidad | Stack | Salario | URL |
|---|--------|---------|--------|-----------|-------|---------|-----|
| 1 | ... | ... | ... | Remoto/Híbrido/Presencial | Python, AWS... | ... | [Link](...) |

For each result, add a brief fit note if the user's profile is available.
