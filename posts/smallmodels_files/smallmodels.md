---
squisq-outside-in: 1
squisq-output: ../smallmodels.html
squisq-output-format: html
squisq-updatefrommarkdown: true
squisq-html-output: static
---
# Sixteen small AI models, one 12 GB laptop: what actually gets work done

*Two rounds, 2,064 attempts and about 381 hours of AI work, all on one Windows gaming laptop.*

The small model space – targeting high-end phones, GPU-less PCs and lower-RAM Macs – is filled with a lot of innovative models (e.g., LFM, Spark) as well as some mixes of existing models (e.g, Ornith based on Qwen 3.5). We wanted to know which small AI models can do real work in Gezel on an ordinary laptop. Answering questions in chat isn't enough: the test was whether a model can take a request, use its tools, and hand back something that passes a check. So we ran sixteen models through the same 43 tasks, three times each, one attempt at a time, and checked every result.

The short version:

- **Ornith 1.5 9B is the best all-rounder that fits on a 12 GB graphics card.** It passed 106 of 129 attempts.
- **Spark-X2.6 4B matches 9B models at less than half their size**, and generates text at 86 tokens per second.
- **Ternary Bonsai 2.5 27B, squeezed to about two bits per weight, scored second overall** and got the highest quality reviews of the sixteen. That was despite running partly on the CPU, which made a typical attempt take about three times as long as Spark's.
- **Models of about 1 billion parameters can't do this kind of work**, and the 2B to 3B models failed more than half their attempts.
- **A model that doesn't fit on the graphics card can lose its edge.** Granite 4.2 8B scored below its own 3B sibling.
- **When small models fail, they usually hand in wrong work and say they're done, or get stuck repeating themselves.** They seldom fail by being too slow.

One asterisk applies to the comparisons below, and we explain it before the results.


## How we tested

**The laptop:** an AMD Ryzen AI 9 HX 370 with 32 GB of system memory and an NVIDIA GeForce RTX 5070 Ti Laptop GPU with 12 GB of memory, running Windows 11. Every model ran locally through llama.cpp inside Gezel. Only the reviews afterward used a cloud model. Each attempt ran on its own, so no two models competed for the GPU.

**The work:** 43 tasks in four groups. Each task is a real request to Gezel's AI helpers, called gezels, inside the app.

| Group | Tasks | Examples |
| --- | ---: | --- |
| Core | 11 | Build a tic-tac-toe game, a pet shop site and a tank game; migrate a database schema; debug from a symptom; clean messy data; write an incident postmortem |
| Productivity | 13 | Write within strict constraints, follow up on a meeting, build a spreadsheet model, make a PowerPoint deck, write a research brief, plan a week |
| Developer | 10 | Fix bugs, review code and a large pull request, review an API contract and security, refactor a module, fix a bug test-first |
| Complex work | 9 | Multi-step "craftbook" recipes: find the right recipe, change a task midway, run invoices, and write new reusable recipes |

**Passing** means the actual output passed automated checks. For example, the data-cleaning task needs exactly 56 deduplicated customer records in the right shape. When work fails a check, the gezel agents hear what's wrong the way they would from a person, and get up to four deliveries in all to get it right.

**Three attempts per task** gives each model 129 attempts.

**Reviews:** after each round, Claude Sonnet 5.5 rated every deliverable from 0 to 10 on task-specific criteria. It saw the task and the work, but not which model made it or whether it passed. Reviews are advisory and never change a pass or a fail.

## Two rounds, and the asterisk

- **The November round** tested fourteen models from November 11 to 26.
- **The second round** tested Spark-X2.6 4B and Ternary Bonsai 2.5 27B from November 27 to December 1.

The laptop, tasks, repetitions and reviewer were the same, but the second round ran on newer software:

- a newer Gezel;
- llama.cpp v1.0.0 (Gezel native 0.1.63) instead of the release before it;
- the model catalog from a local checkout, because neither new model is in a catalog release yet.

**So Spark's and Bonsai's numbers are not directly comparable with November's.** Some of their results could come from the software rather than the models. To measure that, we're rerunning Gemma 4 E4B, which passed 92 attempts in November, on the new software. Read the cross-round comparisons below as a rough guide until that run is done.

## The results

There are two batches: the November batch of most models, and the December batch that included new models Ternary Bonsai 2.5 and Spark X2.6.

![pasted fc87eb7d ca72 40a0 8738 c398d62116bf](pasted-fc87eb7d-ca72-40a0-8738-c398d62116bf.png)

<img alt="pasted 9fc1a8d6 4862 44d6 8d26 8abad1443501" src="pasted-9fc1a8d6-4862-44d6-8d26-8abad1443501.png" width="659" height="572">

| <br><br><br>Model | Round | Core | Productivity | Developer | Complex work | **Passed** | Tokens/s | Review |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Ornith 1.5 9B | Nov | 26/33 | 32/39 | 26/30 | 22/27 | **106/129** | 62 | 5.9 |
| Ternary Bonsai 2.5 27B (2-bit, partly on CPU) | Dec | 31/33 | 31/39 | 18/30 | 19/27 | **99/129** | 15 | 6.3 |
| Gemma 4 12B | Nov | 29/33 | 34/39 | 23/30 | 12/27 | **98/129** | 26\* | 4.8 |
| Qwen 3.5 9B | Nov | 26/33 | 31/39 | 26/30 | 14/27 | **97/129** | 57 | 5.1 |
| Spark-X2.6 4B | Dec | 24/33 | 32/39 | 24/30 | 17/27 | **97/129** | 86 | 5.7 |
| Gemma 4 E4B | Nov | 27/33 | 36/39 | 17/30 | 12/27 | **92/129** | 125\* | 4.7 |
| Qwen 3.5 4B | Nov | 18/33 | 32/39 | 23/30 | 11/27 | **84/129** | 40 | 4.5 |
| Nemotron 3.5 Bolt E4B | Nov | 24/33 | 27/39 | 18/30 | 10/27 | **79/129** | 106 | 4.5 |
| LFM3 1.7B | Nov | 12/33 | 24/39 | 11/30 | 11/27 | **58/129** | 244 | 4.5 |
| MiniCPM5 2B | Nov | 11/33 | 22/39 | 14/30 | 7/27 | **54/129** | 147 | 4.0 |
| Granite 4.2 3B | Nov | 14/33 | 18/39 | 11/30 | 9/27 | **52/129** | 100 | 3.9 |
| Granite 4.2 8B (partly on CPU) | Nov | 22/33 | 13/39 | 9/30 | 7/27 | **51/129** | 11 | 4.4 |
| Gemma 4 E2B | Nov | 17/33 | 13/39 | 4/30 | 6/27 | **40/129** | 203\* | 3.6 |
| Qwen 3.5 2B | Nov | 8/33 | 11/39 | 6/30 | 4/27 | **29/129** | 196 | 3.4 |
| Qwen 3.5 0.8B | Nov | 2/33 | 1/39 | 1/30 | 1/27 | **5/129** | 298 | 2.5 |
| MiniCPM5 1B | Nov | 0/33 | 0/39 | 0/30 | 3/27 | **3/129** | 295 | 1.4 |

All models are 4-bit builds except Bonsai. *Tokens/s* is the median speed of generating text, taken from the engine's own timings. *Review* is the mean of the reviewer's scores, pooled across tasks.

- The three Gemma models ran with the laptop's GPU limited to 45 W, and the other models at about 77 W, so the Gemma speeds are understated. See "Power settings change the speeds" below.

With three attempts per task, a few passes either way is noise. Treat Bonsai, Gemma 4 12B, Qwen 3.5 9B and Spark (97 to 99) as a tie. Ornith's lead of seven or more passes is more meaningful, but still not decisive.

## What we found

### Ornith 1.5 9B is the one to beat

Ornith passed 106 of 129 attempts, and it was the only model within five passes of the best result in every group. Its real lead is complex work. It passed 22 of 27 multi-step attempts, while no other model passed more than 19, and no other November model more than 14. It also generated text at 62 tokens per second and fit on the graphics card with room to spare.

### Spark-X2.6 4B plays above its size

Spark passed 97 attempts, as many as Qwen 3.5 9B, and more than Qwen 3.5 4B (84) or Gemma 4 E4B (92). It did that at 86 tokens per second while using about 9 GB of the card's 12. Complex work is where small models usually collapse, and Spark passed 17 of 27 there, more than any November model except Ornith. The asterisk of being a later run applies. Even so, it's the strongest result per parameter in the set.

### A 27B model squeezed to two bits holds up, even half on the CPU

Ternary Bonsai 2.5 27B is a 27-billion-parameter model stored at about two bits per weight. It passed 99 attempts, the best core result of the sixteen (31 of 33). Its reviews were also the best of the sixteen, at 6.3.

It doesn't fit on a 12 GB card, though. At the 65,536-token context we treat as the minimum, Gezel placed 30 of its 65 feed-forward blocks on the CPU in every attempt. That brought it to 15 tokens per second, even with drafting from its own built-in predictor. Its median attempt took 11.8 minutes, against Spark's 3.7, and its 129 attempts took 62 hours, against Spark's 36. Eight of its failures were stopped by the time limit, seven of them while the work was still advancing, so its score is probably understated.

### Fitting on the GPU matters more than size

Granite 4.2 8B needed about 15 GB at its catalog's 65,536-token context, so part of it ran on the CPU in every attempt. It generated 11 tokens per second and passed 51 attempts, one fewer than its 3B sibling. Fifty of its 78 failures were stopped for lack of progress or by the time limit, against at most one for any other November model of 3B and up.

Bonsai also ran partly on the CPU and did far better. Gezel's planner kept attention and everything else on the card and moved only feed-forward blocks to the CPU, and Bonsai drafted ahead with its own predictor. It had no stalls at all. The newer software may account for part of that difference. Still, how a model spills off the card matters, and a model that fits entirely is the safer choice.

### At about 1 billion parameters, agentic work falls apart

Qwen 3.5 0.8B and MiniCPM5 1B passed 5 and 3 of 129 attempts, even though they generated text at nearly 300 tokens per second, the fastest in the set. Speed doesn't buy capability.

Between 1.7 and 3 billion parameters, models passed 22% to 45% of their attempts. The surprise there is LFM3 1.7B. It passed 58 attempts, ahead of MiniCPM5 2B and Granite 4.2 3B, and passed as many complex-work attempts (11) as Qwen 3.5 4B.

### The hardest task was cleaning up a spreadsheet

The data-cleaning task merges three messy customer files into one clean list of exactly 56 customers. The traps:

- a hidden byte-order mark;
- commas inside quoted names;
- European-style dates;
- near-duplicate rows whose email addresses differ only in capitals or spaces.

**Across both rounds, 1 of 48 attempts passed**: one of Bonsai's three. A typical miss was a few records short (55 or 50 instead of 56), or a duplicate left in. There is no partial credit: the list is right or it isn't.

Next hardest was writing reusable recipes from scratch:

- a recipe with its own scripted quality check passed 2 of 48;
- turning a one-off job into a recipe that runs again on new data passed 4 of 48;
- a recipe that fans out one run per item in a list passed 4 of 48.

The easiest task was the opposite skill, recognizing that a suitable recipe already exists and using it instead of writing a new one: 46 of 48.

### Productivity work is nearly solved, and complex work separates the models

Every model from Qwen 3.5 4B up passed 31 to 36 of 39 productivity attempts, so that group barely separates them anymore. The same models ranged from 11 to 22 of 27 on complex work. When choosing between capable small models, that's where to look.

### Small models fail by finishing wrong or looping, not by being slow

We sorted all 1,013 failed attempts by how they ended:

| How it ended | Attempts | Share |
| --- | ---: | ---: |
| Handed in work and said it was done, but kept failing the check after repeated feedback | 390 | 38% |
| Got stuck in a loop: repeated an action or a failing edit until automatic recovery gave up, or kept rewriting or re-saving a file without improving it | 442 | 44% |
| Went quiet and stopped making progress | 147 | 15% |
| Stopped by the time limit | 34 | 3% |

Most time-limit stops came from models running partly on the CPU (Granite 4.2 8B and Bonsai) or from the smallest models. For a product, this points away from faster hardware. The thing to improve is catching confident wrong answers and breaking repetition loops, which is why Gezel checks work against concrete criteria instead of taking a model's word that it's done.

### Passing isn't the same as good

The reviewer couldn't see which attempts passed, yet it rated passing deliverables 5.1 on average and failing ones 3.7, so the checks and the reviewer agree on direction. But models with nearly the same pass count differ in quality. Gemma 4 12B passed 98 attempts and averaged 4.8, Spark passed 97 and averaged 5.7, and Bonsai passed 99 and averaged 6.3. The checks test whether the work is correct and complete. The reviewer also weighs how clear and polished it is.

### Power settings change the speeds

Laptops throttle in ways that are easy to miss:

- **Standby.** With the screen off, Windows Modern Standby cut the GPU to about a tenth of its speed. We threw away every result measured that way and reran it with the laptop held awake.
- **Power mode.** Qwen 3.5 9B generated 43 tokens per second with the GPU limited to 45 W and 58 tokens per second at about 77 W.
- **Battery.** Nemotron dropped from about 106 tokens per second to about 60 during a stretch on battery.

The checks are designed so that speed doesn't decide a pass, but a throttled GPU makes long tasks much slower to finish. If you run local models on a laptop, plug it in, use a performance power mode, and keep it from sleeping.

## If you're choosing a model for a 12 GB laptop

- **Best all-rounder:** Ornith 1.5 9B.
- **Fast and capable:** Spark-X2.6 4B. Gemma 4 E4B is the proven alternative, with the best productivity score (36 of 39) and 125 tokens per second even at 45 W.
- **Best quality if you can wait:** Ternary Bonsai 2.5 27B. On a 12 GB card, a typical attempt takes about three times as long as Spark's (because of spillover onto CPU).
- **Prefer a model that fits entirely on the GPU** over a larger one that doesn't.
- **Skip models of about 1 billion parameters** for anything beyond simple chat, and expect those of 2 to 3 billion to fail more often than they succeed.

## Caveats

- **Three attempts per task** is enough to rank groups of models, not to separate models a few passes apart.
- **The two rounds ran on different software**, as explained above.
- **One laptop and one GPU size.** On a card with more memory, Bonsai and Granite 4.2 8B could run entirely on the GPU, and their results would likely change.
- **This measures models inside Gezel**, with its tools, crews and checks, not the models' raw ability in isolation.
- **One AI model did all the reviewing.** Treat the reviews as a second opinion, not ground truth. The smallest models produced few deliverables to review (MiniCPM5 1B only 16), so their review means rest on little.
- **Seven attempts were excluded for infrastructure problems** and count as neither passes nor failures: four early daemon crashes and three unavailable sandboxes.

## What's next

1. **Fit Bonsai entirely on the GPU.** The options are a context below the 64K minimum, an 8-bit KV cache, leaving out its vision projector, turning off its built-in drafting, and a planner change that counts memory differently for models built like Bonsai. We'll check what each would cost and whether a 27B model can run entirely on a 12 GB card.

## The data

Every attempt is published with its outcome, review, speeds and memory, and a hash of each piece of evidence:

- November round: [https://gezel.com/docs/model-scorecard/?round=2026-11-27-windows-spark-bonsai-native-0-1-63](https://gezel.com/docs/model-scorecard/?round=2026-11-27-windows-spark-bonsai-native-0-1-63)
- Spark-X2.6 and Ternary Bonsai round: [https://gezel.com/docs/model-scorecard/?round=2026-11-27-windows-spark-bonsai-native-0-1-63](https://gezel.com/docs/model-scorecard/?round=2026-11-27-windows-spark-bonsai-native-0-1-63)
