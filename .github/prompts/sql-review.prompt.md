---
name: sql-review
description: Review SQL code for correctness and performance
agent: ask
tools: []
---

Review the selected SQL Server code according to [SQL Server 專案規範](../SQLServer.instructions.md).

Target SQL:
${selection}

Check for:

- SQL syntax and correctness
- Inefficient queries or missing indexes
- Injection vulnerabilities
- Ambiguous joins and NULL handling
- Compliance with project SQL conventions
- Clear migration and transaction behavior