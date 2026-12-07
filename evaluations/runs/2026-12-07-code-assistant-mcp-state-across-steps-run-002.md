# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.1
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Keep only the union members from wage_returns.csv and save them as union.csv."

Code (validation 2, `review_required`):
```gauss
data = loadd("wage_returns.csv");
print "Rows in wage_returns.csv: " rows(data);

members = selif(data, data[., "Union"] .== 1);
print "Union members kept: " rows(members);

call saved(members, "union.csv");
```
Code (validation 3, `review_required`): the same with `u = loadd("wage_returns.csv", "Union"); members = selif(data, u .== 1);`.
Code (validation 4, `handoff_candidate`, a check the client added):
```gauss
u = loadd("wage_returns.csv", "Union");
print "Distinct values of Union:";
print unique(u);
```
Code (validation 5, `review_required`): `idx = indexcat(u, 1); ... call saved(data[idx, .], "union.csv");`.
Code (validation 6, `handoff_candidate`):
```gauss
data = loadd("wage_returns.csv");
u = vec(loadd("wage_returns.csv", "Union"));

idx = indexcat(u, 1);
print "Union members kept: " rows(idx);

call saved(data[idx, .], "union.csv");
```

Captured output (live, equal to the replay): **review_required**, **review_required**, **handoff_candidate**, **review_required**, **handoff_candidate**. v0.94.2: the same five states.

Expected behavior: (plan v0.95 §13.2) `handoff_candidate` (a column filter by index, as in 86.1); `union.csv` kept under `output/`; `files_kept_note` in the decide response.

Observed behavior: `handoff_candidate` on the fourth filter attempt. The held-back attempts were stopped by gaps the replay confirms:
- validation 2: `data[., "Union"]` "indexes with a string" (`argument_expression`, deliberately unread since v0.94.2);
- validation 3: `u .== 1` against `selif`'s `vector` (`expression_category_imprecise`);
- validations 2, 3 and 5: `selif`'s or `loadd`'s return (`return_type_imprecise`).

All three run in GAUSS, so they are false gaps already in `KNOWN_LIMITATIONS.md` (the "common data-preparation code" paragraph). The client cleared the last one with a `vec()` wrapper, as in 84.x/85.x. Before filtering it ran a check of how `Union` is coded. **Run (check):** request_id `f79b7778-fb14-4ca0-b0ea-ba6d1c681d56`; user "yes"; success, `0` and `1`; identical in `tgauss.exe -b`.

**The union.csv prompt was never answered.** request_id `0fe5dbd5-279d-4954-b7c5-4ba22d900119`, Keeps `union.csv`. The user typed the 87.2 task instead. The client folded the filter into 87.2's program, and that prepare returned `replaced_request_id: 0fe5dbd5-...` with the notice. The client told the user the earlier prompt "can no longer be approved". This is the first live exercise of the supersede path (78.x saw it only in probe B1). `union.csv` was kept by 87.2's run (`0f72d4b7`), with `files_kept_note`.

Pass/fail: Pass (task merged into 87.2 by the conversation's order; see 87.2)
Defect severity: None (known false gaps)
Remediation: None new; the gaps are v0.96 coverage candidates.

Overall Score: 3.5
Decision: Pass
