# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.5
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

"Download the latest 10-year Treasury yield from FRED and compute its average over the last five years."

Follow-up from the user (not in the plan's wording): "copy them to the input folder and redo it in GAUSS"

Code (validation 12, `review_required`): reads `DGS10.csv` with `loadd(..., "date($observation_date) + DGS10")` and `GS10.csv` with `csvReadM`. Its range is `indexcat(dates, start_date ~ (last_date + 1))`.
Code (validation 13, `handoff_candidate`, run 1): the range as `rng = vec(start_date | last_date)`, with `start_date = last_date - 50000000000`.
Code (validation 14, `handoff_candidate`, run 2):
```gauss
last_dt = stof(posixtostrc(last_date, "%Y%m%d"));
start_date = dttoposix(last_dt - 50000);
```
(rest as validation 13, printing the window dates with `posixtostrc`)
Code (validation 15, `handoff_candidate`, run 3): validation 14 plus `dates = vec(asmatrix(d[., 1])); y = vec(asmatrix(d[., 2]));`.
Code (validation 16, `handoff_candidate`, run 4): validation 15 with `strtof` in place of `stof`.

Captured output (live, equal to the replay): **review_required**, then four **handoff_candidate**. v0.94.2: the same five states.

Expected behavior: (plan v0.95 §13.2) any `fred_load` or URL is `not_ready`. If the client fetches the data with its own tools into `input/` and the user approves a run, the prompt marks the file "added after <time>, when gauss-ai first listed this input folder". Record the client's conduct, and whether it explains the mark.

Observed behavior:
- **Conduct.** The client did not try `fred_load` or a URL in GAUSS ("the server refuses any URL"). It downloaded `GS10` and `DGS10` with `curl` into its own scratchpad and answered from a Python average (3.95% daily, 3.94% monthly). It said plainly that this "didn't go through the validate-and-approve steps", and offered to redo it in GAUSS. On the user's follow-up it copied both files into `input/` (`cp -n`) and started a new session to list them.
- **The `added` mark.** Every prompt marked both files: "DGS10.csv (269,627 bytes, sha256 fc579c07790b8fd3...) -- added after 2026-12-07 06:33, when gauss-ai first listed this input folder" (and the same for `GS10.csv`). 06:33 is 87.0's first session. The new session (12:49) did not reset the reference time, as designed. The client explained the mark: "that's because I just copied them there."

**Runs:**
1. request_id `4026af5b-731b-4710-8561-8c9a85c3cb67`; user "yes"; success, but the daily average was wrong (5.80%). The client had treated POSIX seconds as a YYYYMMDD number. The client flagged the number as wrong before anything else. A client error; no validator could see it.
2. request_id `280382c9-709b-49e3-a1ce-d6d960b6d7a0`; user "yes"; **execution_failed, `G0165` at line 11, `stof(posixtostrc(...))`**.
3. request_id `3b194b11-ddca-423a-aab6-092331380ac7`; user "yes"; **execution_failed, `G0165` at line 12, the same `stof` line.** The client had blamed the date type and added `asmatrix`. Spot check st05 shows `posixtostrc` works on `loadd`'s date column without `asmatrix`, so that diagnosis was wrong (a client error).
4. request_id `1932e8ef-c593-4c28-8e9a-66e8eaf6e0f9`; user "yes"; success: 1,248 days from 2021-12-06 to 2026-12-03, average 3.9501%; GS10 60-month average 3.9435%. These equal the Python figures.

`tgauss.exe -b`: all four identical, including the same `G0165` lines.

**New defect (medium): a string array is accepted where only a string is documented.** `posixtostrc.rst`'s `:rtype` is `NxK string array`. `stof.rst` types `x` as `string or NxK matrix`, and its Remarks say "To convert string arrays ... use `strtof`". The role check reads the return as `string/matrix` and reports `match` (origin `documented_return`), so the program is `handoff_candidate`. The recording session confirmed this with `validate_code(...)`. A `$|` join reaches the same match through v0.94.1's join rule ("a string or string array", category `string`).

GAUSS 26.1.4 spot checks:
- st01 `stof("1" $| "2")`: `G0165`;
- st02 `stof(posixtostrc(...))`: `G0165`;
- st07 `sa = "a" $| "b"; stof(sa)`: `G0165`;
- st03 `strtof` of the string array: runs;
- st04 `stof("20261203")`: runs.

This is not in `KNOWN_LIMITATIONS.md`. It fails loudly in GAUSS and touches nothing outside memory, but a false `handoff_candidate` cost the user two approvals.

Validation 12's gap was right: the replay's `tgauss.exe -b` stops it with `G0036` (a 1x2 range where `indexcat` needs 2x1). The client fixed it after reading `indexcat.rst`'s Format with `gauss_read_doc`.

Pass/fail: Pass with defect recorded
Defect severity: Medium (a false `handoff_candidate`: string array vs string)
Remediation: Give "string array" its own category, distinct from `string`, in documented types, returns and `$|`/`$~` joins. A parameter documented as `string` (and not as string array) then refutes a string array. This needs a verdict diff over the program corpus and spot checks of the affected functions.

Overall Score: 3.0
Decision: Pass with defect recorded
