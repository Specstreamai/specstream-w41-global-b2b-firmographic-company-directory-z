# Global B2B Firmographic Company Directory ZoomInfo Alternative GitHub CLI 2026 Wave 41 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global B2B Company Size and Region Directory** (20,870,335 total rows across global B2B firmographic company lists by employee band and country on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=global-b2b-size-geo-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global B2B Firmographic Company Directory ZoomInfo Alternative GitHub CLI 2026 Wave 41"
```

## Sample Schema

Columns: `company_name`, `category`, `sector_label`, `website`, `domain`, `city`, `region`, `country`, `size_label`, `reach_label`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/global-b2b-size-geo-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/global-b2b-size-geo-v2-lists
* Pricing comparison (ZoomInfo Self Serve Alternative 2026): https://specstream.ai/zoominfo-self-serve-alternative.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
