# Evidence

## Understand stage

- The project problem comes from the trader's account of missing repeated mistakes in their own journal. Personas, pattern thresholds and success targets are hypotheses for a pilot.
- Zerodha documents Console Tradebook download in CSV and XLSX, a 365-day download limit, and a separate external tradebook for activity including transfers and corporate actions. [Zerodha Tradebook guide](https://support.zerodha.com/category/console/reports/other-queries/articles/where-can-i-see-all-the-trades-i-ve-taken-for-a-particular-period).
- Delta Exchange India documents separate Fill History and Assets History CSV downloads. Its API documentation confirms a fills CSV endpoint. [Delta export guide](https://www.delta.exchange/support/solutions?articleId=80001216533&categoryId=80000464974&folderId=80000720764), [Delta API documentation](https://docs.delta.exchange/).
- Exact CSV headers, timezone encoding and product units await verification against anonymised exports. Pilot targets await participant data.

## Stage 0 housekeeping

- Commit a172279 (gitignore, Makefile, initial AGENTS.md) and the following commit that expanded AGENTS.md with project, stack, commands and agent rules were made with Claude Code (Claude Opus 5.5), because Codex was unavailable at the time. Each later stage records the tool, model and reasoning effort used.
