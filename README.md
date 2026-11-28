### Tim Conwell

Data engineering, applied AI and analytics, with 10+ years in the insurance industry.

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

### Earlier work

R packages on CRAN, 2021 to 2023: [html5](https://github.com/tconwell/html5), [bsTools](https://github.com/tconwell/bsTools), [pgTools](https://github.com/tconwell/pgTools), [toolbox](https://github.com/tconwell/toolbox), [webdeveloper](https://github.com/tconwell/webdeveloper) and [sqlHelpers](https://github.com/tconwell/sqlHelpers). No longer maintained.
