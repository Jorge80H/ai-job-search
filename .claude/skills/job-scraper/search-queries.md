# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Search Sites

Primary (Colombian job market):
- **computrabajo.com.co** - largest job board in Colombia and LATAM
- **elempleo.com** - second largest Colombian job board
- **linkedin.com/jobs** - LinkedIn job listings (filter: Colombia / your city)
- **magneto.com.co** - tech and professional roles
- **getonbrd.com** - LATAM tech and remote jobs
- **torre.ai** - AI-powered job board, Colombia-based

Secondary (company career pages and other channels):
- **co.indeed.com** - Indeed Colombia
- Direct Google searches with `site:` filters for known target companies
- Company career pages (e.g. `site:empresa.com/careers`)

## Query Categories

Queries are grouped by priority. Each query should be combined with your location terms (e.g. "Bogotá", "Medellín", "Colombia", "remoto") where the site supports it.

### Priority 1: [YOUR_PRIMARY_ROLE_TYPE]

These match your strongest and most desired career direction.

```
site:computrabajo.com.co "[YOUR_PRIMARY_JOB_TITLE]" [YOUR_CITY]
site:elempleo.com "[YOUR_KEY_SKILL]" [YOUR_CITY]
site:linkedin.com/jobs "[YOUR_PRIMARY_JOB_TITLE]" Colombia
site:magneto.com.co "[YOUR_PRIMARY_JOB_TITLE]"
```

### Priority 2: [YOUR_DOMAIN_EXPERTISE]

These match your domain expertise.

```
site:computrabajo.com.co [YOUR_DOMAIN_KEYWORD_1] [YOUR_CITY] OR [YOUR_REGION]
site:elempleo.com [YOUR_DOMAIN_KEYWORD_2] Colombia
site:linkedin.com/jobs [YOUR_DOMAIN_KEYWORD_1] [YOUR_CITY] Colombia
site:getonbrd.com [YOUR_DOMAIN_KEYWORD_1]
```

### Priority 3: [YOUR_ADJACENT_ROLE_TYPE]

Adjacent roles you could pivot into.

```
site:computrabajo.com.co "[YOUR_ADJACENT_TITLE_1]" [YOUR_KEY_SKILL] [YOUR_CITY]
site:magneto.com.co "[YOUR_ADJACENT_TITLE_2]" [YOUR_KEY_SKILL]
site:torre.ai "[YOUR_ADJACENT_TITLE_1]" Colombia
```

### Priority 4: Broader Technical / Remote

Wider net including remote positions (valuable in Colombian tech market).

```
site:getonbrd.com [YOUR_KEY_SKILL] Colombia
site:linkedin.com/jobs "[YOUR_KEY_SKILL]" Colombia remoto
site:computrabajo.com.co "técnico" OR "consultor" [YOUR_DOMAIN] [YOUR_CITY]
site:torre.ai [YOUR_KEY_SKILL] remote
```

## Location Filter

When evaluating results, verify the job location is within reasonable commute distance from your home, or offers remote/hybrid options. Define acceptable areas:
- [YOUR_CITY] and surrounding areas (presencial or híbrido)
- Remote (100% remoto) — always acceptable
- [ACCEPTABLE_CITY_2] — if willing to relocate or travel
- [BORDERLINE_AREA] (borderline — consider if role is exceptional)
- [TOO_FAR_AREA] (too far / relocation not desired)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "fecha desconocida".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [área]" -> relevant category queries + custom focus-specific queries

## Colombian Market Notes

- **Remote work** is widespread in the Colombian tech sector — always include `remoto` or `teletrabajo` variants
- **Salary**: postings may list salary in COP (Colombian Pesos), USD, or SMMLV (salario mínimo). Flag currency and convert when comparing
- **Key hubs**: Bogotá (largest market), Medellín (strong tech ecosystem), Cali, Barranquilla, Bucaramanga
- **Language**: most postings are in Spanish; multinational/remote roles may be in English. Both are valid targets
