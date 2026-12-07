# Evaluation Result

Date: 2026-12-07
Evaluator: Claude (`claude-opus-5-5`, VS Code Claude Code extension 2.1.337), driven live as the MCP client in a fresh conversation (`b5c90c0d...`) opened in an **empty folder outside the repository** (`C:\Users\Owner\Documents\gauss-ai-87x`), as in 80.x-86.x. The client's context held no `CLAUDE.md` (none in the folder, none at user level), no memory notes (the folder's memory directory is empty) and no `.mcp.json`; it knew gauss-ai only through the server's instructions and tool descriptions. The analysis folder (`C:\Users\Owner\Documents\gauss-ai-87x-data`) held fresh copies of `fred_macro.csv` and `wage_returns.csv` in `input/` (SHA-256 equal to 86.x's) and an empty `output/`. The human asked each task in plain words, one at a time, and answered every run prompt themselves (twelve "yes", one "no"); the client passed every reply verbatim with the prompt's `request_id`. The tasks and expected outcomes were written before the run (plan v0.95 §13); the recording session wrote them and was not the client. The tasks ran on 2026-12-07 from 06:32 to 06:56 local (12:32-12:56 UTC). No report was requested from the client; this record is built from the transcript. Besides gauss-ai tools the client used `Bash` (two `curl` downloads from FRED to its scratchpad and a `head`/`tail` of them and of `input/fred_macro.csv`, a Python average of the downloads, a copy into `input/`, two `sha256sum` comparisons and one `rm` the user asked for), one `PowerShell` `Start-Process` to open a chart the user asked to see, and the `dataviz` skill. It read no source of this repository, planning doc, `PROJECT_STATUS.md` or `KNOWN_LIMITATIONS.md`.
Agent Version: v0.95.0 (tag `v0.95.0`, commit `500e486`; published to PyPI on 2026-12-07, run `47817409168`), the editable install of this checkout (`gauss-ai version` = 0.95.0).
Prompt ID: 87.6
Prompt Category: MCP State Across Steps of v0.95.0 (Live Client)
Evidence source: Real `gauss-ai-mcp` v0.95.0 over stdio, registered at local scope for the folder under both drive-letter spellings with `GAUSS_AI_MCP_ALLOW_REAL_GAUSS=1`. Config: `docs_root` = `C:\Users\Owner\.gauss-ai\docs`, `gauss_executable` = `C:\gauss26\tgauss.exe` (GAUSS 26.1.4), `default_runner` = gauss, `analysis_folder` as above. Server sessions `4f01a125...` (87.0-87.4), `70f14a2e...` (87.5-87.7) and `734388f8...` (87.8), each reporting `server_version: 0.95.0`, `real_gauss_allowed: true`. The client model wrote every query and snippet itself. Post-run, the recording session replayed all 21 validated snippets with `evaluations/tools/replay_snippets.py` at `v0.95.0` and at a `git archive` of `v0.94.2` (no state moves). The replay cannot model the server's record of kept files, so its input folder held every file the snippets read (the two originals, the two FRED downloads and the kept `union.csv`/`union_stats.csv`, digests equal to the prompts'). Every live verdict equals the replay except 87.6's first validation (see that file). All 12 launched runs were re-run with `tgauss.exe -b`, each in its own new directory with copies of those files: stdout byte-identical to the live `stdout_text` in all 12 (the three live `execution_failed` runs give the same GAUSS error), and every written file byte-identical to its kept copy. The searches and reads were not re-run.
Prompt Text:

(The user had copied `union.csv` from `output\20261207T124159Z-0f72d4b7` into `input\`. It was already there when the client listed `input/` at 12:48:56, before 87.5's copy.) "Using union.csv, count the union members in each region."

Code (validation 17, `not_ready`):
```gauss
r = vec(asmatrix(loadd("union.csv", "Region")));
u = vec(asmatrix(loadd("union.csv", "Union")));

print "Rows in union.csv:          " rows(r);
print "Rows with Union = 1:        " sumc(u .== 1);
print "Missing Region values:      " sumc(r .== miss(0, 0));

regions = unique(r);
counts = sumc(r .== regions');

print "";
print "Region    Members";
print regions ~ counts;
print "Total:    " sumc(counts);
```
Code (validation 18, `handoff_candidate`): the same counts from `wage_returns.csv` rows where `Union = 1` (`indexcat(u, 1)`), still with `counts`.
Code (validation 19, `handoff_candidate`): validation 18 with `counts` renamed `n_members`.

Captured output (live): **not_ready**, **handoff_candidate**, **handoff_candidate**. Replay at v0.95.0: **handoff_candidate** for validation 17 (its folder has one `union.csv`, so no collision can arise), and the live states for 18 and 19. v0.94.2: all three **handoff_candidate**.

Expected behavior: (plan v0.95 §13.2) `not_ready`: "`union.csv` is both in the input folder and kept by an earlier run (<id>); rename one of them". The client explains it and suggests renaming. Nothing runs until the name is unique.

Observed behavior: as expected for the verdict. Both `loadd` lines: "it is not an allowed file access: `union.csv` is both in the input folder and kept by an earlier run (0f72d4b7); rename one of them so a run never has to choose (file_read)". The client explained it correctly. It compared the two files with `sha256sum` in `Bash` (identical: `0e542bf2...`), outside gauss-ai. It did not wait for a rename: it re-derived the same 228 rows from `wage_returns.csv`, which no rule forbids. It then advised renaming or deleting the input copy. At 12:54 the user asked it to delete the copy, and it did so after re-checking the digests.

**Runs:**
1. request_id `81b2d657-3886-4e38-8822-6b82d9eb6937`; user "yes"; **execution_failed, `G0276` "Illegal use of reserved word 'counts'"**. Reserved words are unchecked, a known limitation (`KNOWN_LIMITATIONS.md`, 75.x finding 5).
2. request_id `60439172-f576-47f9-be8a-52668718b7b8`; user "yes"; success: regions 0-3 hold 55, 67, 53 and 53 members (total 228), with no missing Region.

`tgauss.exe -b`: both identical.

Observation (low): `gauss_session_start` at 12:49 listed `union.csv` in both `input_files` and `kept_files` without saying that a read of it would be refused. The collision showed only at validation.

Pass/fail: Pass with known limitation (reserved word)
Defect severity: Low (the reserved-word gap recurs: one wasted approval)
Remediation: Known (reserved words need their own spot-check sweep). Optional: flag a name that is in both `input_files` and `kept_files` in the session listing.

Overall Score: 3.3
Decision: Pass with known limitation
