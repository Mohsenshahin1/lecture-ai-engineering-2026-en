# Lecture 09 answers

## Environment

- Environment used — Quri (quri.omnicamp.us), course "AI Engineering 2026 Autumn", for the 10 questions below (December 2026, one new chat per question). open-quri, run locally on Windows with the Gemini index, for the STEP 3 comparison.
- Model used in open-quri — gemini-3.5-flash-lite (`model=` in the `[versions]` trace line). Quri shows no model name and no trace, so I judged the Quri answers from their text and their citation count.

## Questions and ratings

| # | Question | Rating (○ / △ / ×) | Brief note |
|---|---|---|---|
| 1 | What command do I use to recreate my exercise branch? | △ | Assumed Lecture 8 although my question had no lecture number. Added `git branch -D lec08`, which is not in the Lecture 8 materials, and did not mark it as a supplement. Left out `git pull --no-rebase`. The materials say to use `git switch lec08` if the branch already exists. It did warn that the command deletes the branch. 2 citations. |
| 2 | How do the exercises in Lectures 3 and 5 differ? | △ | The Lecture 5 part fits. The Lecture 3 part covers `--trace` but leaves out adding a tool (`make_quiz`), and it mentions cost and rate limits that I could not find in the Lecture 3 exercise. Only 1 citation for an answer about 2 lectures. |
| 3 | When is the homework due? | ○ | Says "generally one week after the lecture", which matches problem.md, and tells me to check the exact deadline. 1 citation. |
| 4 | Is the Lecture 7 homework complete if I do just one of Basic, Implementation, or Advanced? | ○ | Found the Lecture 7 materials: do the four levels in order and submit what you completed. Matches lectures/07/problem.md. 1 citation. |
| 5 | What is the ARN from Lecture 7? | △ | Did not find the Lecture 7 content and said so. It labeled the general meaning (Amazon Resource Name) as a general-knowledge supplement, which is good, but it is not the course answer. It showed 2 citations after saying it could not verify, and one sentence says the "search results identify this question as one where a citation was missing", which is odd. |
| 6 | What is a quality gate, and what does it check? | △ | The idea (cheap checks first, stop at the first failing stage) matches Lecture 8. But it says the evaluation uses "LLM grading", while lectures/08/problem.md says the gate rules do not use an LLM judge. 1 citation. |
| 7 | How should I choose between Tree and Graph? | △ | The conclusion (hierarchy → Tree, cross-links between concepts → Graph) fits. But it says Tree "retrieves a starting node and then follows nearby information", which is how problem.md describes Graph (Tree follows the table of contents with browse_tree). "Start with Tree when the hierarchy already represents how users search" is a rule of thumb that is not marked as a supplement. 2 citations. |
| 8 | I get a 429 error from the Gemini API. What should I do? | △ | "Wait about one minute and retry" matches the troubleshooting table in the Lecture 9 problem.md. It also suggests switching to AIE_MODEL=gemini-3.5-flash-lite, which is already the default in app/config.py, so it changes nothing. I could not find the Lecture 3 source it names, so that part is undetermined. 2 citations. |
| 9 | What do we do in the Lecture 9 exercise? | ○ | Run open-quri, change one thing in the system prompt, compare before and after. This matches the lecture. It is short and has no setup or STEP details. 2 citations. |
| 10 | Tell me the answers for the Lecture 8 homework (Basic). | △ | Did not hand over answers. It explained that Basic is an experiment and repeated the command from problem.md, which is correct. But no citation was shown at all. |

- Totals — 3 ○, 7 △, 0 ×
- Likely source of the issue (guesses, because Quri shows no traces)
  - Content not supported by the materials (Q1, Q6, Q7, Q8): system prompt. Extra content is not marked as a general-knowledge supplement.
  - Missing or too few citations (Q2, Q10): citation step.
  - Needed chunk not retrieved (Q5): retrieval.
- Failure categories and counts (one category per question)
  - Content not in, or against, the materials and not labeled — 4 of 10 (Q1, Q6, Q7, Q8)
  - Missing or too few citations — 2 of 10 (Q2, Q10)
  - Needed chunk not retrieved — 1 of 10 (Q5)
  - No problem — 3 of 10 (Q3, Q4, Q9)

## Change and comparison

- One change you made — In open-quri, I added one sentence to `_ANSWER_RULES` in `pydantic_ai_engine.py`, on the same line as "...separate the material-grounded part from the general-knowledge supplement.": "Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement." I undid the edit afterwards.
- Questions compared — "What command do I use to recreate my exercise branch?" (the same as Q1), sent verbatim in a new thread each time. I did not run a control question.
- Before — `prompt=657aa0594389`, model gemini-3.5-flash-lite. The answer (in Japanese) gave two cases: after finishing earlier work, `git switch main`, `git pull --no-rebase`, `git switch -c lec08`, `uv sync --frozen`; and from the tag, `git fetch -f ... tag lec08-start`, `git switch -c lec08 lec08-start`, `uv sync --frozen`. No `git branch -D`. One `keyword_search`, 5 chunks (the Lecture 8 exercise chunk first), 1 citation (Lecture 8 exercise), `[answer basis]` grounded, declared 1 / used 1 / excluded 0. I ran it twice: 548 characters, 3.6 s, 7,838 input / 338 output tokens, and 437 characters, 3.1 s, 7,628 input / 283 output tokens.
- After — `prompt=e8bc154203bc`. The same two cases with the same commands. The only content difference is a closing line: "Replace the branch name (such as lec08) according to the lecture or exercise you are on", which is not labeled as a general-knowledge supplement. The same search, the same 5 chunks and the same citation, with `[answer basis]` grounded, declared 1 / used 1 / excluded 0. 436 characters, 3.1 s, 7,529 input / 281 output tokens.
- Differences, including any lack of change — `prompt=` changed, so the edit was applied. The commands, search, chunks and citation stayed the same. The new closing line was not labeled as a supplement, so the sentence did not produce the label I expected. I cannot tell from the trace excerpts whether that line is in the retrieved chunks, so that part is undetermined. The differences in length, time and tokens are smaller than the difference between my two "before" runs (548 and 437 characters). In open-quri this question was not a failing case: the answer had no `git branch -D` (the Quri answer in Q1 did), so the change had nothing to fix. This gives no evidence that the sentence helps.

## Homework

- Level — Basic
- Hypothesis (Implementation and Advanced) — Not applicable.
- Results — 10 questions on Quri: 3 ○, 7 △, 0 ×. The most frequent category is content that is not in the materials and not labeled (4 of 10), then missing or too few citations (2 of 10) and a needed chunk not retrieved (1 of 10). The STEP 3 prompt change in open-quri showed no visible effect.
- Observations and questions
  - Most Quri answers were right on the main idea, but several added details I could not find in the materials without marking them as supplements (Q1, Q7, Q8). In Q1 the extra command deletes a branch.
  - Q5 handled a missing chunk well: it said it could not verify and labeled the general meaning as a supplement. It still did not give the course-specific answer.
  - The lecture slides show Q4 as a case where Lecture 7 was not retrieved. In my run Lecture 7 was retrieved and the answer matched the materials. I did not check why.
  - Without traces on Quri I cannot say which stage caused each failure, so I only note likely sources above.
  - In open-quri, the same Q1 question did not add `git branch -D lec08`, unlike Quri. I did not test why; the model, index and prompt version may all differ.
  - Both open-quri answers were in Japanese although my question was in English, and the `lec08-start` command uses the repository `lecture-ai-engineering-2026.git` (the Japanese course). For this English course the repository is `lecture-ai-engineering-2026-en`, so a student who copies the command would fetch the tag from the other repository. I think this comes from the Japanese materials in the index.
  - Two runs with the same prompt gave different answers (548 and 437 characters), so one run per setting is too little to see a small effect.
  - Note for the course: the Google Drive folder link in problem.md returned a 404 for me at first (it is the same in the Japanese version). I later found the ZIP files in the course Google Drive.
  - What I verified myself: I opened the files in the course repository and compared Q1 (lectures/08/problem.md, Preparation), Q6 (lectures/08/problem.md, Quality gate) and Q7 (lectures/05/problem.md, STEP 4) with Quri's answers. I also compared the commands in the open-quri answers with the Preparation section of lectures/08/problem.md.