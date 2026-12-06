# Singapore ACRA Software Companies 2026

Structured zero PII sample of Singapore local software development companies registered with ACRA, including UEN identifiers, entity types, incorporation dates, SSIC codes, and official registry URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **172 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (172 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/sg-acra-company-lists/sg-software-development-local-company
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/sg-acra-company-lists/sg-software-development-local-company.md
* **Browse all slices in this family:** https://specstream.ai/data/sg-acra-company-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `uen` | Verified field from SpecStream |
| `name` | Verified field from SpecStream |
| `entity_type` | Verified field from SpecStream |
| `status` | Verified field from SpecStream |
| `inc_date` | Verified field from SpecStream |
| `ssic_code` | Verified field from SpecStream |
| `ssic_label` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
