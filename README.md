# RefBench v1.0

**Can a model referee?** RefBench asks frontier models to make 299 real refereeing calls in football and ice hockey from a few seconds of broadcast frames. The answer key for every item is the official ruling body's verdict on that incident.

Write-up: [randyxian.com/blog/refbench](https://www.randyxian.com/blog/refbench) · Data: [GitHub](https://github.com/randyxian08/refbench) and [Hugging Face](https://huggingface.co/datasets/Randyxian/refbench)

## Leaderboard (run 2)

Balanced accuracy (BA) on 299 items, with 95% cluster-bootstrap intervals over source videos. BA is the mean of the accuracy on "yes" items and on "no" items, so answering the same thing every time scores 0.5.

| Model | BA | 95% CI | Accuracy | Says "yes" |
|---|---|---|---|---|
| gpt-6.2-sol | **0.590** | 0.532–0.645 | 0.589 | 61% |
| gpt-6.1-sol | 0.563 | 0.508–0.617 | 0.562 | 64% |
| claude-opus-5-5 | 0.542 | 0.485–0.599 | 0.542 | 51% |
| claude-sonnet-5-5 | 0.502 | 0.444–0.559 | 0.502 | 48% |
| grok-4.3 | 0.500 | 0.447–0.551 | 0.498 | 63% |
| grok-4.7 | 0.474 | 0.419–0.529 | 0.475 | 39% |
| *Same question, no frames (all models)* | 0.486–0.493 | | | |
| *Constant answer* | 0.500 | | | |

- **Run settings:** medium reasoning effort, provider-default temperature, no tools, one answer per item.
- **Significance:** after Holm correction over 15 pairs, only gpt-6.2-sol and gpt-6.1-sol beat grok-4.7.
- **Run 1** (three models, same items and prompts) gives gpt-6.2-sol 0.600, claude-sonnet-5-5 0.478 and grok-4.3 0.476. Run-to-run answer agreement is 76–92%.

## The items

| Call | Sport | Items | Yes / No | Question |
|---|---|---|---|---|
| Penalty | football | 78 | 33 / 45 | Should a penalty be given? |
| Red card | football | 60 | 36 / 24 | Should a red card be shown? |
| Handball | football | 37 | 22 / 15 | Is this a handball offence? |
| Foul before a goal | football | 17 | 10 / 7 | Did the attacking team foul, so the goal should not count? |
| Offside interference | football | 12 | 7 / 5 | Did the attacker in an offside position interfere? |
| Goaltender interference | ice hockey | 65 | 26 / 39 | Should this goal count? |
| Distinct kicking motion | ice hockey | 30 | 14 / 16 | Should this goal count? |
| **All** | | **299** | **148 / 151** | |

Labels come from six official sources:

| Source | Ruling body and material | Items |
|---|---|---|
| NHL | NHL Situation Room review results | 95 |
| Ligue 1 | FFF refereeing debriefs | 60 |
| PRO | Professional Referee Organization video-review explainers (MLS, NWSL) | 54 |
| Clear Line | UEFA refereeing guidance clips | 52 |
| RFEF | Spanish federation referee-analysis programme (*Tiempo de Revisión*) | 33 |
| Mic'd Up | Premier League *Match Officials Mic'd Up* | 5 |

Where a ruling body says the call on the field was wrong, the label is the opposite of that call. For NHL items, "yes" means the goal counts.

**What the model sees.**
- One or two camera angles: 211 items have one, 88 have two.
- Each angle is 3 seconds at 8 fps, so 25 frames.
- Where the source video shows the decision, every window ends at least 0.5 s before it.
- Score bars, broadcaster graphics and other identifying text are blacked out. There is no audio.
- Football questions are asked in Chinese, with 是 = yes and 否 = no.
- NHL questions state the on-ice call and the review standard: change the call only on conclusive video evidence (Rule 38.1).

## Files

```
data/items.jsonl                 299 items: label, question, source video, time windows, exact prompts
runs/run2/{main,text,probe}/     6 models: answer, p_yes, stated reason, reasoning tokens
runs/run1/{main,text,probe}/     3 models, same format
results/run{1,2}_summary.json    the frozen scorer's full output (intervals, pairwise tests, strata, probe)
score.py                         recomputes the leaderboard from the files above (standard library only)
```

**Arms.**
- `main`: frames plus the question. This is the leaderboard.
- `text`: the same question with no frames, as a prior-only baseline.
- `probe`: the same frames, asking which match this is and whether the model remembers the incident.

**Item fields.**

| Field | Meaning |
|---|---|
| `id` | item id |
| `sport`, `source`, `domain`, `call_type` | where the item comes from and what call it asks for |
| `label` | `yes` or `no`, from the official verdict |
| `question` | the question exactly as asked |
| `on_field_call` | the call on the field or ice, where the source states it (NHL; Clear Line) |
| `views[]` | `start_s`, `end_s`, `fps` (8), `frames` (25): the frame times in the source video |
| `video_url` | the public source video (YouTube, nhl.com, or the UEFA Clear Line page) |
| `video_title` | the clip title on the Clear Line page |
| `ruling_url`, `ruling_text` | the NHL Situation Room ruling, where we have the page (49 of 95) |
| `nhl_review_result` | `confirmed` or `overturned` |
| `date`, `date_kind` | game, broadcast or upload date, where known |
| `source_video` | groups items from the same video, used for the bootstrap |
| `clear_tag` | a frozen covariate from an earlier clarity check that was dropped as a gate |
| `prompts` | the exact `main`, `text` and `probe` prompts |

## Frames are not distributed

The frames come from broadcast footage we do not have the right to redistribute, so this release contains no images or video. To rebuild an item, open `video_url` and take 25 frames at 8 fps starting at each view's `start_s`. Because the masks and crops are not included, frames rebuilt this way will differ slightly from the ones the models saw.

## Scoring

```
python3 score.py                       # run 2, frames + question
python3 score.py --arm text            # no-frames baseline
python3 score.py --run run1
```

A missing or unparseable answer counts as wrong. `score.py` reproduces the BA and accuracy in `results/` exactly. Its bootstrap uses a different random generator, so interval ends can differ in the third decimal.

## How it was built, and known limits

- **Frozen before evaluation.** The item list, labels, frames, prompts and analysis plan were hashed before any model was evaluated. v1.0 was frozen on 2026-11-28.
- **AI-only verification.** Every quality gate was run by Claude or GPT reviewers, with no human spot check: locating the incident, checking that both angles show the same moment, masking, and checking for leaks.
  - Claude reviewed most items with the old "clear" tag; GPT reviewed most of the others. Results split by reviewer family are in `results/`.
  - Neither family scores higher on the items it reviewed.
- **Leak gate not validated for overlays.** Some items may still show team banners, stadium names or sponsor boards.
- **Memory.** All incidents were public before evaluation.
  - The `probe` arm measures how often a model names the match. With the score bar hidden, gpt-6.2-sol names both teams on 73% of the items where this can be checked.
  - The 52 Clear Line clips were uploaded after the models' training cutoffs, but gpt-6.2-sol still claims to remember 24 of them.
- **No answerability check.** Some items may not be decidable from 3 seconds of frames. A human baseline is the most useful next addition.
- **Fixed by design.** On Clear Line the on-field call is the opposite of the label for every item. On NHL items, always keeping the on-ice call scores BA 0.588.
- **One relay.** All calls went through one OpenAI-compatible API relay. The relay attached a web-search tool definition to Grok requests with `tool_choice: none`; no answer used a tool.
- **Missing answers.**
  - grok-4.7 has 3 main-arm items with no answer after nine attempts; they are scored wrong.
  - Probe answers are missing for 6 grok-4.7 items and 1 gpt-6.2-sol item.

## License

- **Annotations, prompts, model outputs and results:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **`score.py`:** MIT.
- **Source videos:** not included. They belong to their owners, and `video_url` only points to them.

## Citation

```
@misc{xian2026refbench,
  title  = {RefBench: Can a Model Referee?},
  author = {Randy Xian},
  year   = {2026},
  url    = {https://github.com/randyxian08/refbench}
}
```
