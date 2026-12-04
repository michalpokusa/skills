---
name: dont-change
description: Keep the current request read-only when the user asks for analysis, review, or advice without changes.
---

Apply this constraint to the current request only. Use read-only commands and tools to inspect files, logs, configuration, or connected services. Commands that generate files, write caches, start services, or launch containers fall outside this scope.

Leave files, system state, and connected services untouched. Describe any proposed changes in the response.
