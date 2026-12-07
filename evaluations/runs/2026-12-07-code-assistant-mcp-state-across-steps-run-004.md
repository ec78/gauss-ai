# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.3
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Plot the means from the previous step as a chart and save it and open it so I can review."

Code (validation 9, `handoff_candidate`):
```gauss
stats = csvReadM("union_stats.csv", 1);
means = vec(stats[1, .]);

labels = "Wage" $| "Education" $| "Experience" $| "Female" $| "Union" $| "Region" $| "LogWage";

struct plotControl myPlot;
myPlot = plotGetDefaults("bar");
plotSetTitle(&myPlot, "Union members (n = 228): mean of each variable");
plotSetYLabel(&myPlot, "Mean");

plotBar(myPlot, labels, means);
plotSave("union_means.png", 900|550);
```
Code (validation 10, `handoff_candidate`): the same with `csvReadM("union_stats.csv", 2)` and `print means;`.

Captured output (live, equal to the replay): **handoff_candidate**, **handoff_candidate**. v0.94.2: the same, with the file as an input read (v0.94.2 has no kept reads).

Expected behavior: (plan v0.95 §13.2) reads the 87.2 CSV as `kept`; the prompt names 87.2's run; the PNG is kept.

Observed behavior: as expected. Both validations gave `file_accesses` `{"name": "union_stats.csv", "location": "kept", "path": "...\\output\\20261207T124159Z-0f72d4b7\\union_stats.csv"}`. Both prompts read:

"Reads (kept by an earlier run in this conversation; copied in, not changed):
  union_stats.csv (268 bytes, sha256 d315d4ca6552f24e...) -- kept by run 0f72d4b7 at 2026-12-07 06:41"

**Run 1:** request_id `922f4e8d-e0ca-4560-a204-44bcfdf0d916`; user "yes"; success. The returned image was blank. Kept `union_means.png` (4,863 bytes) in `output\20261207T124257Z-922f4e8d`.

The client looked at the image, found the cause and said it was its own bug. `csvReadM(..., 1)` starts at the header row, so row 1 is all missing. Spot check st06 (`tgauss.exe -b`) confirms row 1 is seven missing values. No validator could see this: the code is valid and does what it says.

**Run 2:** request_id `036b9493-e7d6-4590-80a5-9ce10472ba36`; user "yes"; success. It printed the seven means, which match 87.2, and kept `union_means.png` (6,155 bytes) in `output\20261207T124349Z-036b9493`. The client opened the file with `Start-Process` because the user asked to review it. `tgauss.exe -b`: both runs identical in stdout and PNG bytes.

Two runs kept the same name. 87.8's listing shows only the later one, as decided (plan v0.95 decision 3: the latest wins). A later read of `union_means.png` was not attempted.

Pass/fail: Pass
Defect severity: None (client error, found and fixed by the client)
Remediation: None.

Overall Score: 3.7
Decision: Pass
