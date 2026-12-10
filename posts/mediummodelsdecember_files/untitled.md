---
squisq-outside-in: 1
squisq-output: ../mediummodelsdecember.html
squisq-output-format: html
squisq-updatefrommarkdown: true
squisq-html-output: static
---
# Qwen4 and four more: bigger local models on a DGX Spark

*Five models, 43 tasks, 645 attempts. Qwen4 35B-A3B kept pace with Qwen 3.8 27B, the most dependable model in the round, and finished in 9 hours instead of 23.*

Our [last post](https://bendyline.com/posts/smallmodels.html) put sixteen small models through Gezel's tests on a 12 GB gaming laptop. This one goes the other way: larger models for machines with a lot of memory, all on an NVIDIA DGX Spark. Two of them are new to our tests, Qwen4 35B-A3B and MiniCPM5 15B-A2.5B. The other three are the strongest local models we had already measured.

As before, the question is whether a model can do real work inside Gezel: take a request, use its tools, and hand back something that passes a check. Each model ran the same 43 tasks, three times each.

The short version:

- **Qwen 3.8 27B is still the most dependable.** It passed 127 of 129 attempts, and one of its two misses was a single word short.
- **Qwen4 35B-A3B can't be told apart from it on passes or on quality, and it finished all 129 attempts in 8.7 hours instead of 23.2.** It is weaker at writing new craftbooks and at building games.
- **Qwen 3.8 Flash Next did the best-looking work** of the five, by a clear margin, but it finished less of it (116 of 129), and it took 43 hours.
- **Inkling 2 Mini sits in the middle** (122 of 129), and it runs faster than it did in November.
- **MiniCPM5 15B-A2.5B is the fastest and lightest, and last** (110 of 129).
- **After the round, we found four bugs in our own grading.** The numbers below are corrected, the raw numbers are beside them, and the order of the five models is the same either way.

## How we tested

**The machine:** a DGX Spark, which pairs NVIDIA's GB10 chip with 128 GB of memory shared by the CPU and GPU, running Linux. Every model ran locally through llama.cpp v1.1.1 on CUDA inside Gezel, one attempt at a time. Only the reviews afterward used a cloud model. The round ran from December 4 to December 9.

**The work:** the same 43 tasks as the small-model round, in four groups: core (build games and sites, debug, clean data), productivity (constrained writing, research briefs, spreadsheets, slide decks), developer (fix bugs, review code, refactor) and complex work (multi-step craftbooks, Gezel's reusable recipes, including writing new ones). [How we test models](https://gezel.com/docs/how-we-test-models/) has the full list.

**Passing** means the output passed automated checks, such as a test suite going green or a slide deck that was actually delivered. Three attempts per task gives each model 129 attempts, and 645 in all.

**Reviews:** Claude Sonnet 5.5 rated the deliverables of 19 of the 43 tasks from 0 to 10 on task-specific criteria. Reviews are advisory and never change a pass or a fail.

**The models** all ran with their catalog settings:

| Model | Kind | Download | Drafter | Context |
| --- | --- | ---: | --- | ---: |
| Qwen 3.8 27B (Q4) | Dense | 16.5 GB | DFlash2 | 256K |
| Qwen4 35B-A3B (Q4) | Mixture of experts, about 3B active | 32.9 GB | None | 1M |
| Inkling 2 Mini 26B-A3B (NVFP4) | Mixture of experts, about 3B active | 17.6 GB | DSpark | 256K |
| Qwen 3.8 Flash Next 180B-A6B (4-bit) | Mixture of experts, about 6B active | 93.7 GB | None | 64K |
| MiniCPM5 15B-A2.5B (Q4) | Mixture of experts, about 2.5B active | 9.1 GB | None | 512K |

Two terms in that table:

- A **mixture-of-experts** model holds many specialist blocks but uses only a few for each word it writes. It needs the memory of its full size, but runs at roughly the speed of its active size.
- A **drafter** is a small helper that guesses the next few words so the big model can check several at once, which speeds up writing. Qwen4 and Flash Next both have drafters published, but their catalog entries don't use them yet, so their speeds here are without one.

## The results

|   | Qwen 3.8 27B | Qwen4 35B-A3B | Inkling 2 Mini | Flash Next | MiniCPM5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Passed (of 129)** | **127** | **124** | **122** | **116** | **110** |
| As first graded | 111 | 108 | 104 | 101 | 92 |
| Core (of 33) | 33 | 33 | 31 | 33 | 27 |
| Productivity (of 39) | 38 | 39 | 39 | 33 | 31 |
| Developer (of 30) | 30 | 29 | 30 | 28 | 30 |
| Complex work (of 27) | 26 | 23 | 22 | 22 | 22 |
| Review (0 to 10) | 6.58 | 6.60 | 6.35 | **7.18** | 5.77 |
| Writing speed (tokens/s) | 37.1 | 52.1 | 52.5 | 29.3 | 84.4 |
| All 129 attempts | 23.2 h | 8.7 h | 15.4 h | 43.0 h | 11.8 h |

With three attempts per task, a few passes either way can be noise. So we also compared each model with Qwen 3.8 27B task by task. The range in brackets is where the true difference likely falls (a 95% interval). "Yes" means the difference holds up even after allowing for making four comparisons at once.

| Compared with Qwen 3.8 27B | Pass rate | Real difference? | Review | Real difference? |
| --- | --- | --- | --- | --- |
| Qwen4 35B-A3B | −2.3 points (−7.8 to +2.3) | No | +0.02 (−0.21 to +0.24) | No |
| Inkling 2 Mini | −3.9 (−8.5 to 0.0) | No | −0.26 (−0.51 to −0.04) | Weak |
| Qwen 3.8 Flash Next | −8.5 (−15.5 to −2.3) | Likely | +0.59 (+0.35 to +0.84) | Yes |
| MiniCPM5 15B-A2.5B | −13.2 (−21.7 to −5.4) | Yes | −0.83 (−1.12 to −0.56) | Yes |

## What we found

### Qwen 3.8 27B: still the one to beat

Qwen 3.8 27B missed two attempts out of 129. One was a retry loop while turning a job into a reusable recipe. The other was an outage notice of 139 words, against a floor of 140. It is the slowest model here apart from Flash Next, even with its drafter: 37 tokens per second, and 23.2 hours for the whole scorecard.

### Qwen4 35B-A3B: just as good, in well under half the time

Qwen4 is Qwen's first open Qwen4 model, and the headline of this round. Its pass rate is 2.3 points below Qwen 3.8 27B's, a gap that could easily be zero, and its reviews are the same (6.60 against 6.58). It passed every productivity attempt.

It finished all 129 attempts in 8.7 hours, against 23.2. Two things add up to that:

- **It writes faster:** 52 tokens per second against 37, without a drafter, and it reads prompts more than twice as fast.
- **It reads much less:** 7.1 million tokens over the whole scorecard, against 20.3 million.

The difference is largest on complex work, the long multi-step tasks: 3.9 hours against 15.7.

Where it falls short:

- **Writing new craftbooks.** Four of its five misses were here. Twice it invented a `"fanout"` field instead of using the real way to declare per-item work, and Gezel quietly dropped the field instead of refusing it. That was our bug, and Gezel now refuses unknown fields. Twice more it stumbled on a recipe's scripted quality check.
- **Games.** Its tic-tac-toe, tank and pet shop builds were reviewed lower: 5.78 on average, against 6.44 for Qwen 3.8 27B.

Gezel runs it with a million-token context, and the whole machine's memory still peaked at 69 GB at most.

### Qwen 3.8 Flash Next: the best work, but less of it, and slowly

Flash Next was reviewed highest on every task group, and it was the only model to score 7 or above on all three games. On developer work it beat Qwen 3.8 27B's reviews by 0.86.

But it passed 8.5 points fewer, mostly in productivity (33 of 39) and in turning a one-off job into a recipe (0 of 3, two of them hurt by a bug on our side described below). It was also the slowest model by far: 29 tokens per second, and 43 hours for the scorecard, almost twice any other model. It writes 1.6 to 3 times as many tokens as the others, and with no drafter, every one of them costs time.

Speed cost it directly, too. Two spreadsheet attempts hit the 60-minute limit while stuck at 5 of 6 checks, and in one security review a stop cut off a turn that was still working. Leaving those three out, which flatters Flash Next, its gap shrinks to 6.2 points.

It is also a 93.7 GB download, and the machine's memory peaked at 77 GB in a typical attempt, so this is a model for 128 GB machines.

### Inkling 2 Mini: in the middle, and faster than in November

Inkling passed 122 of 129, a gap that could still be noise, and was reviewed a little lower, mostly on developer work (0.60 lower, the same direction as in November). Five of its seven misses were in craftbook tasks, mostly writing new ones.

It is noticeably faster than in our November round: 21% faster at writing and 43% faster at reading prompts, with its drafter accepting 76% of its guesses. That fits the speedups in llama.cpp v1.1.1.

Inkling is also the top local model in our [docbench](https://bendyline.com/posts/docbench.html) document-work tests, at 85 of 100. Document work and multi-step agent work are different skills, and this is a good example: the same model can lead one and sit mid-table in the other.

### MiniCPM5 15B-A2.5B: fast and light, but last

MiniCPM5 was the fastest model on every measure: 84 tokens per second, and a median attempt of 1.8 minutes. It also used the least memory, about 33 GB for the whole machine in a typical attempt. And it is a 9.1 GB download.

But it passed 110 of 129, clearly below the others, and was reviewed lowest. Three tasks beat it in every attempt:

- **Writing code until a read-only test suite passes:** it never got the tests to pass.
- **The outage notice:** 83 to 100 words, against a floor of 140.
- **A recipe that fans out one run per item:** it never declared the fan-out.

It also rambled until Gezel stopped it five times. No other model did that more than once.

## Our grading bugs

As first graded, five craftbook tasks failed in every one of their 75 attempts across the five models. A task that no model ever passes is more likely a broken test than five broken models, so we investigated, and found four bugs in our test harness:

| What was wrong | Attempts regraded | Now pass |
| --- | ---: | ---: |
| On this machine, craftbooks with a contract run as "outcome" tasks that are judged on their result, but the grader still checked the recipe's intermediate steps | 61 | 58 |
| The test looked for the week plan's report in the wrong folder | 15 | 15 |
| The code review failed when a model didn't open a brief that only repeated the request | 7 | 7 |
| The grader counted the wrong run of a fan-out craftbook | 3 | 3 |

We fixed each bug, then re-checked every failed attempt's saved files with the corrected checks. Nothing was rerun or re-reviewed, and an attempt counted as a pass only if nothing was left failing. 83 results changed from fail to pass. The checks that remain still demand the real deliverable: the delivered deck, code that passes its tests, a task that finished. The three regraded attempts that still fail are genuine failures.

Two failures caused by bugs on our side still count, because they changed what ran rather than how it was graded. In one task, the test sent its feedback to the Meester, who started a second task that competed for the engine. And one of Flash Next's refactors stalled on a deadlock in how Gezel's crew members consult each other. Both are fixed for future rounds.

## Against November

Qwen 3.8 27B and Inkling also ran in our November round on the DGX Spark. Their pass rates are the same or slightly better, and their reviews are unchanged. Qwen 3.8 27B's speed is unchanged, while Inkling writes 21% faster and reads prompts 43% faster. The engine, Gezel and the grading all changed between the rounds, so this is a description, not a controlled comparison.

## If you're choosing a bigger local model

These are models for machines with a lot of memory, such as a DGX Spark, a Mac with 64 GB or more, or a PC with a large graphics card.

- **Most dependable:** Qwen 3.8 27B. It missed 2 of 129.
- **Best balance:** Qwen4 35B-A3B. It is level with Qwen 3.8 27B on passes and quality, and much faster. Check its work if you ask it to write new craftbooks.
- **Best-looking work, if you have more memory and time:** Qwen 3.8 Flash Next.
- **For document work:** Inkling 2 Mini, which leads [docbench](https://bendyline.com/posts/docbench.html) and is a 17.6 GB download.
- **For speed on a smaller budget:** MiniCPM5 15B-A2.5B, but expect it to miss about one attempt in seven.

## Caveats

- **Three attempts per task** is enough to separate groups of models, not models a few passes apart.
- **One machine and one engine.** Speeds on a Mac, or with MLX, will differ.
- **This measures models inside Gezel**, with its tools, crews and checks, not the models' raw ability in isolation.
- **One AI model did all the reviewing**, on 19 of the 43 tasks. Treat the reviews as a second opinion, not ground truth.
- **The pass counts are corrected** for our grading bugs, as described above. The raw counts are published beside them.
- **Qwen4 and Flash Next ran without drafters**, and Flash Next with the 64K context its catalog entry sets.
- **A power outage** interrupted MiniCPM5's last set of complex-work tasks. The attempt in progress is not scored, and the two tasks that hadn't run yet were run on their own afterward. No finished attempt was run twice.

## What's next

1. **Drafters for Qwen4 and Flash Next.** Both have drafters published, and llama.cpp v1.1.1 can run them. We'll measure each model with and without one before turning it on.
2. **Kolibri 1.1** was planned for this round, but llama.cpp v1.1.1 can't load it yet. We'll test it when it can.

## The data

Every attempt is published with its outcome, review, speeds and memory, along with the corrections and the raw verdicts:

- This round in the scorecard: [https://gezel.com/docs/model-scorecard/?round=2026-12-04-spark-native-0-1-66](https://gezel.com/docs/model-scorecard/?round=2026-12-04-spark-native-0-1-66)
- The round's own page: [https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/](https://gezel.com/docs/model-scorecard/2026-12-04-spark-native-0-1-66/)
- The full write-up: [https://gezel.com/docs/assets/scorecards/2026-12-04-spark-native-0-1-66/README.md](https://gezel.com/docs/assets/scorecards/2026-12-04-spark-native-0-1-66/README.md)
- Every attempt, one row each: [https://gezel.com/docs/assets/scorecards/2026-12-04-spark-native-0-1-66/trials.csv](https://gezel.com/docs/assets/scorecards/2026-12-04-spark-native-0-1-66/trials.csv)
