# Lecture 08 answers

## Exercise

- STEP 1–3 decisions (pass / fail):
  - STEP 1 (run `5457dff`): **pass**. 3 of 3 regression cases passed. pass_rate 1.00, citation_rate 1.00. `instructions 28311a20723b`.
  - STEP 2 (run `no-citations`): **fail**. 0 of 3 passed. Citation ✗ and Expected lecture ✗ in all three cases (Search ✓ and No search error ✓). pass_rate 0.00, citation_rate 0.00. `instructions 189ff346c6ad`. `uv run pytest -q` still gave `30 passed`, and `echo $?` printed `1`.
  - STEP 3 (run `restored`): **pass**. `git diff app/agent.py` was empty, `instructions` went back to `28311a20723b`, and 3 of 3 passed.
- Why STEP 2 failed, based on the runs and traces:
  - I compared the runs in the MLflow runs table. The model was the same (`gemini-3.5-flash-lite`). The instructions fingerprint changed (`28311a20723b` → `189ff346c6ad`) and `citation_rate` went from 1.0 to 0.0. The gate printed `Changed since baseline: Instructions, Evaluation set` in STEP 2 (STEP 1 showed only `Evaluation set`).
  - Search still worked. In all three STEP 2 cases Search ✓ and No search error ✓. I printed `retrieved` from the `gate_result.json` of the `no-citations` run (I did not open the trace screen) and every case had pages: lec01-5steps (1,32) (1,34) (1,37) (1,51) (1,54); lec02-lora (2,51) (2,52) (2,54) (2,60) (2,61); lec03-loop (3,10) (3,12) (3,18) (3,20) (3,21) (3,25) (3,26) (3,54).
  - So the cause was the deleted citation instruction, not the search. The answers had no citation in the form the rule accepts (the excerpts start with "According to Lecture 01, ..." without a page). The unit tests did not notice because they use a fake model (`30 passed`).
- Notes or questions:
  - My first runs were not valid. My `lec08` branch had older course files (`instructions d79b8119c94f` instead of `28311a20723b`), the gate failed 0 of 3 even before any change, and the `sed` command deleted nothing. I reset the branch with `git switch -C lec08 lec08-start`, deleted `.cache/mlflow`, and redid everything. All results here are from the clean runs.
  - `Changed since baseline: Evaluation set` appeared in every run although I did not edit the evaluation file. I think it comes from Windows line endings changing the file hash, but I did not verify this.
  - The model sometimes returned 503 "model is busy". The gate waited and retried (once in STEP 1).
.


## Homework

- Level (Basic / Implementation / Advanced): Basic
- What you did: I ran the same gate 3 times with the backup model. Only the environment variable changed, with no code change: `AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name backup-model --wait 60`. The gate printed `Changed since baseline: Model, Evaluation set`, so Model is the changed category. I compared the run with my STEP 1 run using the MLflow runs table (printed with `mlflow.search_runs`).
- Results:

| Value | STEP 1 (`gemini-3.5-flash-lite`, 3 questions) | backup-model (`gemini-3.1-flash-lite`, 9 questions) |
|---|---|---|
| pass_rate | 1.00 | 0.89 ± 0.19 (8 of 9) |
| citation_rate | 1.00 | 0.89 ± 0.19 |
| latency mean / median / max | 6.0 / 4.4 / 9.3 s | 15.6 / 4.9 / 61.8 s |
| requests_per_question | 2.33 | 2.00 |
| input_tokens (total, per question) | 10,263 (about 3,421) | 20,302 (about 2,256) |
| output_tokens (total, per question) | 515 (about 172) | 2,035 (about 226) |
| model_version | gemini-3.5-flash-lite | gemini-3.1-flash-lite |

  - Quality: Round 1 and Round 2 passed 3 of 3. In Round 3, lec03-loop failed (Citation ✗ and Expected lecture ✗, Search ✓). Its answer began with the same words as the lec03 answer in the `no-citations` run, so it looks like the model skipped the citation instruction in that answer (I did not open the trace to confirm).
  - Speed: the mean (15.6 s) is much higher than the median (4.9 s) because of two slow answers, both lec01-5steps (61.8 s in Round 2 and 48.8 s in Round 3, no retry message). The other 7 questions took 2.8 to 6.0 s (mean about 4.2 s).
  - Usage: fewer model responses per question (2.00 vs 2.33), so fewer input tokens per question, but more output tokens per question (about 226 vs 172).
  - Version: model_version shows the same name as the model in both runs (no extra version suffix).
  - Decision: I would use it as a temporary fallback during an outage, but not as a silent replacement. Quality was lower (8 of 9 vs 3 of 3), and the failure was a missing citation, which is exactly what this gate protects. Nine questions are too few to say the two models are equal. The median speed is close, but the maximum of 61.8 s means a timeout is needed. A different model also has its own rate limit (the homework says rate limits are per model).
- Notes or questions:
  - My first `backup-model` run stopped in Round 2 with `httpx.RemoteProtocolError: Server disconnected without sending a response`. The traceback was in `embed_text` (the embedding call that `search_materials` makes before the model answers), not in the answer model. I ran the command again (with `--wait 60`) and it completed. A backup answer model does not help if the embedding call or the Gemini API itself is down, because both models use the same search.
  - The sample is small (9 questions, one failure changes the rate by 11 points), and the STEP 1 baseline has only 3 questions and one round.

- I used an AI assistant to help me understand some of the steps and the underlying meanings of the answer.