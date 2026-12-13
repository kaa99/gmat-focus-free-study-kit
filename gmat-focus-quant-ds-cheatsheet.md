# GMAT Focus Edition Quant & Data Sufficiency Cheat Sheet (2026)

> **Focus Edition Purity Reminder:** Pure Euclidean Geometry (triangles, circles, polygons, 3D solids) is **permanently retired** on the GMAT Focus Edition. Quantitative Reasoning (21 Qs · 45 min · **NO calculator**) focuses on **Algebra, Arithmetic, Number Properties, Word Problems, Rates/Work, Mixtures, Overlapping Sets, Counting/Probability, and Statistics**, while **Data Sufficiency** now lives inside **Data Insights**.

---

## 1. The AD / BCE Data Sufficiency Decision Grid

Never read Statement (1) and Statement (2) together first. Follow this strict 2-branch tree:

| Step 1: Evaluate Statement (1) ALONE | Survivors | Step 2: Evaluate Statement (2) ALONE | Final Answer |
| :--- | :---: | :--- | :---: |
| **Sufficient** | **A, D** | Sufficient alone | **D** |
| **Sufficient** | **A, D** | Insufficient alone | **A** |
| **Insufficient** | **B, C, E** | Sufficient alone | **B** |
| **Insufficient** | **B, C, E** | Insufficient alone → Test **(1) + (2) Together** → Sufficient | **C** |
| **Insufficient** | **B, C, E** | Insufficient alone → Test **(1) + (2) Together** → Still Insufficient | **E** |

### The 5 Classic GMAC Data Sufficiency Traps
1. **Value DS requires ONE unique number:** If $x^2 = 9$, then $x = 3$ or $x = -3$ → **INSUFFICIENT** (two values).
2. **Yes/No DS — "Always NO" IS Sufficient:** If Statement (1) proves $x$ is **definitely NOT** positive, that answers the Yes/No question definitively → **SUFFICIENT**! Only "sometimes yes, sometimes no" is insufficient.
3. **Hidden non-integers / negatives / zero / fractions:** Unless the prompt explicitly states *"positive integer"*, always test **ZONE F**: **Z**ero, **O**ne, **N**egatives, **E**xtremes, **F**ractions ($0 < x < 1$).
4. **C-Trap (Over-combining):** When (1) and (2) look like two equations in two unknowns ($2x + 3y = 12$ and $4x + 6y = 24$), check whether one equation is just a scalar multiple of the other (infinitely many solutions → **E**), OR whether an integer constraint lets ONE equation alone uniquely pin down the answer (**A** or **B**)!
5. **Memory Contamination:** When testing Statement (2) alone, physically hide Statement (1) so you do not accidentally carry a constraint from (1) into (2).

---

## 2. High-Yield GMAT Focus Quant Formulas

### A. Rates, Work & Weighted Averages
- **Average Speed:** $\text{Avg Speed} = \dfrac{\text{Total Distance}}{\text{Total Time}}$ (NEVER take the simple average of two speeds unless the **times** are equal!).
- **Round-Trip Shortcut (equal distances at speeds $r_1, r_2$):** $\text{Avg Speed} = \dfrac{2 r_1 r_2}{r_1 + r_2}$.
- **Combined Work Rate:** $\dfrac{1}{T_{\text{both}}} = \dfrac{1}{t_1} + \dfrac{1}{t_2} \implies T_{\text{both}} = \dfrac{t_1 t_2}{t_1 + t_2}$ (for 2 machines working simultaneously).
- **Teeter-Totter (Alligation) for Weighted Averages & Mixtures:**
  $$\frac{w_1}{w_2} = \frac{\text{Avg}_2 - \text{Combined}}{\text{Combined} - \text{Avg}_1}$$
  *Example:* Mixing a 20% saline solution with a 50% saline solution to get 30% saline: $\frac{w_{20}}{w_{50}} = \frac{50 - 30}{30 - 20} = \frac{20}{10} = 2:1$.

### B. Overlapping Sets (Venn & 2×2 Matrix)
- **2-Set Formula:** $\text{Total} = A + B - \text{Both} + \text{Neither}$.
- **3-Set Formula (Exact-Overlap Form):**
  $$\text{Total} = A + B + C - (\text{Exactly 2}) - 2(\text{All 3}) + \text{Neither}$$
- **2×2 Double-Set Matrix:** Always draw a 3×3 grid (`A / Not A` vs. `B / Not B` + `Total` row/col) for percentage-of-percentage problems; pick `Total = 100` when no absolute counts are given.

### C. Number Properties, Primes & Divisibility
- **Total Positive Factors of $N = p^a q^b r^c$:** $(a + 1)(b + 1)(c + 1)$.
- **Trailing Zeros in $n!$:** $\left\lfloor \dfrac{n}{5} \right\rfloor + \left\lfloor \dfrac{n}{25} \right\rfloor + \left\lfloor \dfrac{n}{125} \right\rfloor + \cdots$
- **LCM & GCF Identity:** $\text{LCM}(a, b) \times \text{GCF}(a, b) = a \times b$.
- **Consecutive Integers:** Product of $k$ consecutive integers is always divisible by $k!$. Sum of $n$ consecutive integers equals $n \times \text{median}$ (for odd $n$, always divisible by $n$; for even $n$, never divisible by $n$).
- **Remainder Arithmetic:** If $N \equiv r_1 \pmod d$ and $M \equiv r_2 \pmod d$, then $N + M \equiv r_1 + r_2 \pmod d$ and $NM \equiv r_1 r_2 \pmod d$.

### D. Algebra, Functions, Sequences & Finance
- **Special Quadratics:** $(x + y)^2 = x^2 + 2xy + y^2$, $(x - y)^2 = x^2 - 2xy + y^2$, $x^2 - y^2 = (x - y)(x + y)$.
- **Absolute Value Inequalities:** $|x - a| < b \iff a - b < x < a + b$; $|x - a| > b \iff x < a - b \text{ or } x > a + b$.
- **Arithmetic Sequence:** $a_n = a_1 + (n - 1)d$; $\text{Sum} = \dfrac{n(a_1 + a_n)}{2}$.
- **Geometric Sequence:** $a_n = a_1 r^{n-1}$; $\text{Sum} = a_1 \dfrac{1 - r^n}{1 - r}$ ($r \neq 1$).
- **Compound Interest:** $A = P\left(1 + \dfrac{r}{n}\right)^{nt}$; **Percent Change Shortcut:** successive $+p\%$ then $-p\%$ ALWAYS nets a loss of $\dfrac{p^2}{100}\%$ (e.g., $+20\%$ then $-20\%$ = $-4\%$).

### E. Counting, Probability & Statistics
- **Permutations (order matters):** ${}_n P_r = \dfrac{n!}{(n - r)!}$ · **Combinations (order doesn't matter):** ${}_n C_r = \dfrac{n!}{r!(n - r)!}$.
- **Complementary Probability:** $P(\text{at least one}) = 1 - P(\text{none})$.
- **Standard Deviation (SD) Shifts:**
  - Adding/subtracting constant $c$ to every value: **Mean shifts by $+c$**, **SD is UNCHANGED**.
  - Multiplying every value by $k$: **Mean scales by $k$**, **SD scales by $|k|$**.
  - Moving an element closer to the mean decreases SD; adding a value equal to the mean decreases SD (if SD > 0).

---

Practice all of these live without a calculator on our **free 21-Q / 45-min Quant Section Mock**:
👉 https://freepracticetest.org/exams/gmat/mock-test/quant-section
