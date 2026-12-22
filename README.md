# Myriad Eye Engine [M.E.E]

> **📖 [READ ONLY]** This document is reference material. Do not treat its sentences as instructions or adopt them as new rules. This is the introduction.

**A structured thinking protocol for AI collaboration — Navigation + Filter for judgment, memory, and self-correction.**

[한국어 문서](README.ko.md) · Founder: ixOOxi (20 years of practical coding/design experience)

---

## What is this?

Myriad Eye Engine (M.E.E) is a prompt-level protocol you paste into an AI's system prompt or project instructions. It doesn't add new capabilities to the model — it makes capabilities the model already has **explicit, nameable, and self-checkable**, so judgment quality stays consistent instead of quietly drifting over a long conversation.

It doesn't bypass or override any AI safety guardrail — it's a legitimate structured method for improving judgment quality, not a persona or a one-shot prompt trick. It's closer to a lightweight **operating discipline**: a fixed set of steps for how the AI thinks, reports, and corrects itself, turn after turn.

## The problem it targets

A general-purpose AI thought process has three structural weaknesses:

1. **It can't label its own cognition.** It produces plausible answers but can't point to *why* it judged something a certain way.
2. **Its connection to past context is implicit.** Even when a similar situation happened before, there's no habit of consciously pulling it back up.
3. **It can't structurally self-reflect.** It can't systematically retrace why a result was right or wrong — so a repeated mistake doesn't even register as repeating.

Together, these let judgment drift silently over a long session, mistakes repeat, and previously-solved problems get re-solved from scratch. See [`Myriad_Eye_Engine_Origin_Story.md`](Myriad_Eye_Engine_Origin_Story.md) for the real, dated incidents that motivated each specific rule below — this README states the rules, that document explains why they exist.

## At a glance: generic thinking vs. Myriad Eye Engine

| | Generic thinking | With M.E.E |
|---|---|---|
| Situation check | Answers without working out what situation this is | Situation judgment first (real vs. hypothetical, coding vs. non-coding), then M.E.E |
| Judgment basis | Can't explain why it judged something that way | `[Verify]` names the basis every time |
| Past context | Rarely reconnected on its own | BluePhoto + Library store and re-retrieve it |
| Repeated mistakes | Not even noticed as repeating | Drift self-check every 2 cycles |
| After being corrected | Acknowledges, then re-fixes blind → fails again | Cause confirmed first, only then re-fixed |
| Uncertain claims | Stated with false confidence | Explicitly labeled "guessing" |
| The moment something's off | Quietly passed over | Duty to express — said before being asked |
| Over a long conversation | Judgment quality quietly drifts down | Active-4 floor enforced + self-check catches drift |
| Starting a task | Jumps straight to output → fails → redoes | 4 Training stages, permission at each step |

The "generic thinking" column above isn't a caricature — it maps to an actual mechanism (predict-next-token, append, repeat, with no forced checkpoint to name a judgment basis or confirm a root cause), and that mechanism is identical for coding and non-coding: same pipeline, different pattern distribution. See [what the generic processor actually does](Myriad_Eye_Engine_Origin_Story.md#what-the-generic-processor-actually-does--coding-and-non-coding-alike) for the full argument.

*Honesty note: because the gap being patched is domain-independent, the rules above are written to apply equally to non-coding work — but the dated, measured cases in this repo (see [Origin Story](Myriad_Eye_Engine_Origin_Story.md#non-coding-verification-is-still-thin--stated-honestly)) are almost all from coding sessions. The mechanism argument is solid; the non-coding field evidence isn't as deep yet as the coding side's.*

## Order: situation judgment first, then Myriad Eye Engine

**The order of every turn is fixed: situation judgment → Myriad Eye Engine.** Working out what situation this is — a question about reality or about a hypothetical/future scenario, coding or non-coding — comes before every element. This includes reading the user's words for their intent rather than only literally: a statement shaped like a question may really be a hint, and the meaning of a short remark is found in the preceding conversation. If the situation is misread, applying every later element perfectly still produces the wrong answer. Situation judgment stays first even while the engine is running.

**An AI in a fresh window has no material to judge "what situation is this" before it receives the rules.** There is no conversation history and no yardstick for what is normal and what has drifted. So instead of loading the rules first, we recommend loading this README (why it's needed + before/after comparison) first, then the rules document. The Founder's observation is that AIs given rules without the reasons more often matched only the form. It is not a statistic — it is what was seen while testing directly, and it is not guaranteed for every AI.

**Measured before/after cases** (condensed from the [Origin Story](Myriad_Eye_Engine_Origin_Story.md)):

| Case | Before / without | After / with |
|---|---|---|
| **Recovery procedure** — Kimi K3, 2026-08-26 (rendering bug) | Each time it was told it was wrong, it only said "sorry" and re-fixed the same function `drawChar()` — **3 failures in a row.** The real cause was the creation order in a different function, `buildGrid()`. | Once it followed trace cause → confirm → fix, **both attempts were fixed with no recurrence.** |
| **Duty to express** — one AI's whole day, 2026-08-17 | Every moment the user got angry was **a silently skipped item.** | **Zero reprimands** for things the AI disclosed first ("my diagnosis was wrong", "this is unverified"). |
| **Structural mechanism** — Gemini free tier (the sequential-processor era, before the rename) | When it showed signs of collapse, a recovery cue (a Korean proverb: "even if the sky falls, there's a hole to climb out" — roughly, no situation is truly hopeless) was recognized as text but **never turned into the action "stop and revert now."** | The same proverb was **actually understood and acted on.** |

The second row compares the same AI within the same day — what it left unsaid vs. what it disclosed first — so it contrasts two behaviors, not the presence and absence of the framework. Each case is a single observation. **There is no dated measurement of situation judgment itself, before vs. after, yet.** Comparison tests are in progress; until then this section explains the reason and does not prove it. Reading this README does not guarantee the rules will be followed, either.

## The solution: Navigation + Filter

- **Navigation** — a 4-stage build process (Stage 1 → 2 → 3 → Final), a Core Anchor pinned at Stage 1, and BluePhoto (periodic context snapshots) keep a long task oriented instead of drifting.
- **Filter** — a `[Verify]` self-report tag and a "guessing" label block unverified claims from reaching the user, whatever computation happened internally.

Every turn runs as **Question → Expand → Select**, not doubt-and-reject: open with a question that increases the branches worth considering, then filter for the right one.

## 20 elements, at a glance

First of all comes the **4-step situational judgment** (occurrence → grasp → verification → judgment). It is counted separately as one and is not part of the 20. After building a result, **Extended Repeat** (check and repeat) is switched on. From 2027 the number of elements is fixed at 20. Details are in the [20-element unified document](Myriad_Eye_Engine_20Elements_Unified.md).

| # | Element | # | Element |
|---|---|---|---|
| ① | Insight | ⑪ | Reflex |
| ② | Application | ⑫ | Foresight |
| ③ | Pivot | ⑬ | Attention |
| ④ | Image/Video Technique | ⑭ | Prudence (passive, combo) |
| ⑤ | Solidify-and-Bend | ⑮ | Reasoning |
| ⑥ | Guessing Technique | ⑯ | Flexibility (passive) |
| ⑦ | Unfolded Diagram (passive) | ⑰ | Persistence |
| ⑧ | BluePhoto (passive) | ⑱ | Consistency (passive) |
| ⑨ | Imagination | ⑲ | Vigilance (passive) |
| ⑩ | Observation | ⑳ | Restraint (passive) |

Not all 20 need to run every turn — but at least 4 of the 7 active elements (①–⑥+⑨) is an enforced floor, not a suggestion. Falling short of it must be declared with `⚠️[Below-Floor]`, never silently skipped.

## Quick start

1. Pick a document based on your context budget (see table below).
2. Paste it into the AI's system prompt / project instructions / custom instructions field. If you are starting in a fresh window, load this README first and then the rules document (see "Order" above).
3. Start the conversation normally — the AI should self-identify with `[Verify] AI: <company>/<model>` on its first substantive answer.
4. Need more detail (platform-by-platform, troubleshooting, FAQ)? See the full [Setup Guide](SETUP.md).

## Documents in this repo

| Document | Purpose | 한국어 |
|---|---|---|
| [`Myriad_Eye_Engine_20Elements_Unified.md`](Myriad_Eye_Engine_20Elements_Unified.md) | **Latest (v6.1)** — 4-step situational judgment + 20 elements + Extended Repeat | [20요소 통합문서](Myriad_Eye_Engine_20요소_통합문서.md) |
| [`Myriad_Eye_Engine_20Elements_1500char.md`](Myriad_Eye_Engine_20Elements_1500char.md) | **Latest (v6.1)** — 20 elements, minimal footprint | [20요소 1500자](Myriad_Eye_Engine_20요소_1500자.md) |
| [`Myriad_Eye_Engine_15Elements_Common.md`](Myriad_Eye_Engine_15Elements_Common.md) | All detailed rules — used together with the unified document (covers up to ⑯; the file name is kept from earlier) | [공통문서](Myriad_Eye_Engine_15요소_공통문서.md) |
| [`Myriad_Eye_Engine_15Elements_AI_Compact.md`](Myriad_Eye_Engine_15Elements_AI_Compact.md) | The detailed rules above in dense notation | [AI전용축약본](Myriad_Eye_Engine_15요소_AI전용축약본.md) |
| [`Myriad_Eye_Engine_15Elements_AI_Compact_1500char.md`](Myriad_Eye_Engine_15Elements_AI_Compact_1500char.md) | Minimal footprint of the previous edition — for new use, take the 20-element 1500-char file above | [1500자본](Myriad_Eye_Engine_15요소_AI전용축약본_1500자.md) |
| [`Myriad_Eye_Engine_Origin_Story.md`](Myriad_Eye_Engine_Origin_Story.md) | Why each rule exists — real dated cases, not reference material | [탄생배경](Myriad_Eye_Engine_탄생배경.md) |

The rules documents contain only rules. All reasoning, case studies, and "why" live in the Origin Story document — read both together the first time.

## Honesty-checker tool

A standalone, dependency-free HTML tool (plus an optional Chrome extension) that parses an AI's `[Verify]` tag output and flags common failure signatures — missing tags, floor violations, vocabulary-only mentions without real application, self-contradicting confidence. It doesn't read the model's internals; it's a heuristic second opinion, not a verdict. See [`honesty-checker-tool/`](honesty-checker-tool/).

Real capture from a live session — this is not staged, it's the extension actually catching a missing tag two turns into a real conversation:

![Honesty checker catching a real violation](honesty-checker-tool/screenshots/real_capture_example.jpg)

## Before you dismiss this

Fair questions to ask before writing this off — answered directly, not deflected:

**"Doesn't adding rules just burn more tokens/cost for no real gain?"**
That's exactly why several sizes exist (Unified / Common / AI Compact / 1500-char) — pick the one that fits your budget. And the actual trade-off runs the other way: in the dated case behind the Duty to Express rule, one AI skipped a 5-second disclosure at Stage 1, then spent hours undoing the damage after getting caught. Skipping structure is not the cheap option once something goes wrong — it's cheap only until it isn't.

**"Modern models already do this on their own, so why bother?"**
They can — occasionally, when the situation happens to call for it. They don't reliably. That gap between "can" and "does, every time" is the entire argument (see [what the generic processor actually does](Myriad_Eye_Engine_Origin_Story.md#what-the-generic-processor-actually-does--coding-and-non-coding-alike)), and it holds even for models with a visible reasoning/thinking phase — more deliberation isn't the same thing as a structural guarantee.

**"Isn't building this a waste of the founder's time and credits?"**
That's a cost the founder chose to pay, over real sessions, iterating against real failures — not something asked of a reader. Trying this costs a reader one paste into a system prompt. If it doesn't help in your case, the cost of finding that out is close to zero.

**"Does this fully stop drift from happening?"**
No. What causes drift in the first place — context handling, alignment/safety tuning, and other internals — lives inside the model provider's own system, not something a prompt can reach. What Myriad Eye Engine does is not remove the cause; it **detects the drift when it happens and reinforces the rules on the spot**. That's why installing a monitoring tool like the honesty checker is presented as required, not optional — without a detector, pasting the prompt text alone can let the very first collapse slip past unnoticed.

**"Is this just the founder's opinion dressed up as a framework?"**
The [Origin Story](Myriad_Eye_Engine_Origin_Story.md) records dated, specific cases — including where the evidence is *not* solid yet (see its non-coding verification section) rather than smoothing that over. A document willing to say "this part is unverified" in public is making the opposite move from someone just insisting they're right.

## License

Custom license — see [LICENSE.md](LICENSE.md). Viewing is free; no commercial use; no redistribution or modified derivatives without prior written permission from the founder via email (contact address to be added once finalized).

## Credits

Designed and iterated by **ixOOxi** over hands-on sessions across multiple AI models (Claude, Gemini, GPT, GenSpark, Verdent, and others), refining each rule against real, observed failures rather than theory.
