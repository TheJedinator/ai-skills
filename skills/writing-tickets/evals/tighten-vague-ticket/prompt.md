---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Can you fix this ticket before I assign it to our coding agent? It's for the search feature.

---
Title: Implement search performance improvements

Description:
Search is slow and needs improvement. We should make it faster and more scalable. Add a Redis caching layer for search results, with a 5 minute TTL, and update the search endpoint to use it. Also add a loading indicator to the search page while results load. Also we should refactor the query builder and add some cleanup while we're in there. This should improve user experience significantly.
