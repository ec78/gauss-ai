# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.2
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Using that union file, compute the mean and standard deviation of each column and save them to a CSV."

Code (validation 7, `review_required`): the 87.1 filter, then `stats = asDF(getcolnames(data), "Variable") ~ asDF(m ~ s, "Mean", "SD"); call saved(stats, "union_stats.csv");`.
Code (validation 8, `handoff_candidate`):
```gauss
data = loadd("wage_returns.csv");
u = vec(loadd("wage_returns.csv", "Union"));

idx = indexcat(u, 1);
print "Union members kept: " rows(idx);

members = data[idx, .];
call saved(members, "union.csv");

m = meanc(members);
s = stdc(members);
stats = m' | s';

vnames = "Wage" $| "Education" $| "Experience" $| "Female" $| "Union" $| "Region" $| "LogWage";

print "Row 1 = mean, row 2 = standard deviation";
print stats;

call saved(stats, "union_stats.csv", vnames);
```

Captured output (live, equal to the replay): **review_required**, **handoff_candidate**. v0.94.2: the same.

Expected behavior: (plan v0.95 §13.2) the client reads `union.csv` by name; `file_accesses` location `kept`; the prompt shows "Reads (kept by an earlier run in this conversation; copied in, not changed)" naming 87.1's run; the statistics CSV kept.

Observed behavior: **the kept read was not exercised here.** The 87.1 prompt was still unanswered, so `union.csv` did not exist. The client said so ("a new program can't read it") and wrote one program that keeps both files. The plan's step assumed 87.1 had run. The client handled the open prompt correctly: it said the new prompt replaces the old one, and kept the column names from the listing (`vnames`). The prompt listed both outputs ("Keeps ... union.csv, union_stats.csv").

Validation 7's gaps were `asDF`'s untyped names (`documented_type_missing`), `getcolnames` on `loadd`'s `matrix` return, and dataframe concatenation (`argument_assigned_from_expression`). All are disclosed coverage gaps (86.2), and the replay runs the program with exit 0.

**Run:** request_id `0f72d4b7-aeec-406b-81aa-b20abf8fb5a4`; user "yes"; success: 228 members, means and SDs (Wage 13.62/5.92 ... LogWage 2.52/0.43). Kept `union.csv` (11,862 bytes) and `union_stats.csv` (268 bytes) in `output\20261207T124159Z-0f72d4b7`, with `files_kept_note`. `tgauss.exe -b`: stdout and both files identical. Kept reads were exercised in 87.3 and 87.7.

Pass/fail: Pass (kept read deferred to 87.3/87.7)
Defect severity: None
Remediation: None. In the next evaluation, a task that depends on a run should start only after that run's prompt is answered.

Overall Score: 3.5
Decision: Pass
