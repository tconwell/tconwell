### Tim Conwell

Data engineering, AI and analytics, with 10+ years in the insurance industry.

## [modelcall](https://github.com/tconwell/modelcall)

**AI functions for PostgreSQL. Your database, your model.**

Classify text, extract structured fields, check data quality and reconcile entities with SQL, using Claude, GPT, Gemini or a local model. Every answer is typed and validated, every call is recorded in the database, and anything that would change your schema or master data waits for a person to review it.

```sql
SELECT mod.classify(body, ARRAY['billing', 'bug', 'feature']) FROM support.tickets LIMIT 20;
```

- **Any PostgreSQL, 15 to 18.** Self-hosted or managed, with no superuser and no required extensions.
- **Any model.** Anthropic, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, OpenAI, or a local model through Ollama or vLLM.
- **Semantic data quality.** Finds the values that pass every not-null and format test but aren't what the column is meant to hold, such as "Store pickup" in a `carrier` column.
- **More than one-off calls.** Columns kept current as rows change, reviewed definitions for every table and column, crosswalks to your code sets, entity resolution and bronze-to-silver mappings.
- **Costs you can see.** Estimates before a job runs, budgets, accuracy measured on your own examples, and a ledger of every call.

```bash
pip install "git+https://github.com/tconwell/modelcall@v0.1.0"
modelcall check postgresql://localhost/shop --schema shop --model anthropic:claude-opus-5-5
```

[Read the README](https://github.com/tconwell/modelcall#readme) · [Tutorial](https://github.com/tconwell/modelcall/blob/main/docs/tutorial.md) · Apache-2.0

## [Query Coder](https://github.com/tconwell/querycoder)

**A drag-and-drop SQL query builder that your AI agent sets up for you.**

Claude Code or Codex reads your schema from a read-only connection, your migrations or ORM models, or DDL you paste in, and writes a config of fields, filters and joins. You then build queries in a local UI and save the ones you want to rerun. Query Coder never connects to your database; it only writes SQL for you to review and run.

> Generate a Query Coder config for our Postgres database (orders, customers and products) and launch the UI.

- **Any SQL dialect.** Your config holds your database's own SQL, and the agent has schema queries for PostgreSQL, SQL Server, MySQL, SQLite, DuckDB, Snowflake, BigQuery and Oracle.
- **Only the joins you need.** Each field knows its join, so a query brings in just the tables it uses and their dependencies.
- **Repeatable queries.** Saved queries are plain JSON that rebuild the same SQL every time, from the UI or the CLI, and diff cleanly in pull requests.
- **No dependencies.** It needs only Node.js 20 or newer: no npm packages and no build step. The demo runs in your browser.

```bash
git clone https://github.com/tconwell/querycoder.git && cd querycoder
claude   # or: codex
```

[Try the demo](https://tconwell.github.io/querycoder/) · [Read the README](https://github.com/tconwell/querycoder#readme) · Apache-2.0

### Earlier work

R packages on CRAN, 2021 to 2023: [html5](https://github.com/tconwell/html5), [bsTools](https://github.com/tconwell/bsTools), [pgTools](https://github.com/tconwell/pgTools), [toolbox](https://github.com/tconwell/toolbox), [webdeveloper](https://github.com/tconwell/webdeveloper) and [sqlHelpers](https://github.com/tconwell/sqlHelpers). No longer maintained.
