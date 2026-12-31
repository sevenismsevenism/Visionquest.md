# VISION_QUEST.md

A lightweight, user-side cognitive harness for getting sharper, less generic ideas out of chat LLMs — without APIs, orchestrators, or fake "altered state" roleplay.

Instead of asking a model to "think outside the box" or "be random," `VISION_QUEST.md` runs a constrained creative detour in **Tab 1** (anchored in live external noise and older worldview mechanics), strips all costume and jargon down to a single **`SLEEP_CARD`**, and hands that card cold to a **fresh, ignorant Tab 2 — ideally on a different model family** — for a blunt teardown.

Inspired in spirit by [`xraymemory/shrooms.md`](https://github.com/xraymemory/shrooms.md) (plain text, zero mysticism, anti-salesman honesty, mark anything unchecked as `UNVERIFIED`).

---

## What It Is (and Isn't)

- **Is:** A copy-pasteable prompt protocol that simulates cognitive creativity mechanisms *and* biological limits inside a standard chat UI.
- **Isn't:** A jailbreak, a substitute for external verifiers (compilers, CAS, proof checkers, experiments), or a claim that LLMs have consciousness, boredom, or sleep.

Normal rules stay on. Whatever a model wouldn't do at noon, it won't do here.

---

## Suggested Repo Layout

```text
.
├── README.md
└── VISION_QUEST.md   # Current version (v3.1)
```

---

## Quick Start

1. **Tab 1 (Model A):** Paste `VISION_QUEST.md` along with:
   ```text
   Mode: quest
   Problem: [real problem — plus any fixed conventions/units/signs that must not break]
   Vibe (optional): [1 raw gut word, e.g. wild / spite / quiet]
   Run Steps 1–4 and stop at the SLEEP_CARD.
   ```
   *(If web search is off, Tab 1 will stop and ask you for 2–3 stray words, headlines, or objects in sight rather than hallucinating "random" words from memory.)*

2. **Tab 2 (fresh blank chat — ideally Model B):** Click copy on the **single** `SLEEP_CARD` block at the bottom of Tab 1. Optionally drop one raw gut word/reaction into `Human note:`. Open a **brand-new blank chat on a different model family** (e.g., Gemini → Claude/GPT or vice versa) to break shared priors, paste **only** the `SLEEP_CARD` (no transcript, no `VISION_QUEST.md`), and hit Enter.

3. **You:** Read the cold teardown, answer its 2 blunt questions, and decide what lives or dies. Never let the model crown the winner.

*(Modes: `sprint` for fast one-pass framing, `quest` [default] for the 2-tab handoff, `expedition` for adding a cross-breed mutation round after Tab 2's teardown.)*

---

## Why It's Shaped This Way

Each rule in `VISION_QUEST.md` maps a documented cognitive/computational mechanism (or biological limit) onto a plain user-side hack targeting a specific LLM failure mode:

| Mechanism / Limit | LLM Failure Mode | User-Side Hack in v3.1 |
|---|---|---|
| **DMN / ECN / SN switching** | Single pass mixes generation and RLHF caution | Split divergence (Tab 1) from cold critique (Tab 2); flag one uncertainty fork |
| **RLHF typicality bias & homogeneity** | Outputs cluster tightly across models; high temperature breaks coherence | **Live external noise** (3 random web items) + **Verbalized Sampling** (`p`-bucketed seeds) |
| **Cross-model priors** | Same model grading its own draft reinforces blind spots | **Ignorant Tab 2** on a *different* model family |
| **Structure-mapping analogy** | Embedding similarity favors surface word overlap | **De-noun** relational graph + mechanics drawn from **religions / older worldview systems** |
| **Functional fixedness / *Einstellung*** | Dead-end framing stays live in the KV cache with zero decay | Radar check on default traps + **Affordance Strip** + **fresh-context `SLEEP_CARD`** |
| **Verbal overshadowing** | Premature polished prose collapses ambiguity | Fragment-only drafting (`->`, `X vs Y`, `[?]`) in Steps 1–3 |
| **Quality-Diversity (MAP-Elites)** | Greedy focus keeps 4 variations of one safe habit | **2×2 niche grid** with an **offense check** (≥2 cells must generate, not just filter) + `PARKED:` eviction log |
| **Transformational creativity** | Hidden domain axioms act as invisible walls | Explicit **Axiom Break** (dial 1–2 assumptions to `0`, `∞`, or inverted) |
| **Halo / ritual bias in review** | Critics react to clever metaphors or "quest" framing | **Strip the costume** before emitting `SLEEP_CARD` (keep technical conventions intact!) |
| **Biological limits** | No fatigue, boredom, tiny working memory, or lived stakes | **4-chunk cap**, **`[BORED]` kill-switch**, word caps, **`Human note:`**, **Taste Gate** |

---

## Design Notes from Live Stress-Tests (v1 → v3.1)

These iterations were tested live across four very different targets (all using cold, clueless Tab 2 teardowns):

1. **Meta-test on v1:** Exposed that 3.5 of 4 grid cells were defensive/audit tools (*"you can't filter blandness into weirdness"*), that explicit cliché ban lists trigger pink-elephant synonym drift, and that manual blind-control rewriting is unsustainable lab theater. Also showed how lossy compression silently dropped the weirdest `PARKED:` seed.
2. **Real stalled physics derivation (`Einstein–Langevin`):** Confirmed that stripping *prestige/scope labels* helps stop RLHF hedging, while stripping *technical conventions* (signature, signs, index rules) causes hallucinated algebra. Led to v3's explicit **Keep-List** rule.
3. **Currently impossible problem (`P = NP`):** Demonstrated that on Millennium-Prize problems, a blind Tab 2 won't conjure a theorem — it acts like a ruthless referee, immediately catching a **category error** (misapplying Razborov–Rudich natural proofs to an upper-bound search) and exposing circular "just find a poly-time invariant" restatements.
4. **Open-ended verification (*originality vs. fluent pastiche*):** Showed that removing poetic metaphors before the `SLEEP_CARD` let Tab 2 cleanly kill delayed "cold-storage gut voting" and reframe the task around falsifiable, load-bearing proxies (changed decisions + sealed predictions).

**Key lesson that shaped v3.1:** Tab 1's job is generating diverse, external-noise-pushed shapes; Tab 2's job is *not knowing a detour happened* and attacking the stripped mechanism cold.

---

## Honest Limits

`VISION_QUEST.md` cannot fake:
- **Offline synaptic consolidation ("sleep"):** `SLEEP_CARD` compresses context; it never modifies model weights.
- **Continuous latent superposition:** Fragment syntax slows premature prose collapse; it doesn't replace latent-space reasoning architectures.
- **Intrinsic salience or boredom:** `[BORED]` is a mechanical tripwire rule, not a feeling.
- **Ground-truth verification:** For math, code, or science, nothing inside a chat window replaces an independent verifier (CAS, compiler, test suite, hand check, or experiment).

---

## Prior Research & References

### LLM Creativity, Homogeneity & Diversity
- **Wenger, E., & Kenett, Y. N. (2026).** *Large language models are homogeneously creative.* PNAS Nexus, 5(3), pgag042. [`doi:10.1093/pnasnexus/pgag042`](https://doi.org/10.1093/pnasnexus/pgag042) — Shows Gemini, GPT, and Llama outputs cluster significantly more closely to each other than human responses do, while turning up temperature quickly degrades outputs into gibberish.
- **Zhang, J., Yu, S., Chong, D., Sicilia, A., Tomz, M. R., Manning, C. D., & Shi, W. (2025/2026).** *Verbalized Sampling: How to Mitigate Mode Collapse and Unlock LLM Diversity.* [`arXiv:2510.01171`](https://arxiv.org/abs/2510.01171) (ICML 2026) — Links RLHF mode collapse to *typicality bias* in human preference data; prompting models to emit a distribution of candidates with probabilities boosts diversity 1.6–2.1× without losing accuracy or safety.
- **Shen, A., Druckmann, S., & Zou, J. (2026).** *Unlocking LLM Creativity in Science through Analogical Reasoning.* [`arXiv:2605.11258`](https://arxiv.org/abs/2605.11258) (NeurIPS 2026) — Cross-domain analogies built on shared relational structure increased solution diversity by 90–173% and pushed novel-solution rates above 50% (vs. as low as 1.6% for baselines) across four biomedical problems.
- **Suzuki, Y., & Banaei-Kashani, F. (2025/2026).** *Universe of Thoughts: A Computational Framework for Creative Reasoning in Large Language Models.* [`arXiv:2511.20471`](https://arxiv.org/abs/2511.20471) — Formalizes Margaret Boden's combinational, exploratory, and transformational creativity as executable LLM reasoning operators.
- **Nath, S. S., Dayan, P., & Stevenson, C. (2024); Max Planck Society (2025).** *(Almost) Like Us: Creativity in Artificial Intelligence.* — Finds LLMs use both flexible and persistent ideation strategies like humans, though flexible category-jumping yielded stronger creativity in LLMs whereas humans achieved comparable originality through either route.
- **Novikov, A., et al. / Google DeepMind (2025).** *AlphaEvolve: A coding agent for scientific and algorithmic discovery.* [`arXiv:2506.13131`](https://arxiv.org/abs/2506.13131) — Combines LLMs, automated evaluators, and evolutionary Quality-Diversity archives to discover algorithms (e.g., 4×4 complex matrix multiplication in 48 scalar multiplications) when objective verifiers exist.

### Latent Reasoning, Attention & Test-Time Compute
- **Hao, S., Sukhbaatar, S., Su, D., Li, X., Hu, Z., Weston, J., & Tian, Y. (2024/2025).** *Training Large Language Models to Reason in a Continuous Latent Space (Coconut).* [`arXiv:2412.06769`](https://arxiv.org/abs/2412.06769) (COLM 2025) — Feeds final hidden states directly back as continuous thoughts, allowing models to maintain multiple candidate paths simultaneously instead of collapsing token-by-token into prose.
- **Hong, J., & Lee, S. (2025).** *Variance Sensitivity Induces Attention Entropy Collapse in Transformers.* ACL Anthology (Nov 2025). — Connects softmax variance sensitivity to sharp attention concentration (entropy collapse).
- **He, J., Liu, M., Olaleye, O. P., et al., & Roth, D. (2026).** *Think Twice Before You Write — an Entropy-based Decoding Strategy to Enhance LLM Reasoning.* [`arXiv:2604.00018`](https://arxiv.org/abs/2604.00018) — Allocates branching selectively at high-entropy, high-uncertainty token positions.
- **Zhou, S., Ling, R., Chen, J., Wang, X., Fan, T., & Wang, H. (2026).** *When More Thinking Hurts: Overthinking in LLM Test-Time Compute Scaling.* [`arXiv:2604.10739`](https://arxiv.org/abs/2604.10739) — Documents diminishing returns and "flip events" where extending reasoning chains causes models to abandon previously correct answers.

### Neuroscience & Cognitive Psychology of Creativity
- **Bartoli, E., Devara, E., Dang, H. Q., ..., Kenett, Y. N., ..., Sheth, S. A., & Shofty, B. (2024).** *Default mode network electrophysiological dynamics and causal role in creative thinking.* Brain, 147(10), 3409–3425. [`doi:10.1093/brain/awae199`](https://doi.org/10.1093/brain/awae199) — Intracranial stereo-EEG evidence (and direct cortical stimulation) establishing a causal role for the DMN in divergent thinking.
- **Rabinovich, R., Cowan, R. L., ..., Beaty, R. E., ..., Smith, E. H., & Shofty, B. (2025).** *Human brain network control of creativity.* bioRxiv (June 2025). — Investigates distinct cortical network roles gating creative access (DMN) and regulating output quality.
- **Chen, Q.-L., Kenett, Y. N., ..., & Beaty, R. E. (2025).** *Dynamic switching between brain networks predicts creative ability.* Communications Biology. — Links creative ability to dynamic switching between spontaneous/associative and cognitive-control networks.
- **Camarda, A., Salvia, E., Vidal, J., ..., & Cassotti, M. (2018).** *Neural basis of functional fixedness during creative idea generation: An EEG study.* Neuropsychologia, 118, 4–12. — Ties overcoming functional fixedness to frontal alpha power changes and inhibition of dominant conventional uses.
- **Boden, M. A. (2004).** *The Creative Mind: Myths and Mechanisms* (2nd ed.). Routledge. — Combinational, exploratory, and transformational creativity.
- **Nijstad, B. A., De Dreu, C. K. W., Rietzschel, E. F., & Baas, M. (2010).** *The dual pathway to creativity model: Creative ideation as a function of flexibility and persistence.* European Review of Social Psychology, 21(1), 34–77.
- **Cowan, N. (2001).** *The magical number 4 in short-term memory: A reconsideration of mental storage capacity.* Behavioral and Brain Sciences, 24(1), 87–114.
- **Gentner, D. (1983).** *Structure-mapping: A theoretical framework for analogy.* Cognitive Science, 7(2), 155–170.
- **Duncker, K. (1945).** *On problem-solving.* Psychological Monographs, 58(5). *(Functional fixedness / the candle problem.)*
- **Luchins, A. S. (1942).** *Mechanization in problem solving: The effect of Einstellung.* Psychological Monographs, 54(6).

---

## Notes on Contributing / Remixing

If you fork this, resist adding more phases or scoring rubrics — every time we tried, prompt bloat crowded the problem out of working memory. Test changes on real, messy problems with a blind second model instead of grading the prompt against itself.