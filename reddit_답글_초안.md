# 레딧 댓글 답글 초안

> 2026-12-12 갱신: 지금 규칙(16요소)에서도 하한선은 "능동 7개 중 4개" 그대로라는 점을 반영.
> 원 댓글: "Have you tested this across different model sizes yet? Would be curious if smaller models need the floor threshold adjusted or if 4/7 holds steady regardless of context length"

---

Honestly, not systematically — mostly tested on larger models (Claude/Gemini/GPT/GenSpark). One data point: it held at 4/7 on Gemini Flash-Lite (smaller/free tier), but that's one run, not real evidence either way.

The engine has grown to 16 elements since then, but the floor didn't move: it still counts only the 7 active elements, so it's still 4/7. The added elements sit outside those 7, so they don't change that math.

If you test it on something smaller, I'd love to hear what happens.
