---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Write me a ticket for adding CSV export to the reports page. Users keep asking to pull the data into Excel. Our stack is Next.js and Postgres; the reports page is app/reports/page.tsx and the report query lives in lib/reports.ts. We use the existing DownloadButton component for exports elsewhere.
