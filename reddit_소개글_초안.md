# Reddit 소개글 초안 (r/PromptEngineering 또는 r/ClaudeAI 용)

> 2026-12-12 갱신: 16요소(⑯ 융통성), 0단계 듣기, 상황판단 4단계, 만안 표시판, 순서도 먼저 규칙을 반영. 옛 초안은 `만안엔진_내부용/백업_레딧초안전_12-12`.
> 저장소: https://github.com/ixOOxi001/myriad-eye-engine — 계정 로그인 후 직접 게시해주세요.

---

**제목안 (택1):**
- "I built a prompt protocol to stop my AI from silently drifting off the rules over long conversations — looking for feedback"
- "My AI kept giving confident answers it never checked. So I made it show its thinking order on line 1 of every reply (open to criticism)"

**본문:**

I kept running into the same failure across Claude/Gemini/GPT/GenSpark: an AI follows my instructions well for the first 10-20 turns, then quietly stops — no warning, just a gradual slide back to generic behavior. Worse, its unchecked guesses sound exactly as confident as the things it actually verified.

So I put together a prompt-level protocol, Myriad Eye Engine (not a jailbreak, doesn't touch any safety behavior). It now has 16 elements, and the main pieces are:

1. **Step 0 — listen first.** Before answering, classify what the user said (order / question / joke / venting / blame / confirmation) from the user's point of view. If it's unclear, ask instead of guessing.
2. **Situational judgment in 4 steps:** occurs → grasp → **verify** → judge. The "verify" step is the one AIs skip most.
3. **A board on line 1 of every reply** showing which of the 16 elements were actually used, so drift becomes visible instead of silent.
4. **A floor:** at least 4 of the 7 active elements per judgment answer; falling short must be flagged, not quietly skipped.
5. **Flowchart before code:** for coding work, a flowchart file comes first and the user approves it before any code.
6. **⑯ Flexibility (newest):** at small forks the AI doesn't stall — it picks based on the preceding conversation, then says in the report what it decided on its own.

There's a compact version for tight context windows (1500 chars) and a full version, in Korean and English.

I'm not claiming this is rigorously benchmarked. The Origin Story doc is upfront about which parts are backed by dated, observed incidents and which are still thin on evidence. I'd genuinely like people to poke holes in it.

Repo: https://github.com/ixOOxi001/myriad-eye-engine

Curious if others have hit the same "AI slowly stops following instructions" problem and how you've dealt with it.

---

## 한국어 커뮤니티용 축약 버전 (참고)

긴 대화를 하다 보면 AI가 처음엔 지시를 잘 따르다가 어느 순간부터 아무 말 없이 원래대로 돌아가고, 확인도 안 한 짐작을 확인한 것처럼 자신 있게 말하는 걸 자주 겪었습니다. 그래서 이걸 잡는 프롬프트 규칙 세트(만안엔진)를 만들었습니다.

- 답하기 전에 먼저 듣기(0단계): 사용자 말이 지시인지 질문인지 먼저 가리고, 모르면 짐작하지 말고 묻기
- 상황판단 4단계: 발생 → 파악 → 확인 → 판단
- 모든 답 첫 줄에 실제로 쓴 요소 번호(1~16)를 표시해서, 규칙에서 벗어나는 게 눈에 보이게
- 코딩은 순서도 먼저, 사용자 확인 뒤에 코드
- 새로 넣은 ⑯ 융통성: 작은 갈림에서는 멈추지 않고 대화 흐름을 근거로 골라 처리한 뒤, 스스로 정한 것을 보고에 밝히기

아직 검증이 약한 부분은 문서에 솔직하게 적어 두었습니다. 써 보시고 의견 주시면 감사하겠습니다.

저장소: https://github.com/ixOOxi001/myriad-eye-engine
