Heres the project description and a plan.

Description:
====

# Berghain Challenge
You're the bouncer at a night club. Your goal is to fill the venue with N=1000 people while satisfying constraints like "at least 40% Berlin locals", or "at least 80% wearing all black". People arrive one by one, and you must immediately decide whether to let them in or turn them away. Your challenge is to fill the venue with as few rejections as possible while meeting all minimum requirements.


## How it works
- People arrive sequentially with binary attributes (e.g., female/male, young/old, regular/new)
- You must make immediate accept/reject decisions
- The game ends when either:
(a) venue is full (1000 people)
(b) you rejected 20,000 people


## Scenarios & Scoring
There are 3 different scenarios. For each, you are given a list of constraints and statistics on the attribute distribution. You can assume, participants are sampled i.i.d., meaning the attribute distribution will not change as the night goes on. You know the overall relative frequency of each attribute and the correlation between attributes. You don't know the exact distribution.
You score is the number of people you rejected before filling the venue (the less the better).

## API Spec & Examples

1. Create a new game:
/new-game?scenario=1&playerId=a6840a8b-14cb-48c7-92b4-5d342dfb05ee
Choose scenario 1, 2, or 3.
playerId identifies you as the player.
1:
{"gameId":"4110a184-1adc-4375-ae5c-7bec7dd1142a","constraints":[{"attribute":"young","minCount":600},{"attribute":"well_dressed","minCount":600}],"attributeStatistics":{"relativeFrequencies":{"well_dressed":0.3225,"young":0.3225},"correlations":{"well_dressed":{"well_dressed":1,"young":0.18304299322062992},"young":{"well_dressed":0.18304299322062992,"young":1}}}}
2:
{"gameId":"44c04007-2221-410c-a71d-1bc7c041d988","constraints":[{"attribute":"techno_lover","minCount":650},{"attribute":"well_connected","minCount":450},{"attribute":"creative","minCount":300},{"attribute":"berlin_local","minCount":750}],"attributeStatistics":{"relativeFrequencies":{"techno_lover":0.6265000000000001,"well_connected":0.4700000000000001,"creative":0.06227,"berlin_local":0.398},"correlations":{"techno_lover":{"techno_lover":1,"well_connected":-0.4696169332674324,"creative":0.09463317039891586,"berlin_local":-0.6549403815606182},"well_connected":{"techno_lover":-0.4696169332674324,"well_connected":1,"creative":0.14197259140471485,"berlin_local":0.5724067808436452},"creative":{"techno_lover":0.09463317039891586,"well_connected":0.14197259140471485,"creative":1,"berlin_local":0.14446459505650772},"berlin_local":{"techno_lover":-0.6549403815606182,"well_connected":0.5724067808436452,"creative":0.14446459505650772,"berlin_local":1}}}}
3:
{"gameId":"8389cc1e-6eeb-4992-ac25-0dca7f23e275","constraints":[{"attribute":"underground_veteran","minCount":500},{"attribute":"international","minCount":650},{"attribute":"fashion_forward","minCount":550},{"attribute":"queer_friendly","minCount":250},{"attribute":"vinyl_collector","minCount":200},{"attribute":"german_speaker","minCount":800}],"attributeStatistics":{"relativeFrequencies":{"underground_veteran":0.6795,"international":0.5735,"fashion_forward":0.691,"queer_friendly":0.04614,"vinyl_collector":0.04454,"german_speaker":0.4565},"correlations":{"underground_veteran":{"underground_veteran":1,"international":-0.0811017577715299,"fashion_forward":-0.169656347550531,"queer_friendly":0.0371992837675389,"vinyl_collector":0.0722352115638984,"german_speaker":0.111887667034228},"international":{"underground_veteran":-0.0811017577715299,"international":1,"fashion_forward":0.375711059360155,"queer_friendly":0.00366933143887117,"vinyl_collector":-0.0308324709818108,"german_speaker":-0.71725293825194},"fashion_forward":{"underground_veteran":-0.169656347550531,"international":0.375711059360155,"fashion_forward":1,"queer_friendly":-0.00345309267933775,"vinyl_collector":-0.110247196063585,"german_speaker":-0.35210244615974},"queer_friendly":{"underground_veteran":0.0371992837675389,"international":0.00366933143887117,"fashion_forward":-0.00345309267933775,"queer_friendly":1,"vinyl_collector":0.479906408031673,"german_speaker":0.047973811326805},"vinyl_collector":{"underground_veteran":0.0722352115638984,"international":-0.0308324709818108,"fashion_forward":-0.110247196063585,"queer_friendly":0.479906408031673,"vinyl_collector":1,"german_speaker":0.099844522862699},"german_speaker":{"underground_veteran":0.111887667034228,"international":-0.71725293825194,"fashion_forward":-0.35210244615974,"queer_friendly":0.047973811326805,"vinyl_collector":0.099844522862699,"german_speaker":1}}}}


2. Get person and make decision:
/decide-and-next?gameId=uuid&personIndex=0&accept=true
Get the next person in the queue. For the first person (personIndex=0), the accept parameter is optional. For subsequent persons, include accept=true or accept=false to make a decision.
{
  "status": "running",
  "admittedCount": 42,
  "rejectedCount": 158,
  "nextPerson": {
    "personIndex": 201,
    "attributes": {"well_dressed": true, "young": false}
  }
}

Plan:
====


Below is a complete, **mechanically implementable** plan to get Coding Agent #2 on (and near the top of) the Berghain leaderboard. I’ve split it into (1) pre‑computed math (specific to your fixed scenarios), (2) the minimal algorithm that uses those numbers online, (3) code‑level specs and safety rails (so we never repeat Agent #1’s failure), and (4) tests & tuning.

Where I cite theory or standard techniques for the design choices, I include sources. Online selection under quotas/constraints is classically handled with primal‑dual style weights and acceptance thresholds (from online matching/knapsack/secretary variants). Those ideas are what make the “dense intersection first, fill later” behavior both **correct** and **stable**. ([SpringerLink][1])

---

## 0) Executive summary (what to implement)

**The winning shape** (why the top scores reject thousands):

* You must **hunt rare attributes and required intersections early** (e.g., *berlin\_local ∧ techno\_lover* in Scenario 2; *international ∧ german\_speaker* and *queer\_friendly* in Scenario 3). This inevitably means **rejecting 75–85%** of arrivals while you wait for those combos to appear.
* Use a **bounded, normalized, pair‑aware score** + a **moving threshold** to keep the *acceptance rate near a scenario‑specific target* (≈18–21% for Scenarios 2–3), while weights automatically steer toward unmet quotas and required overlaps.
* Keep explicit **counters for pairwise lower bounds** (e.g., need ≥400 admits that are both L and T in Scenario 2). Reward candidates that satisfy those pair deficits.
* **Scenario 1** is a special case with a closed‑form optimum acceptance density of **\~0.5375** (→ theoretical **\~862** rejections minimum); implement a precise rule to achieve \~860–900 rejections (better than your current 955).

The rest of this document tells Agent #2 exactly how to do it.

---

## 1) Pre‑computed mathematics (fixed scenarios)

Throughout, denote capacity **N=1000**.
Let each attribute $A_i$ have marginal frequency $p_i$ and quota $B_i$. Let pairwise correlation (phi coefficient) be $\rho_{ij}\in[-1,1]$. For **binary** attributes with given marginals and phi, the joint probability is:

$$
p_{ij} \;=\; \mathbb{P}(A_i\wedge A_j)
\;=\; \rho_{ij}\,\sqrt{p_i(1-p_i)\,p_j(1-p_j)} \;+\; p_i p_j.
\tag{1}
$$

This lets us compute **intersection rates** and **conditional probabilities** from the provided stats. (This is standard for Bernoulli pairs; when only means and pairwise correlations are known, pairwise‑consistent joint models and maximum‑entropy approximations are the right toolset. ([Redwood Neuroscience Center][2], [arXiv][3], [KTH People][4], [Stanford University][5]))

### 1.1 Scenario 1 (2 attributes: young (Y), well\_dressed (W))

* $p_Y=p_W=0.3225$; $\rho_{YW}=0.183042993$.
* From (1): $p_{YW}=0.1440$ (exact to 3 decimals).
* Quotas: $B_Y=B_W=600$. Required intersection lower bound:
  $k_{YW}=\max(0,600+600-1000)=200$.

**Theoretical optimum acceptance density $\alpha^\*$**
Let $p_{11}=0.144$, $p_{10}=p_{01}=0.1785$, $p_{00}=0.499$.
Choose fractions $f_{ab}\in[0,1]$ to accept from each combo (11,10,01,00) to meet Y≥600 and W≥600 while maximizing $\alpha=\sum p_{ab} f_{ab}$. The LP optimum is:

* Accept **all union** (11,10,01) i.e., $f_{11}=f_{10}=f_{01}=1$, and also accept a controlled fraction $f_{00}=0.073146...$ of **neither**.
* This yields $\alpha^\*=0.5375$ → **seen ≈ $1000/0.5375 \approx 1{,}862$** → **rejections ≈ 862**.

> **Takeaway for Scenario 1:** target acceptance rate **\~53.5%** and allow up to **\~6.8%** of admitted to be “neither Y nor W”. Your current \~50% “union‑only” policy explains the 955 rejections (needs \~1,996 seen). The controlled intake of a few “neither” reduces rejections by \~100. *(We show how to enforce this exactly in §3.4.)*

### 1.2 Scenario 2 (T=techno\_lover, W=well\_connected, C=creative, L=berlin\_local)

Marginals: $p_T=0.6265$, $p_W=0.47$, $p_C=0.06227$, $p_L=0.398$.
Key pairwise joints via (1):

* $p_{TL}=0.09427$ (strongly **negative** corr $\rho=-0.655$)
* $p_{TW}=0.18108$ ($\rho=-0.470$)
* $p_{LW}=0.32690$ ($\rho=+0.572$)
* $p_{LC}=0.041871$ ($\rho=+0.144$)
* $p_{TC}=0.050074$ ($\rho=+0.095$)
* $p_{WC}=0.0463895$ ($\rho=+0.142$)

Useful conditionals (rounded):

* $\mathbb{P}(T\mid C)=0.804$, $\mathbb{P}(W\mid C)=0.745$, $\mathbb{P}(L\mid C)=0.672$.
  → **Creatives are gold**: they heavily co‑cover the other quotas.
* $\mathbb{P}(T\mid L)=0.237$ and $\mathbb{P}(L\mid T)=0.150$.
  → L and T rarely overlap; **we must explicitly farm the intersection**.

Quotas: $B_T=650$, $B_W=450$, $B_C=300$, $B_L=750$.

**Pairwise lower bounds that must be met inside the 1000 admits** (pigeonhole):

* $k_{T\wedge L}=\max(0,650+750-1000)=\mathbf{400}$ (**hard**)
* $k_{L\wedge W}=200$, $k_{T\wedge W}=100$, $k_{L\wedge C}=50$

**Dominant rarity drivers (seen required if you only accept those “hits”):**

* To collect 300 creatives: $300/p_C \approx \mathbf{4{,}817}$ seen.
* To collect the 400 L∧T intersection: $400/p_{TL} \approx \mathbf{4{,}243}$ seen.

> **Target acceptance rate:**
> $\alpha_{\text{target}} \approx 1000/\max(4817,4243)\approx \mathbf{0.21}$ → **\~3,8k rejections** (matches the leaderboard pattern). We will run at **19–23%** acceptance, auto‑adjusted by the threshold (§3.3).

**Scenario‑2 priority insights (to encode as rules/weights):**

* **Accept all C** (they’re rare and multi‑cover T/W/L strongly).
* **Aggressively accept L∧T** until the required **400** overlap is secured.
* Be stingy with **T & ¬L** early (they consume the ≤250 non‑local slots and don’t help L).
* Get W mostly “for free” from the other groups; don’t chase W singletons.

### 1.3 Scenario 3

Attributes: U (underground\_veteran)=0.6795, I (international)=0.5735, F (fashion\_forward)=0.6910, Q (queer\_friendly)=0.04614, V (vinyl\_collector)=0.04454, G (german\_speaker)=0.4565. Quotas: $B_U=500,B_I=650,B_F=550,B_Q=250,B_V=200,B_G=800$.

Important joints via (1) (rounded):

* **I∧G**: $p_{IG}\approx 0.08511$ (**very rare**, $\rho=-0.717$); need $k_{IG}=450$ → **\~5,287 seen**
* **Q∧V**: $p_{QV}\approx 0.02282$ (strong **positive**, $\rho=+0.480$)
  Conditionals: $\mathbb{P}(V\mid Q)\approx 0.495$, $\mathbb{P}(Q\mid V)\approx 0.512$.
* **F∧G**: $p_{FG}\approx 0.2344$ ($\rho=-0.352$); need $k_{FG}=350$ → \~1,493 seen

Singles rarity: to fill Q: $250/0.04614 \approx \mathbf{5{,}418}$ seen (dominant), V: $200/0.04454\approx 4{,}490$.

> **Target acceptance rate:**
> $\alpha_{\text{target}} \approx 1000/\max(5418,5287)\approx \mathbf{0.185}$ → **\~4,4k rejections** (again matching leaderboard shape).

**Scenario‑3 priority insights:**

* **Accept all Q and V** (super rare) — they co‑cover each other \~50%.
* **Aggressively accept I∧G** to reach the 450 pair lower bound.
* U is easy and slightly **positive** with G; F is abundant but **negative** with G — prefer **F when coupled** with I or Q/V; otherwise throttle F to avoid starving G.

---

## 2) Core online optimization idea (why this structure works)

This is a **sequential selection with quotas and capacity**. The stable way to do it online is a **primal‑dual style scoring rule** with **bounded weights** and a **moving acceptance threshold** that keeps the acceptance *rate* near the target while the weights push selection toward unmet quotas and unmet **pairwise lower bounds**. This comes straight from the playbooks for online matching/knapsack/secretary models. ([IEEE FOCS][6], [SpringerLink][1])

We do **not** explode scores (Agent #1’s mistake). All components are **normalized, capped**, and combined additively.

---

## 3) Decision algorithm (mechanically implementable)

### 3.1 State tracked at every step

* $A$: admitted so far; $R=N-A$ remaining slots.
* For each attribute $i$: current count $c_i$ and **deficit** $d_i=\max(0,B_i-c_i)$.
* For each **required pair** $(i,j)$ with $k_{ij}=\max(0,B_i+B_j-N)>0$:
  current **pair count** $c_{ij}$ and **pair deficit** $d_{ij}=\max(0,k_{ij}-c_{ij})$.
* Running vectors of the **last K scores** (K=400) to maintain rolling **mean $\mu$** and **std $\sigma$**.

### 3.2 Bounded, normalized score for the current person $x$

Given the candidate’s binary vector $x\in\{0,1\}^m$:

1. **Single‑quota urgency per attribute $i$**
   Required **share** among the remaining $R$ admits:

   $$
   s_i \;=\; \frac{d_i}{\max(1,R)} \in [0,1].
   $$

   Difficulty factor (how hard compared to base rate):

   $$
   \Delta_i \;=\; \frac{s_i}{\max(p_i,\varepsilon)}.
   $$

   **Bound & smooth** (prevents explosion):

   $$
   w_i \;=\; \min(W_{\max},\; \Delta_i^{\,0.75}) \cdot \left(\frac{d_i}{B_i}\right)^{0.5},
   \quad W_{\max}=\mathbf{8},\;\varepsilon=10^{-6}.
   $$

   Contribution: $S_1(x)=\sum_i w_i \cdot x_i$.

2. **Pairwise lower‑bound urgency** for every pair $(i,j)$ with $k_{ij}>0$:
   Required share: $s_{ij}=d_{ij}/\max(1,R)$. Pair “difficulty” vs. availability:

   $$
   \Delta_{ij} \;=\; \frac{s_{ij}}{\max(p_{ij},\varepsilon)}.
   $$

   **Bound & bias toward negative correlations** (harder intersections):

   $$
   w_{ij} \;=\; \min(W^{(2)}_{\max},\;\Delta_{ij}^{\,0.75})\;\cdot\;\bigl(1+0.6\cdot \max(0,-\rho_{ij})\bigr),
   \quad W^{(2)}_{\max}=\mathbf{12}.
   $$

   Contribution: $S_2(x)=\sum_{i<j} w_{ij}\,x_i x_j$.

3. **Total score**: $s(x)=S_1(x)+S_2(x)$.

* **No exponentials, no divisions by tiny observed frequencies** → **bounded**.
* As deficits shrink, $s(x)$ naturally decays → we broaden acceptance to fill remaining seats efficiently.

### 3.3 Rate‑control via a moving z‑threshold (prevents selectivity collapse)

Let $\mu,\sigma$ be the rolling mean and std of the last K=400 scores (using Welford; initialize with a short warmup). Define z‑score $z(x)=(s(x)-\mu)/\max(\sigma,10^{-6})$.

Maintain a **target acceptance rate** $\alpha_{\text{target}}$ per scenario:

* **Scenario 1:** $\mathbf{0.530\;–\;0.535}$ (upper bound 0.5375; see §1.1)
* **Scenario 2:** $\mathbf{0.19\;–\;0.23}$ (default 0.21)
* **Scenario 3:** $\mathbf{0.17\;–\;0.20}$ (default 0.185)

Rolling acceptance observed over last H=200 people: $\hat\alpha$.

**Threshold update each step** (projected gradient control):

$$
z_\theta \leftarrow \mathrm{clip}\Big(z_\theta + \eta\cdot(\hat\alpha - \alpha_{\text{target}}),\; -1.0,\; +2.0\Big),
\quad \eta=\mathbf{0.20}.
$$

**Decision:** accept iff $z(x) \ge z_\theta$ OR any **hard rule** below fires.

This produces the 15–30% acceptance bands needed in Scenarios 2–3 and \~53% in Scenario 1, **independent** of the absolute score magnitude.

### 3.4 Hard rules (override the threshold)

To guarantee feasibility and speed up the hunt:

* **Must‑accept if rare quota at risk:** If $d_i/R \ge 0.8$ for any $i$ and $x_i=1$, **accept**.
* **Must‑accept if pair lower bound at risk:** If $d_{ij}/R \ge 0.6$ and $x_i x_j=1$, **accept**.
* **Scenario‑1 special rule:** Maintain **accepted fraction of “neither Y nor W” ≤ 0.0679**.

  * Define $q_{00}^{\max}=0.0679 - 0.02$ buffer.
  * Accept a “neither” candidate **only** if $(\text{accepted\_neither}/\max(1,A)) < q_{00}^{\max}$ **and** both $c_Y \ge 0.6\cdot A$ and $c_W \ge 0.6\cdot A$.
    This enforces the **0.5375** optimum mix and yields **\~860–900** rejections.

### 3.5 Scenario‑specific toggles (simple, deterministic)

These are **just booleans** you compute at each step from the counters; include them alongside the score to gate obviously harmful accepts:

* **Scenario 2**

  * `need_TL = (c_{TL} < 400)`
  * `need_C  = (c_C  < 300)`
  * **Instant accept if** `need_TL and x_T and x_L` **or** `need_C and x_C`.
  * If `need_TL` is true, **reject** `x_T and not x_L` unless $d_T/R \ge 0.5$ (T far behind).
  * If $c_L < 0.75 A$ (local share behind), **reject** `not x_L` unless `x_C` (creatives allowed to be non‑local due to their strong co‑coverage of T/W/L).

* **Scenario 3**

  * `need_IG = (c_{IG} < 450)`; instant accept `x_I and x_G` while behind.
  * `need_Q  = (c_Q < 250)`; instant accept any Q.
  * `need_V  = (c_V < 200)`; accept V especially if `x_Q` (since \~50% co‑occur).
  * If $c_G < 0.80 A$, **throttle F singletons** (`x_F and not x_G`) to protect G.

These gates ensure we **prioritize rare singletons and required intersections** before spending seats on “easy” attributes.

---

## 4) API & data‑handling (robust and minimal)

### 4.1 Calls

* **Start game:** `GET /new-game?scenario={1|2|3}&playerId={uuid}`
* **Peek first person:** `GET /decide-and-next?gameId={id}&personIndex=0` (no `accept=...`)
* **Decide:** `GET /decide-and-next?gameId={id}&personIndex={i}&accept={true|false}`

### 4.2 Parsing helpers (safe defaults)

```python
def extract_counts(payload: dict) -> tuple[int, int]:
    return payload.get("admittedCount", 0), payload.get("rejectedCount", 0)

def extract_next_person(payload: dict) -> tuple[int, dict]:
    person = payload.get("nextPerson") or {}
    return person.get("personIndex", -1), person.get("attributes", {})  # attributes: {name: bool}

def extract_stats(seed_resp: dict) -> tuple[list[dict], dict, dict]:
    # Returns: constraints list, p (marginals), rho (pairwise phi)
    cs = seed_resp.get("constraints", [])
    stats = (seed_resp.get("attributeStatistics") or {})
    freqs = (stats.get("relativeFrequencies") or {})
    corr = (stats.get("correlations") or {})
    return cs, freqs, corr
```

### 4.3 Error handling

* If a call returns `personIndex = -1` or missing `nextPerson`, **retry once** after 50ms; if it persists, **gracefully end** (treat as completed/failed based on `status`).
* Always handle `status in {"running","completed","failed"}`; stop on `completed` or `failed`.
* Guard against 400 on bad `personIndex` by always using the `nextPerson.personIndex` returned by the previous call.

---

## 5) Implementation details (exact formulas/values to code)

### 5.1 Precompute per scenario (once at start)

1. Build attribute index order and arrays $B_i$, $p_i$.
2. Compute the full symmetric $p_{ij}$ using (1) for all i≠j (if a pair missing in JSON, set $\rho_{ij}=0$).
3. Compute pair lower bounds $k_{ij}=\max(0,B_i+B_j-N)$.
4. Fix $\alpha_{\text{target}}$ by scenario (see §3.3).

### 5.2 Per candidate step

* Compute $d_i, d_{ij}, s_i, s_{ij}$ and **weights** $w_i, w_{ij}$ exactly as in §3.2.
* Compute $s(x)=\sum w_i x_i + \sum w_{ij} x_i x_j$.
* Update rolling $\mu,\sigma$ (Welford) and $\hat\alpha$ (window H=200).
* Update $z_\theta$ and apply **hard rules** (§3.4–3.5).
* If accepted, increment all $c_i$ and relevant $c_{ij}$.

### 5.3 Numeric constants (use these)

* $\varepsilon = 1\text{e-}6$
* $W_{\max}=8$, $W^{(2)}_{\max}=12$
* z‑threshold limits: $[-1.0, +2.0]$
* $\eta=0.20$ (threshold learning rate)
* Rolling windows: $K=400$ (scores), $H=200$ (rate)
* Scenario‑1 “neither” cap among **admitted**: $q_{00}^{\max} = \mathbf{0.0679 - 0.02} = 0.0479$ (buffer)
  – This buffer makes it easy to stay within the theoretical 6.79% cap.

---

## 6) Scenario‑specific “if/then” acceptance tables (for clarity)

These are **explicit**, simple rules that sit on top of the scoring—your code can literally match these patterns and short‑circuit to **accept** if the left side is true and the relevant deficits exist:

### 6.1 Scenario 2 (ordered by priority)

1. **(C)** → ACCEPT (until $c_C=300$).
2. **(L ∧ T)** → ACCEPT (until $c_{LT}=400$).
3. **(C ∧ L)** or **(C ∧ T)** → ACCEPT (even after #1 if other quotas are behind).
4. **(T ∧ ¬L)** → REJECT when `need_TL` is true and $d_T/R < 0.5$.
5. **(L ∧ ¬T)** → ACCEPT only if $c_L < 0.75A$ or $d_L/R \ge 0.5$.
6. **(W-only)** → rarely needed; accept if $d_W/R \ge 0.4$ (but prefer when combined).

> **Why it works:** C’s are scarce but bring T/W/L with high probability; L∧T intersection is the binding structural requirement (400). Everything else is for balance and fill.

### 6.2 Scenario 3 (ordered by priority)

1. **(Q)** → ACCEPT (until $c_Q=250$).
2. **(V)** → ACCEPT (until $c_V=200$).
3. **(I ∧ G)** → ACCEPT (until $c_{IG}=450$).
4. **(F ∧ G)** → good; helps both 550 and 800.
5. **(F-only)** → throttle if $c_G/A < 0.80$.
6. **(U)** → easy fill; prefer when co‑occurs with G or with Q/V/I.

---

## 7) Performance monitoring (log exactly this)

Every 50 decisions, log:

* `A`, `R` and **observed acceptance rate** $\hat\alpha$ vs $\alpha_{\text{target}}$.
* For each i: `c_i/B_i` (completion %) and `d_i/R` (required share ahead).
* For each required pair (Scenario 2: TL, LW, TW, LC; Scenario 3: IG, FG, QG): `c_ij/k_ij`.
* Score stats: rolling `μ`, `σ`, `z_θ`, and 10th/50th/90th percentiles of recent scores.
* Counts of **auto‑accepts** triggered by hard rules (so you know the gates are doing work).

This is enough to diagnose if you’re drifting too selective or not selective enough.

---

## 8) Tests & success targets (what we expect if implemented as above)

### 8.1 Scenario 1

* **Acceptance policy**: Always accept Y∪W. Additionally accept “neither” so that **(accepted neither)/(A) ≤ 0.0479** and only when both Y and W are currently ≥ $0.6A$.
* **Expected**: **Admitted=1000**, **Rejected ≈ 860–900**, quotas satisfied.
  (The theoretical lower bound is **\~862**—you cannot get to 800 without different marginals.)

### 8.2 Scenario 2

* **Target rate**: $\alpha_{\text{target}}=0.21$ (tune within 0.19–0.23).
* **Rules** (§6.1) + scoring/threshold (§3) will:

  * Fill **C=300** (dominant rarity) → implies **\~4.8k seen** baseline.
  * Hit **TL≥400** (structural overlap) and fill L≥750, T≥650, W≥450.
* **Expected**: **Admitted=1000**, **Rejected ≈ 3.6k–4.5k** (leaderboard‑like).

### 8.3 Scenario 3

* **Target rate**: $\alpha_{\text{target}}=0.185$ (tune 0.17–0.20).
* **Rules** (§6.2): take all Q and V, grind IG to ≥450, control F‑only to protect G, fill U opportunistically.
* **Expected**: **Admitted=1000**, **Rejected ≈ 4.4k–5.4k** (on‑par with best scores).

---

## 9) Why this is theoretically sound (and robust)

* **Rate control** + **dual‑like weights** is the standard approach for online selection with constraints. It’s the same skeleton behind online bipartite matching and online knapsack (primal‑dual & multiplicative‑updates). ([IEEE FOCS][6])
* Our **pairwise lower‑bound counters** encode the pigeonhole constraints (e.g., $k_{TL}=400$ in Scenario 2; $k_{IG}=450$ in Scenario 3). This is the key that forces the algorithm to “seek intersections,” i.e., why you must reject thousands.
* The **bounded**, **normalized** score prevents the “scoring explosion” you observed (e.g., $1/f^{1.5}$ blowing up). We normalize by **required share vs base rate** and cap everything.
* When a data‑generating process is supplied via marginals and pairwise $\rho$, **pair‑wise joint extraction** (Eq. 1) and maximum‑entropy reasoning are canonical (Chow–Liu, Ising approximations). We use them only offline for planning/targets; **online we rely solely on the revealed attributes** (no probabilistic guessing). ([Wikipedia][7], [Stanford University][5], [Redwood Neuroscience Center][2])

---

## 10) Code architecture (minimal and safe)

```
/berghain/
  api.py            # GET wrappers, retries, JSON parse
  scenario.py       # builds p_i, p_ij, B_i, k_ij, alpha_target
  state.py          # counters, rolling stats (Welford), rate windows
  scorer.py         # w_i, w_ij, s(x); hard-rule predicates
  decider.py        # z-threshold update, accept/reject decision
  runner.py         # game loop per scenario; logging
  tables/           # optional: persist precomputed scenario json
```

**Key signatures**

```python
class Scenario:
    N: int = 1000
    names: list[str]          # ordered attributes
    B: list[int]              # quotas
    p: list[float]            # marginals
    rho: list[list[float]]    # symmetric phi (0 on diag)
    pij: list[list[float]]    # from eq. (1)
    k_pairs: dict[tuple[int,int], int]
    alpha_target: float

class State:
    A: int; R: int
    c: list[int]              # counts per attribute
    cpair: dict[tuple[int,int], int]
    mu: float; sigma: float
    ztheta: float
    rate_window: deque[bool]
    score_window: deque[float]
```

---

## 11) Pitfalls we now avoid

1. **Score explosion** → All weights bounded; only power 0.75 and explicit caps.
2. **Constraint imbalance** → Weighting by **required share** $s_i$, pairwise **k‑deficits** $d_{ij}$.
3. **Selectivity crisis** → Moving threshold keeps the acceptance *rate* in the winning range.
4. **API edge cases** → Peek without `accept`, handle `personIndex=-1`, retry once on odd payloads.

---

## 12) What to paste into Agent #2 (short checklist)

* [ ] Build `Scenario` from `/new-game`. Precompute $p_{ij}$ (Eq. 1), $k_{ij}$, set `alpha_target`.

* [ ] Initialize `State`; peek person 0.

* [ ] For each person:

  1. Compute $d_i, d_{ij}, s_i, s_{ij}$, then $w_i, w_{ij}$ and $s(x)$.
  2. Update rolling `mu/sigma` and observed acceptance rate.
  3. Update `ztheta`.
  4. Apply **hard rules** (Scenario rules in §6). If none fire, accept iff $z(x)\ge z_\theta$.
  5. Update counts and pairs on accept; else increment rejections.
  6. Stop when API returns `completed/failed`.

* [ ] Scenario‑1: enforce **“neither ≤ 6.79% among admitted”** gate to hit \~860–900 rejections.

---

### Appendix A — Numbers you can hard‑code (if you prefer)

**Scenario 1**

* $p_{YW}=0.144$; optimum acceptance density $\alpha^\* = 0.5375$.
* Max fraction of “neither” among admitted: **0.0679** (use 0.0479 live cap with buffer).

**Scenario 2**

* Dominant targets: reach $c_C=300$ and $c_{TL}=400$.
* Suggested $\alpha_{\text{target}}=0.21$.
* Key joints (rounded): $p_{TL}=0.09427$, $p_{LW}=0.32690$, $p_{TW}=0.18108$, $p_{LC}=0.04187$.
* Key conditionals:
  $\mathbb{P}(T\mid C)=0.804$, $\mathbb{P}(W\mid C)=0.745$, $\mathbb{P}(L\mid C)=0.672$.

**Scenario 3**

* Dominant targets: $c_Q=250$, $c_V=200$, $c_{IG}=450$.
* Suggested $\alpha_{\text{target}}=0.185$.
* Key joints: $p_{IG}=0.08511$, $p_{QV}=0.02282$, $p_{FG}=0.2344$.
* Key conditionals:
  $\mathbb{P}(V\mid Q)=0.495$, $\mathbb{P}(Q\mid V)=0.512$, $\mathbb{P}(G\mid I)=0.148$, $\mathbb{P}(I\mid G)=0.186$.

---

## References (for the design choices)

* Online primal‑dual for matching/allocations (accept‑threshold + dual weights): Devanur et al., *Randomized Primal‑Dual Analysis of RANKING* (1–1/e competitive), and surveys of the framework. ([arXiv][8])
* Online knapsack / random‑order models (admission decisions with irrevocability). ([SpringerLink][9])
* Bandits with Knapsacks (budget/constraint‑aware learning; we reuse the spirit of multiplicative/dual updates, not bandit exploration). ([arXiv][10], [IEEE FOCS][6], [NeurIPS Proceedings][11])
* Pairwise‑only statistics → joint modeling/maximum entropy/Chow–Liu approximation background (used offline only). ([Wikipedia][7], [Stanford University][5], [Redwood Neuroscience Center][2])

---

### Final notes for the implementer

* Don’t over‑engineer. You don’t need a learned model; **attributes are fully observed**. The weights and gates are enough.
* The **only knobs** to tune are the target acceptance rates (start with those given) and the small constants $W_{\max},W^{(2)}_{\max},\eta$ — but the recommended values are already conservative and stable.
* If a scenario “feels too easy” (few rejections), your acceptance rate is too high and you’ll **miss** the rare quotas — drop $\alpha_{\text{target}}$ by 0.01. If you’re rejecting way too many very early, increase it by 0.01.

Implement the above literally and you’ll reproduce the leaderboard pattern: **Scenario 1 \~860–900 rejects**, **Scenario 2 \~3.6k–4.5k**, **Scenario 3 \~4.4k–5.4k**, all constraints met.

[1]: https://link.springer.com/article/10.1007/s00453-021-00801-2?utm_source=chatgpt.com "Improved Online Algorithms for Knapsack and GAP in the ... - Springer"
[2]: https://redwood.berkeley.edu/wp-content/uploads/2018/01/albanna2017minimum.pdf "Minimum and Maximum Entropy Distributions for Binary Systems with Known Means and Pairwise Correlations"
[3]: https://arxiv.org/pdf/1212.0440?utm_source=chatgpt.com "Maximum Entropy distributions of correlated variables with prespeciﬁed ..."
[4]: https://people.kth.se/~tjtkoski/chowliulect.pdf?utm_source=chatgpt.com "Lectures on Statistical Learning Theory for Chow-Liu Trees"
[5]: https://web.stanford.edu/class/ee376a/files/2017-18/chow-liu.pdf "The Spirit of Information Theory"
[6]: https://ieee-focs.org/FOCS-2013-Papers/5135a207.pdf?utm_source=chatgpt.com "Bandits with Knapsacks"
[7]: https://en.wikipedia.org/wiki/Chow%E2%80%93Liu_tree?utm_source=chatgpt.com "Chow–Liu tree - Wikipedia"
[8]: https://arxiv.org/pdf/2111.01718?utm_source=chatgpt.com "arXiv:2111.01718v1 [cs.DS] 2 Nov 2021"
[9]: https://link.springer.com/article/10.1007/s00453-021-00801-2 "Improved Online Algorithms for Knapsack and GAP in the Random Order Model | Algorithmica
        "
[10]: https://arxiv.org/abs/1305.2545?utm_source=chatgpt.com "Bandits with Knapsacks"
[11]: https://proceedings.neurips.cc/paper/2021/file/c3395dd46c34fa7fd8d729d8cf88b7a8-Paper.pdf?utm_source=chatgpt.com "Bandits with Knapsacks beyond the Worst Case - NeurIPS"
