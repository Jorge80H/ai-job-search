---
name: getonboard-search
version: 1.0.0
description: >
  Use this skill whenever the user wants to search for LATAM tech jobs or remote
  opportunities on GetOnBoard (getonbrd.com). Trigger phrases include: getonboard,
  get on board empleo, trabajo remoto latam, tech jobs latam, remote jobs colombia,
  startup jobs latam, trabajo remoto desarrollador, empleos remotos colombia,
  trabajo 100% remoto, remote developer colombia, vacante remota tech.
context: fork
allowed-tools: WebSearch, WebFetch
---

# GetOnBoard Search Skill

Search tech and remote job listings from GetOnBoard (getonbrd.com) — the leading platform for tech talent in Latin America. Strong focus on startups, scaleups, and remote-first companies hiring across LATAM including Colombia.

## When to use this skill

Invoke this skill when the user wants to:

- Find remote or LATAM-based tech jobs
- Search for roles at Latin American startups and tech companies
- Find positions that accept applicants from Colombia (even if company is in Chile, Mexico, or Argentina)
- Get salary ranges (GetOnBoard often lists salary bands)

## Search approach

GetOnBoard has a public API and also appears in web search results. Use both.

### WebSearch approach

```
site:getonbrd.com "[job title]" Colombia
site:getonbrd.com "[job title]" remote LATAM
```

Examples:
- `site:getonbrd.com "software engineer" Colombia`
- `site:getonbrd.com "data analyst" remote`
- `site:getonbrd.com "backend developer" LATAM`
- `site:getonbrd.com "product designer" Colombia`

### API approach (optional, for structured data)

GetOnBoard exposes a public JSON API:
```
https://www.getonbrd.com/api/v0/jobs?q=[keyword]&page=1&per_page=20
```

Use `WebFetch` on this URL to get structured job data including salary ranges, remote status, and required skills.

### Fetch full posting

Use `WebFetch` on job URLs to retrieve full description, tech stack, salary band, and company info.

## Important notes

- GetOnBoard is **remote-first** — most roles accept candidates from anywhere in LATAM including Colombia.
- **Salary is often listed in USD** (monthly or annual), making it easy to compare internationally.
- Many postings are in **English or Spanish** — both are common.
- Strong for: software development, data, design, product management, DevOps, QA.
- Less strong for: traditional industries, operations, sales, finance.
- Companies are often **startups and scaleups** — culture tends to be agile, English-friendly.

## Workflow

1. Run `WebSearch` with targeted query, OR use the JSON API via `WebFetch`
2. Review results; note salary bands and remote status
3. Use `WebFetch` on promising job URLs for full details
4. Extract: **job title**, **company**, **location/remote policy**, **salary band** (USD), **tech stack**, **posting date**, **URL**, **key requirements**
5. Flag whether Colombia is explicitly accepted (most remote roles are LATAM-wide)

## Output format

Present results in a table:

| # | Título | Empresa | Modalidad | Salario (USD) | Stack | URL |
|---|--------|---------|-----------|---------------|-------|-----|
| 1 | ... | ... | 100% Remoto / LATAM | $X–$Y /mes | ... | [Link](...) |

For each result, add a brief fit note if the user's profile is available.
