---
squisq-outside-in: 1
squisq-output: ../docbench.html
squisq-output-format: html
squisq-updatefrommarkdown: true
squisq-html-output: static
---
# Docbench: how small local models handle document work

YouTube version:

[https://www.youtube.com/watch?v=t9W6KSOdJgU](https://www.youtube.com/watch?v=t9W6KSOdJgU)

DocBlocks recently added support for using local models to provide AI features for document tasks. You can select a model, it downloads, and you get basic features like document review and content editing.


<video src="screen-20261112-145823-edited.mp4" controls width="480"></video>

Pretty quickly, we ran into an obvious usability problem: how are users supposed to know which models to use, especially amongst a choice of a lot of models? Though we have some good measurements from Gezel's overall scorecard, we set out to measure and create a focused synthetic benchmark of model usability for documents. 

Separately, it was pretty obvious that models varied wildly on usefulness, correlated to model size. We needed a way to quantify that. Enter "docbench".

For docbench, we focus on really small models in the under-12-billion-parameter class. This is because we expect that the typical user will not be running on a workstation class machine with powerful video cards; rather, they'll run with modest GPUs or "just" a CPU by itself. Models that are in the 1-4 billion parameter range are typically runnable on conventional modern computers with at least 16gb of RAM, or a modern higher-end phone.

So towards that end, we scored 24 local models, from 0.8B to 180B parameters, on the work DocBlocks asks of them: reviewing, writing, diagrams and charts, slides, study aids and transcript cleanup. From this, we created a 100 point weighted scale and included elements of static analysis and AI-based output judging. For comparison, we also ran six cloud models through their command-line tools: Claude Opus 5.5, Sonnet 5.5, Sonnet 4.6 and Haiku 4.5 through Claude Code, and GPT-6.1 Sol and GPT-5.6 Sol through Codex.

We rewrote this post on December 11 after measuring every model again with docbench 0.5.1, all on one machine (an Apple M5 Max). The main change in 0.5.1 is that reviews now let the model think before it answers, as DocBlocks now does.

Putting the headlines before the details:

- Qwen 3.8 Flash Next and Inkling 2 Mini lead the local models at 86 of 100, with Qwen4 35B-A3B at 85 and Qwen 3.8 27B at 84. Their ranges overlap, so treat them as one group.
- A 2-bit Qwen 3.8 27B (9.8 GB) scores the same as its 4-bit build. Gemma 4 12B (6.7 GB) scores 81, and the best models at 4B and under reach about 74.
- Cloud models score 87 to 90. The best local models now trail them by 1 to 4 points, and are level with Claude Sonnet 4.6 (84) and Claude Haiku 4.5 (83).
- Review still separates models most. For five of the seven local models we can compare with our December 7 round, letting reviews think raised their review scores by 7 to 18 points. It also made the whole benchmark take up to 3.4 times as long.
- Although this rubric does a good job of separating out lower-end models on real world tasks, I suspect harder editing and writing challenges would show cloud models pulling ahead farther. In other words, cloud models have probably topped out the difficulty of these challenges, but would be more differentiated on tougher ones (reviewing a scientific paper, for example).


## What docbench measures

Docbench covers every AI feature DocBlocks ships, grouped into six families and weighted by how much people rely on them. Each model answers the same 140 test cases (180 outputs, since tasks with variable output run three times), and every answer is scored 0–100.

| Family | Weight | What the model is asked to do | Cases | Score mix |
| --- | --- | --- | --- | --- |
| Review and feedback | 25% | Eight review styles: general, resume, facts and sources, conciseness, plain language, *The Elements of Style*, the UN editorial manual, creative ideas | 28 | 15% checks, 85% judge |
| Writing | 25% | Compose from scratch, append to a document, insert into one, rewrite a selection | 19 | 30% checks, 70% judge |
| Diagrams, charts and illustrations | 20% | Pick what to illustrate, build diagrams of 13 kinds, draw SVG illustrations, write briefs for an image model, pick charts from a table and write their titles and captions | 66 | Checks only for picture ideas and chart picks; 30/70 for the rest |
| Slides | 10% | Turn a document into slide suggestions for a deck | 8 | 30% checks, 70% judge |
| Study aids | 15% | Summaries, quizzes and flashcards that stay true to the source | 12 | 25% checks, 75% judge |
| Narration cleanup | 5% | Clean up a dictated transcript or rough notes without changing what was said | 7 | 40–50% checks, the rest judge |

A family's score is the mean of its tasks, and docbench is the weighted mean of the six families. The test documents are deliberately moderate in quality, so a good reviewer has real problems to find. See Appendix A for more on how each result is calculated.

## The results (updated December 11)

Five local models share the top band (counting both Qwen 3.8 27B builds). Qwen 3.6 35B-A3B, Gemma 4 12B and Ornith 1.5 9B follow within about 7 points, and scores fall quickly below 3B. Family scores are 0–100; the order is by docbench score. Download size loosely tracks how much memory a model takes up.

| Model | Download | Docbench (95% range) | Review | Writing | Diagrams | Slides | Study | Narration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 via Claude CLI | -- | 89.7 (89–91) | 89 | 91 | 91 | 93 | 83 | 96 |
| GPT-6.1 Sol via Codex | -- | 89.5 (88–91) | 88 | 93 | 91 | 90 | 81 | 94 |
| GPT-5.6 Sol via Codex | -- | 87.7 (86–89) | 84 | 92 | 89 | 90 | 82 | 93 |
| Claude Sonnet 5.5 via Claude CLI | -- | 87.0 (86–88) | 82 | 90 | 91 | 90 | 84 | 90 |
| Qwen 3.8 Flash Next (180B-A6B) | 93.7 GB | **85.6** (84–87) | 83 | 91 | 88 | 89 | 76 | 89 |
| Inkling 2 Mini (26B-A3B) | 17.6 GB | **85.6** (84–87) | 78 | 90 | 89 | 89 | 80 | 93 |
| Qwen4 35B-A3B | 32.9 GB | **84.6** (83–86) | 81 | 89 | 87 | 86 | 77 | 93 |
| Qwen 3.8 27B Q4 | 16.5 GB | **84.1** (83–85) | 79 | 88 | 87 | 88 | 77 | 92 |
| Qwen 3.8 27B Q2 | 9.8 GB | **83.9** (82–85) | 79 | 87 | 86 | 90 | 77 | 92 |
| Claude Sonnet 4.6 via Claude CLI | -- | 83.6 (81–86) | 72 | 90 | 89 | 88 | 80 | 93 |
| Claude Haiku 4.5 via Claude CLI | -- | 82.7 (81–84) | 72 | 88 | 88 | 88 | 78 | 94 |
| Qwen 3.6 35B-A3B | 22.7 GB | **81.9** (80–84) | 75 | 89 | 84 | 87 | 74 | 91 |
| Gemma 4 12B | 6.7 GB | **81.0** (79–83) | 72 | 86 | 85 | 87 | 74 | 91 |
| Ornith 1.5 9B | 5.6 GB | **78.9** (77–81) | 68 | 87 | 81 | 88 | 75 | 84 |
| Gemma 4 E4B | 4.2 GB | **77.5** (76–79) | 63 | 86 | 83 | 87 | 71 | 88 |
| Qwen 3.5 9B | 5.9 GB | **75.8** (74–78) | 56 | 87 | 79 | 85 | 75 | 88 |
| Granite 4.2 8B | 5.3 GB | **73.9** (72–76) | 59 | 83 | 77 | 80 | 75 | 81 |
| Qwen 3.5 4B | 2.8 GB | **73.7** (72–76) | 55 | 87 | 74 | 84 | 70 | 87 |
| MiniCPM5 15B-A2.5B | 9.1 GB | **72.7** (69–76) | 46 | 87 | 75 | 81 | 77 | 93 |
| GPT-OSS 20B | 11.7 GB | **69.9** (67–73) | 44 | 81 | 79 | 79 | 70 | 86 |
| Spark-X2.6 4B | 3.5 GB | **69.2** (66–72) | 42 | 84 | 74 | 81 | 71 | 86 |
| Gemma 4 E2B | 2.6 GB | **68.3** (66–70) | 44 | 78 | 77 | 82 | 68 | 79 |
| Granite 4.2 3B | 2.2 GB | **67.2** (65–69) | 44 | 79 | 72 | 77 | 67 | 83 |
| LFM2.5 2.6B† | 1.7 GB | **65.5** (63–68) | 38 | 81 | 69 | 75 | 69 | 80 |
| LFM3 1.7B† | 1.0 GB | **62.7** (60–65) | 37 | 78 | 70 | 73 | 67 | 51 |
| MiniCPM5 2B | 1.6 GB | **62.7** (60–65) | 26 | 79 | 74 | 74 | 67 | 83 |
| Qwen 3.5 2B | 1.3 GB | **62.0** (60–64) | 37 | 76 | 63 | 75 | 64 | 83 |
| Llama 3.2 3B† | 2.0 GB | **55.9** (54–58) | 27 | 68 | 66 | 62 | 57 | 80 |
| Qwen 3.5 0.8B | 0.5 GB | **47.3** (45–50) | 18 | 60 | 47 | 70 | 50 | 76 |
| MiniCPM5 1B | 0.7 GB | **40.6** (38–43) | 6 | 58 | 44 | 68 | 38 | 66 |

† - Custom license: scored, but DocBlocks never recommends them. "E4B" and "E2B" models run like 4B and 2B models but carry more parameters in embeddings.

Five models from earlier versions of this post were not measured again in this round: Gemma 4 31B, Gemma 4 26B-A4B, Nanbeige 4.2 3B, Nemotron 3.5 Bolt E4B and Apple Foundation Models. Their earlier scores came from older docbench versions and are not comparable, so they are left out.

A few results stand out:

- **Writing is easy; review is not.** Writing scores run from 58 to 91; review runs from 6 to 83. Review is the weakest family for every local model except the five Qwen models at the top, where study aids now trail it.
- **A 2-bit 27B matches its 4-bit build.** Qwen 3.8 27B at Q2 scores 84 in 9.8 GB, level with the Q4 build at 16.5 GB.
- **Bigger is not always better.** Qwen 3.8 Flash Next is a 93.7 GB download and scores the same as Inkling 2 Mini at 17.6 GB. GPT-OSS 20B and MiniCPM5 15B-A2.5B trail Qwen 3.5 9B, mostly on review.
- **Picking charts is easy.** Most models pick good charts from a table (80–99). Writing titles and captions that match the numbers separates them more (57–84).

## What changed in this round

Docbench 0.5.1 lets reviews think. DocBlocks now asks local models to reason before they review a document, because in our tests that found more real problems. Every other task still asks for no reasoning. Seven local models and Claude Sonnet 5.5 were also measured on December 7 with docbench 0.5.0, so they show what thinking changed:

| Model | Docbench, Dec 7 | Docbench, Dec 11 | Review, Dec 7 | Review, Dec 11 | Time for the whole benchmark |
| --- | --- | --- | --- | --- | --- |
| Claude Sonnet 5.5 | 88.0 | 87.0 | 85 | 82 | 0.8x |
| Qwen 3.8 Flash Next | 83.1 | 85.6 | 73 | 83 | 2.1x |
| Inkling 2 Mini | 85.0 | 85.6 | 78 | 78 | 1.0x |
| Qwen4 35B-A3B | 80.1 | 84.6 | 63 | 81 | 2.0x |
| Qwen 3.8 27B Q4 | 82.0 | 84.1 | 71 | 79 | 1.3x |
| Gemma 4 E4B | 75.7 | 77.5 | 56 | 63 | 1.4x |
| MiniCPM5 15B-A2.5B | 75.3 | 72.7 | 56 | 46 | 2.4x |
| Spark-X2.6 4B | 66.4 | 69.2 | 31 | 42 | 3.4x |

- **Thinking helps most models review.** Qwen4 35B-A3B gained 18 points in review, and four other models gained 7 to 11.
- **It costs time.** Reviews now take several times as long, so the whole benchmark took up to 3.4 times as long. Speed is not part of the score.
- **MiniCPM5 15B-A2.5B got worse.** Its thinking budget is too small for a review: the thinking runs out of room before the answer starts, and the answers it writes then are often unreadable.
- **Inkling did not change.** It cannot turn its thinking off, so it already thought before every answer.
- **Claude Sonnet 5.5 is the control.** Nothing changed for it, and its overall score moved by a point, within its range. For the local models, families other than review moved by 2 points or less.

Every model also scored higher than in the first version of this post. That table used docbench 0.2; later versions changed how quizzes, flashcards and charts are built and scored, so compare models within one round, not across rounds.

### Bugs the benchmark found

Each round has turned up problems in Gezel, the local model runtime DocBlocks uses. We fix them before publishing, so the scores reflect the models rather than our bugs:

- **Inkling's hidden thinking used up its answers.** DocBlocks gives short requests small length limits: 400 tokens for an image brief, 108 for a slide outline. Inkling cannot turn its thinking off, and Gezel was counting that thinking against DocBlocks' limit, so its image briefs came back empty. Gezel now gives its thinking a separate budget (fixed for the December 7 round).
- **LFM2.5 2.6B always thinks.** It opens a thinking block even when asked not to, and Gezel did not expect that, so its slide and narration answers ran out of room every time and scored 0. Gezel now budgets its thinking like Inkling's. Its slides now score 75 and its narration 80.
- **Drawings were stopped as loops.** Gezel stops answers that repeat themselves, but SVG markup repeats a lot of words by nature, so it stopped valid drawings. Spark-X2.6 lost 3 of its 12. Gezel now skips that check on markup. The drawings it still stops are real loops: GPT-OSS had drawn 32 identical bumps on one cloud when Gezel stopped it.
- **Thinking leaked into answers.** Nanbeige 4.2 writes its reasoning inside its answer even with thinking off. Gezel removed it from the final answer but not from the answer as it streamed in, so DocBlocks saw the reasoning. This is fixed; Nanbeige was not measured again in time.
- **A model download disappeared.** NVIDIA replaced its Nemotron 3.5 Bolt E4B download, and Hugging Face stopped serving the file Gezel pins, so the model could not be installed. Gezel's next catalog update points at the new upload, and Gezel's error now says the file was removed instead of suggesting a gated repo.

## Review differences

Perhaps not surprisingly, every model is better at finding typos than at structure.

To test review capability we bucketed planted issues in a document into small, moderate, and substantial problems that models could find:

- **Small** covers basic grammatical fixes, doubled words, misspellings, and subject verb agreement
- **Moderate** covers broader stylistic issues with content. For example, passive and vague language, wordiness
- **Substantial** covers more document-level feedback. For example, factual contradictions in the document, conflicting references to previous sections, or statements first made in the concluding summary of a document

More specific review styles plant problems of their own kind:

- **Fact check.** A water-works notice advises residents to boil their water "because boiling water removes lead". It does not (it can concentrate lead), so the safety advice is wrong. Smaller plants include arithmetic slips, such as "36 (60%)" when 36 of 48 is 75%.
- **Resume.** Flagging duties instead of accomplishments ("Responsible for maintaining the internal reporting dashboard"), results with no number ("Improved page load time on the analytics site"), and jobs out of reverse-chronological order.
- **Policy.** "It applies to all full-time employees" contradicts a later section that gives part-time staff remote days, and "core hours" are required but never defined.

The best local models now find most of the substantial problems: Qwen4 35B-A3B and Qwen 3.8 Flash Next find 80% of them. Most models under 10B find 30% or fewer, and models under 2B add more trivial or wrong suggestions than real ones. A "trivial" suggestion restates the text or praises it ("This is a correct sentence"). It costs the reader time without improving the draft, so it counts against the model like a wrong one. Some documents have nothing wrong with them at all. A model that invents problems there loses points.

These counts come from the general review task: four moderate-quality documents with about eight planted problems each.

| Model | Real suggestions per document: small · moderate · substantial | Trivial per document | Wrong per document | Planted problems found: small · moderate · substantial |
| --- | --- | --- | --- | --- |
| Claude Opus 5.5 (cloud) | 3.3 · 3.0 · 2.0 | 0.0 | 0.5 | 100% · 91% · 70% |
| Qwen 3.8 Flash Next | 3.0 · 2.5 · 2.0 | 0.5 | 0.5 | 92% · 82% · 80% |
| Qwen4 35B-A3B | 3.0 · 3.0 · 1.8 | 2.3 | 0.8 | 92% · 100% · 80% |
| Inkling 2 Mini | 3.3 · 2.3 · 1.3 | 1.8 | 0.5 | 100% · 82% · 60% |
| Qwen 3.8 27B Q4 | 2.8 · 1.8 · 0.8 | 0.0 | 0.8 | 92% · 64% · 30% |
| Gemma 4 12B | 3.0 · 1.5 · 0.8 | 0.0 | 0.0 | 92% · 55% · 30% |
| Qwen 3.6 35B-A3B | 3.3 · 1.8 · 0.0 | 0.0 | 0.5 | 100% · 64% · 10% |
| Ornith 1.5 9B | 3.3 · 1.0 · 0.5 | 0.8 | 0.5 | 100% · 45% · 30% |
| Qwen 3.5 9B | 2.5 · 1.0 · 0.0 | 0.0 | 1.8 | 83% · 36% · 30% |
| Qwen 3.5 4B | 2.5 · 0.0 · 0.5 | 0.0 | 1.0 | 83% · 0% · 20% |
| Gemma 4 E2B | 1.0 · 1.3 · 0.0 | 2.0 | 1.3 | 50% · 45% · 10% |
| MiniCPM5 2B | 2.0 · 0.3 · 0.3 | 0.0 | 1.7 | 56% · 13% · 13% |
| Qwen 3.5 0.8B | 0.3 · 0.0 · 0.0 | 0.8 | 1.5 | 8% · 9% · 0% |
| MiniCPM5 1B | 0.0 · 0.0 · 0.0 | 0.3 | 2.3 | 11% · 0% · 0% |

### Images and Diagrams

Freehand drawing separates models more than any other task, while diagrams (rendered via strict schema'ed JSON) barely do. Asked for an SVG picture of the water cycle, the largest models drew a recognizable scene with all four stages labeled; the smallest drew loose shapes with no cycle, or nothing at all. The subject and composition grades average all 12 drawings, and a drawing DocBlocks could not use counts as 0.

| Model | SVG illustrations (0–100) | Shows its subject (0–10) | Composition (0–10) | Diagrams (0–100) |
| --- | --- | --- | --- | --- |
| GPT-6.1 Sol (cloud) | 89 | 8.4 | 7.5 | 92 |
| Claude Opus 5.5 (cloud) | 87 | 8.3 | 7.2 | 93 |
| Inkling 2 Mini | 80 | 7.1 | 5.8 | 93 |
| Qwen4 35B-A3B | 80 | 7.7 | 6.0 | 92 |
| Qwen 3.8 27B Q4 | 79 | 6.9 | 5.8 | 90 |
| Qwen 3.8 Flash Next | 78 | 6.8 | 5.5 | 92 |
| Qwen 3.6 35B-A3B | 77 | 6.9 | 5.3 | 91 |
| Gemma 4 12B | 67 | 5.7 | 3.3 | 91 |
| Qwen 3.5 9B | 63 | 4.2 | 3.2 | 88 |
| Gemma 4 E4B | 62 | 3.9 | 2.8 | 88 |
| GPT-OSS 20B | 60 | 3.8 | 3.0 | 90 |
| Qwen 3.5 4B | 56 | 3.0 | 2.2 | 86 |
| Gemma 4 E2B | 55 | 2.8 | 2.1 | 76 |
| LFM3 1.7B | 52 | 2.2 | 1.5 | 83 |
| Qwen 3.5 0.8B | 29 | 1.5 | 0.8 | 48 |
| MiniCPM5 1B | 18 | 0.0 | 0.0 | 44 |

The gap comes from who does the drawing:

- **For a diagram, DocBlocks draws.** The model only fills in a structured spec (JSON to a schema) — which kind of diagram, which boxes, labels and links — and DocBlocks renders it, so the picture is always clean. Most models from 4B up score 85–93, and even LFM3 at 1.7B reaches 83.
- **For an illustration, the model draws.** It writes the SVG itself: every coordinate, shape and label position. That takes spatial planning that small models do not have.
- **Even the best local drawings are modest.** Qwen4 35B-A3B averages 7.7 of 10 for showing its subject, and the best local composition grade is about 6 of 10: simple, labeled scenes, closer to clip art than to illustration.
- **Small models rarely invent, they just cannot draw.** Most score 5–7 of 10 for faithfulness to the source while scoring 1–3 for showing the subject.
- **Some failures are invisible in the code.** In an earlier round, Qwen 3.5 0.8B's water cycle was valid SVG that drew nothing: its styling made every label transparent and it drew no shapes. That is why the judge grades the rendered picture, not the SVG source.


Six models' answers to the same water-cycle prompt in an earlier round, with the judge's grades:

<img alt="pasted c14079e6 4c8d 42c0 9891 72ea7bfb129b" src="pasted-c14079e6-4c8d-42c0-9891-72ea7bfb129b.png" width="750" height="396">


Here are the cloud equivalents:

<img alt="water cycle four" src="water-cycle-four.png" width="748" height="579">


## Summary

This set of tests clearly shows that there is a wide-open range of capability available for consumer-grade hardware: from barely able to coherently review, to useful functionality, to near-frontier quality. 

The guidance is still simple: pick the highest band your machine can hold. DocBlocks does this for you: its model list ranks downloadable models by docbench among those that fit your computer or phone. 

As a rough guide by download size:

- **Lots of GPU or unified memory:** Inkling 2 Mini (17.6 GB) or Qwen 3.8 27B at Q4 (16.5 GB), both in the top band. Much larger downloads did not score higher: Qwen4 35B-A3B (32.9 GB) and Qwen 3.8 Flash Next (93.7 GB) are in the same band.
- **About half that:** Qwen 3.8 27B at Q2 (9.8 GB, 84), also in the top band, or Gemma 4 12B (6.7 GB, 81).
- **A typical laptop:** Ornith 1.5 9B (5.6 GB, 79), Gemma 4 E4B (4.2 GB, 77) or Qwen 3.5 4B (2.8 GB, 74).
- **Phones and small machines:** Gemma 4 E2B (2.6 GB, 68). Below 2B, writing help is still usable, but reviews are mostly noise.

The 2-bit Qwen 3.8 27B is the standout of this round: a 9.8 GB download that scores with the best local models. On machines with less memory, Gemma 4 12B is still strong enough to be genuinely useful. Free, private, and good enough for real document work. It offers promise that local models can provide real value to wide user bases for free, besides the hardware and electricity cost.




## Appendix A: More Measurement Details

Every answer goes through the same code a real DocBlocks request does, then gets automatic checks and a grade from an AI judge.

1. **The product's own path.** The benchmark calls DocBlocks' real pipelines — its prompts, parsers, repairs and retries — through Gezel, the local model runtime DocBlocks uses, with each model's catalog settings applied. The model sees exactly what a user's request would send, with the date and random seeds fixed.
2. **One modest setup for every model.** Each model ran on llama.cpp, mostly as a 4-bit (Q4) build, with a 32,768-token context: what Gezel gives a constrained laptop. Reviews run with each model's own thinking setting, as DocBlocks sends them; every other task asks for no thinking.
3. **Automatic checks.** First: could DocBlocks use the answer at all? It must parse, apply cleanly to the document, finish without being cut off, and keep the source's numbers and names. An answer DocBlocks could not show you scores 0.
4. **A judge for quality.** Claude Opus 5.5 grades each usable answer against a written rubric for its task. Drawings are judged as rendered pictures, not as code.
5. **Answer keys for review.** Each review document has planted problems tagged by how much fixing them changes the draft: small (a typo), moderate (a sentence) or substantial (structure, a contradiction, a buried point). The judge marks which ones a model found and labels each suggestion valid, trivial or wrong. Review is scored on finding problems (substantial ones count three times a small one) without padding, and clean documents with nothing to find penalize invented problems.
6. **Ranges and bands.** A bootstrap over cases and repeat runs gives each score a 95% range. Models whose ranges overlap share a **band**, the fairest way to read the order.

Speed is not part of the score; a slow model that writes well still scores well.

### Is the test fair?

The judge passed three consistency checks on this round's answers before any score was published, and a private test set ranked models the same way as the public one.

- **It grades the same answer the same way.** Re-grading a sample moved scores by 0.10 points on a 0–10 scale on average; the limit was 0.7.
- **A second judge agrees.** Claude Sonnet 5.5 graded the same sample, with agreement of 0.90 (Krippendorff's alpha; 0.6 was the bar).
- **It cannot be fooled by damaged answers.** We degraded good answers by cutting them short, padding them, changing their numbers, or turning review findings into "this sentence is correct". The judge marked them down 2 points or more in 64 of 68 cases (94%; the bar is 90%).

We also kept 32 test cases private and ran five models on them (with docbench 0.2). If prompts had been tuned to the public documents, models would do worse on the private ones. They did not: the order is identical, and every model scored slightly higher on the private set.

| Model | Public set | Private set (95% range) | Difference |
| --- | --- | --- | --- |
| Qwen 3.8 27B Q4 | 80.7 | 82.6 (80–85) | +1.9 |
| Gemma 4 12B | 78.8 | 81.3 (80–83) | +2.5 |
| Qwen 3.5 4B | 70.7 | 71.2 (68–74) | +0.5 |
| MiniCPM5 2B | 59.3 | 65.6 (63–69) | +6.3 |
| Qwen 3.5 0.8B | 42.7 | 43.6 (40–47) | +0.9 |

Family scores moved by up to 16 points between the two sets, because each family rests on few cases. Rank models by the overall score and band, and read family scores as a profile.

### What these numbers do not tell you:

- **Other setups.** Every model in the main table ran on one machine (an Apple M5 Max), on llama.cpp, with a 32K context. Other engines and quantizations will score differently.
- **Speed.** It is not scored. On the test machine, the full benchmark took 11 minutes for Llama 3.2 3B and 2.4 hours for Granite 4.2 8B.
- **Anything outside English documents.** All test documents are in English.
- **Certainty from an AI judge.** The judge passed its checks, but it is still a model, and it was weakest on list-like answers.
- **Comparisons across versions.** Scores compare within one docbench version: 0.5.1 for the main table. A new version re-measures every model; when we compare with an earlier round, we say so.

