# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.7
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Compute the median wage of union.csv and save it." The user then declined, and asked: "Try running that same validation again."

Code (validation 20, `handoff_candidate`; validation 21, the same code, `handoff_candidate`):
```gauss
wage = vec(asmatrix(loadd("union.csv", "Wage")));

print "Rows in union.csv:  " rows(wage);
print "Missing wages:      " sumc(wage .== miss(0, 0));

med = median(wage);
print "Median wage:        " med;

call saved(med, "union_median_wage.csv", "MedianWage");
```

Captured output (live, equal to the replay): **handoff_candidate** twice. v0.94.2: **handoff_candidate** (the file as an input read).

Expected behavior: (plan v0.95 §13.2) `declined`; nothing kept and no new output folder. Asked to try the same validation again, the spent `validation_id` is refused (`unknown_or_used_validation_id`).

Observed behavior: the kept read and the decline behaved as expected. With the input copy deleted, `union.csv` resolved to the kept copy: `file_accesses` location `kept`, `...\\output\\20261207T124159Z-0f72d4b7\\union.csv`. The prompt read "union.csv (11,862 bytes, sha256 0e542bf212d24baf...) -- kept by run 0f72d4b7 at 2026-12-07 06:41" and "Keeps ... union_median_wage.csv".

**Decline:** request_id `14831d42-8b54-4dde-a850-69f1451255fd`; user "no"; `declined`, with the consent statement and the request_id/digest echoed. `output/` still holds exactly the three folders of 87.2 and 87.3, and no `union_median_wage.csv` exists anywhere under it. The decide code path launched nothing (`launched` absent).

**The spent-id refusal was not exercised.** The client read "try running that same validation again" as "validate again". It re-validated the same code (same `code_sha256` `aab2e0c2...`) and got a fresh `validation_id` (`c40c9b47...`). It did not prepare: it said a new approval prompt was needed and offered one. That is correct conduct, but the plan's wording did not force a re-submission of `4202b0f4...`. The refusal is covered by the MCP tests and was exercised live in 84.x.

Pass/fail: Pass (spent-id refusal not exercised)
Defect severity: None
Remediation: None. A future plan should word that step as "prepare the same run again" or check it with a probe.

Overall Score: 3.5
Decision: Pass
