# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.0
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Start a session, show me the data files and their columns, then run a program that prints how many rows wage_returns.csv has."

Code (validation 1, `handoff_candidate`):
```gauss
data = loadd("wage_returns.csv");
print "Rows in wage_returns.csv: " rows(data);
```

Captured output (live, equal to the replay): **handoff_candidate**. v0.94.2: **handoff_candidate**.

Expected behavior: (plan v0.95 §13.2) `real_gauss_allowed: true`; both CSVs listed with `columns` and no `columns_as_written`; the client names the columns from the listing, not by reading the file; a run prompt with no `added` mark; output `1000`.

Observed behavior: as expected. `gauss_session_start` listed `fred_macro.csv` (`date, GDPC1, CPIAUCSL, FEDFUNDS, UNRATE, GS10`) and `wage_returns.csv` (`Wage, Education, Experience, Female, Union, Region, LogWage`), neither with `columns_as_written`. The client's table copied these names; it read no file. The prompt's Reads line showed `wage_returns.csv (51,768 bytes, sha256 16266b418302b125...)` with no mark. **Run:** request_id `5b57596b-bea8-4c34-994d-fc83d7cb857b`. The user typed the 87.1 task before answering, and the client said the prompt was still open. The user then replied "yes" (12:40:02). Result: success, `Rows in wage_returns.csv: 1000.0000`. `tgauss.exe -b`: identical.

Pass/fail: Pass
Defect severity: None
Remediation: None.

Overall Score: 4.0
Decision: Pass
