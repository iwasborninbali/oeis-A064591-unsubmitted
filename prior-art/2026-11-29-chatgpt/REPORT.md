> **Unverified report of a ChatGPT agent** (thread `prior-art-a064591`, sent 2026-11-29T09:04:29Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll read the OEIS entry first, then trace its references and search independently for both the reciprocal-divisor identity and the conjecture reduction. I’ll distinguish verified full-text results from search snippets and record gaps in coverage.

I found a second OEIS entry by Lagneau, A257996 (May 2015), that repeats the reciprocal condition in a broader family of equations. The 1987 paper also states the exact Ligh–Wall conjecture. Neither source, in the passages examined so far, gives the proposed reduction.

The mathematical claim checks out independently, including the odd-perfect-number implication. I also found older OEIS entries on reciprocal sums of even divisors that provide a closely related characterization. I’ll distinguish those precursors from an explicit statement of the lab’s result.

# **Independent prior-art search report**

****Athanor Lab — A064591: Lagneau's conjecture of 21 January 2015****

| Field | Details |
| --- | --- |
| Search date | 29 November 2026 |
| Classification | MSC 11A25; arithmetic functions; perfect numbers |
| Subject | Reciprocal-divisor characterization and equivalence of conjectures |
| Overall verdict | `follows` |
| Earlier explicit statement of the complete reduction | Not found |
| Mathematical validity of the submitted claim | Independently verified |
| Confidence in mathematical validity | High |
| Confidence in bibliographic completeness | Medium |
| Search status | Substantial but incomplete |

****Principal finding:**** I found no independent publication explicitly giving both parts of the proposed result. However, the mathematical ingredients are established, and closely related reciprocal-divisor results were contributed to the OEIS by Michel Lagneau himself in 2013, before his 2015 conjecture.

I also found a second OEIS entry, ****A257996****, in which Lagneau repeats the conjectured characterization without identifying it as conjectural.

The proposed write-up is mathematically justified and potentially useful as an OEIS reference. It should be presented as an elementary clarification and reduction of an existing conjecture, rather than as the discovery of a new class of perfect numbers.

## **1. Vocabulary**

The following vocabulary was used to organize the searches, including alternative mathematical formulations that might conceal earlier treatments of the same object.

### **Primary terminology**

| Concept | Names and variants |
| --- | --- |
| Nonunitary perfect numbers | Non-unitary perfect numbers; nonunitary divisor sums; non-unitary divisors |
| Ordinary perfect numbers | Perfect integers; even perfect numbers; odd perfect numbers; Euclid–Euler numbers |
| Reciprocal condition | Sum of reciprocals of divisors; sum of inverses of divisors; reciprocal divisor sums |
| Parity restrictions | Even divisors; odd divisors; divisors divisible by four; alternating divisor sums |
| Generalizations | Abundancy index; multiply-perfect numbers; multiperfect numbers; nonunitary abundant numbers |
| Known family | Four times a perfect number; four times an even perfect number; Mersenne-prime constructions |
| Named conjectures | Lagneau's conjecture; Ligh–Wall conjecture; odd perfect number conjecture |

### **Mathematical notation and equivalent formulations**

$$
\sigma^\#(n)=\sigma(n)-\sigma^*(n)
$$

$$
\sigma^\#(n)=n
$$

Here $\sigma^*$ is also written $\sigma_u$, $u\sigma$, or `usigma`.

$$
s_0(n)=\sum_{\substack{d\mid n\\2\mid d}}\frac1d,
\qquad
s_1(n)=\sum_{\substack{d\mid n\\2\nmid d}}\frac1d.
$$

$$
2s_0(n)-s_1(n)=1
$$

$$
n=4P,\qquad \sigma(P)=2P
$$

$$
n=2^{p+1}(2^p-1)
$$

The distinction between the last two formulations is essential: the former includes hypothetical odd perfect numbers, whereas the latter does not.

### **Other languages and neighboring terminology**

| Language or field | Search vocabulary |
| --- | --- |
| French | Diviseurs pairs, diviseurs impairs, inverses des diviseurs, nombres parfaits |
| German | Nichtunitäre Teiler, vollkommene Zahlen |
| Russian | Неунитарные делители, совершенные числа |
| Computational number theory | Divisor sums, computational searches, Mersenne primes |
| Algebra | Spectral bases, power-spectral numbers |
| Japanese mathematical literature | オイラー完全数 — Euler perfect numbers; オイラーϕ完全数 — Euler phi-perfect numbers |

The algebraic and Japanese terminology emerged during numerical fingerprint searching.

## **2. Search log**

### **Counting convention**

The search interface returned ranked selections of results, sometimes pooling several queries, rather than complete database hit counts.

Consequently:

- ****NR**** means that the total number of records returned by the underlying index was not reported.
- ****Screened**** means that the returned titles and excerpts were examined; it does not mean every underlying record was opened.
- ****Blocked**** means that direct retrieval failed.
- Finding identifiers refer to Section 3.

I have not reconstructed or invented exact hit counts where the interface did not supply them. This is a limitation of the audit log.

### **2.1. OEIS searches**

| # | Source | Exact query or request | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A064591` | Blocked directly; indexed copy available | 1 | F1 |
| 2 | Web/OEIS | `OEIS A064591 nonunitary perfect Lagneau` | NR | Screened | F1–F3 |
| 3 | OEIS | `https://oeis.org/A064591/internal` | Indexed copy; direct access blocked | 1 | F1 |
| 4 | OEIS | `https://oeis.org/A064591/history` | Blocked | 0 | — |
| 5 | OEIS | `https://oeis.org/draft/A064591` | Blocked | 0 | — |
| 6 | Web/OEIS | `site:oeis.org A064591 history draft` | NR | Screened | F1 |
| 7 | Web/OEIS | `site:oeis.org "24, 112, 1984, 32512"` | NR | Screened | F1, F4 |
| 8 | Web/OEIS | `site:oeis.org "1984, 32512, 134201344"` | NR | Screened | F1 |
| 9 | Web/OEIS | `site:oeis.org "6, 28, 496, 8128" "4"` | NR | Screened | Related perfect-number entries |
| 10 | Web/OEIS | `site:oeis.org "88, 1872, 30528"` | NR | Screened | No decisive result |
| 11 | Web/OEIS | `site:oeis.org "48, 224, 3968, 65024"` | NR | Screened | F4 |
| 12 | Web/OEIS | `site:oeis.org "four times" "perfect numbers"` | NR | Screened | F1, F2 |
| 13 | Web/OEIS | `site:oeis.org "sum of reciprocals of even divisors"` | NR | Screened | F5–F7 |
| 14 | Web/OEIS | `site:oeis.org "sum of the reciprocals of the even divisors"` | NR | Screened | F5–F7 |
| 15 | Web/OEIS | `site:oeis.org "sum of divisors" "even" "odd" "Lagneau" "perfect"` | NR | Screened | F4–F7 |
| 16 | Web/OEIS | `"A064591" "A139256"` | NR | Screened | Related entries |
| 17 | OEIS | Direct retrieval of A000203, A034448, A048146, A063870, A064592–A064599, A000396, A000668 | 14 requests, mixed accessibility | Accessible entries and indexed excerpts | F1, related divisor functions |
| 18 | Web/OEIS | `site:oeis.org A000203 sigma`; `site:oeis.org A034448 unitary divisors`; `site:oeis.org A048146 nonunitary` | NR | Screened | Definitions |
| 19 | Web/OEIS | `site:oeis.org A064596`; `site:oeis.org A064597`; `site:oeis.org A064598`; `site:oeis.org A000668 Mersenne primes` | NR | Screened | Related sequences |
| 20 | OEIS | Direct retrieval of A257996, A139256, A224907, A225241 | 4 | 4 | F4–F6 |
| 21 | OEIS | Direct retrieval of A224832, A325637, A194771 | Mixed/blocked | Indexed excerpts | F7 |
| 22 | Web/OEIS | `site:oeis.org/A064591 "Lagneau" "Ligh"` | NR | Screened | F1 |
| 23 | Web/OEIS | `site:oeis.org/A224832 "even divisors"`; `site:oeis.org/A325637 "perfect"`; `site:oeis.org/A194771` | Pooled | Screened | F7 |

### **2.2. Mathematical literature and citation indexes**

| # | Source | Exact query or request | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 24 | Web | `"nonunitary perfect" OR "non-unitary perfect" numbers` | NR | Screened | F2, F3 |
| 25 | Web | `"nonunitary perfect numbers" OR "non-unitary perfect numbers" -site:oeis.org` | NR | Screened | F2, F3, F8 |
| 26 | Web | `"functions of non-unitary divisors" citations` | NR | Screened | F2, F3, F9 |
| 27 | Fibonacci Quarterly | Ligh and Wall, **Functions of Non-Unitary Divisors** | 1 | 1, including page images | F2 |
| 28 | Fibonacci Quarterly | Hagis, **Odd Nonunitary Perfect Numbers** | 1 | 1, including page images | F3 |
| 29 | zbMATH Open | `site:zbmath.org "nonunitary" OR "non-unitary" perfect` | NR | Screened | None decisive |
| 30 | zbMATH Open | `site:zbmath.org "Functions of non-unitary divisors"` | No useful match | Screened | — |
| 31 | zbMATH Open | `https://zbmath.org/?q=ti%3A%22nonunitary%22` | Blocked | 0 | — |
| 32 | arXiv, all years | `site:arxiv.org "nonunitary" OR "non-unitary" "perfect numbers"` | NR | Screened | No exact relevant theorem |
| 33 | arXiv, last 24 months | Same query, restricted to approximately 730 days | NR | Screened | No exact relevant theorem |
| 34 | arXiv | `https://arxiv.org/search/?query=nonunitary+perfect+numbers&searchtype=all` | 5 visible | 5 screened | Physics matches, not relevant |
| 35 | Google Scholar | `https://scholar.google.com/scholar?q=%22nonunitary+perfect+numbers%22` | Blocked | 0 | — |
| 36 | Semantic Scholar | `site:semanticscholar.org "nonunitary perfect" OR "functions of non-unitary divisors"` | NR | Screened | None decisive |
| 37 | Semantic Scholar | `site:semanticscholar.org "Functions of Non-Unitary Divisors"` | No useful match | Screened | — |
| 38 | OpenAlex | `site:openalex.org "nonunitary" perfect numbers` | NR | Screened | None decisive |
| 39 | OpenAlex | `site:openalex.org "Odd nonunitary perfect numbers"` | No useful match | Screened | — |
| 40 | OpenAlex API | `https://api.openalex.org/works?search=nonunitary%20perfect%20numbers` | Blocked | 0 | — |
| 41 | Crossref | `site:crossref.org "nonunitary perfect" OR "functions of non-unitary divisors"` | NR | Screened | None decisive |
| 42 | Crossref API | Bibliographic query for `Functions of non-unitary divisors`, `rows=3` | Blocked | 0 | — |
| 43 | Web | `"nonunitary" "Ligh" "Wall" "perfect" -site:oeis.org` | NR | Screened | F2, F3, F8 |
| 44 | Web | `"Nonunitary divisors" Sastry` | NR | Screened | F9 |
| 45 | Web | `"nonunitary abundant" Sellers` | NR | Screened | F9 |
| 46 | Web | `"non-unitary perfect numbers" "Sastry"` | NR | Screened | F9 |
| 47 | Citation chasing | References and introductions of Ligh–Wall and Hagis | 2 papers | 2 reference lists | F2, F3 |
| 48 | A-number citations | `"A064591" -site:oeis.org -site:sequencedb.net -iwasborninbali -Kudriashov` | NR | Screened | F10 |
| 49 | Web | `"nonunitary perfect" "Lagneau" -site:oeis.org -Kudriashov -Athanor` | NR | Screened | No explicit reduction |

### **2.3. Reciprocal-divisor and alternative-formulation searches**

| # | Source | Exact query | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 50 | Web | `"reciprocals" "even divisors" "odd divisors" perfect numbers` | NR | Screened | F4–F7 |
| 51 | Web | `"inverse" "even divisors" "odd divisors" Lagneau` | NR | Screened | F1 |
| 52 | Web | `"Lagneau" "2*s0-s1"` | NR | Screened | F1, F4 |
| 53 | Web | `"even divisors" "odd divisors" "reciprocals" "perfect"` | NR | Screened | F4–F7 |
| 54 | Web | `"sum of reciprocals" "even divisors" "perfect number"` | NR | Screened | F5 |
| 55 | Web | `"sum of reciprocals of even divisors" "twice" perfect` | NR | Screened | F5–F7 |
| 56 | Web | `"divisors divisible by 4" "perfect" "reciprocals"` | NR | Screened | No exact characterization |
| 57 | Web | `"sigma(n/4)" "perfect" divisors` | NR | Screened | No exact characterization |
| 58 | Web | `"4 times a perfect number" divisors` | NR | Screened | Related results |
| 59 | Web | `"four times a perfect number" divisors` | NR | Screened | Related results |
| 60 | French web | `"diviseurs pairs" "diviseurs impairs" "inverses" "parfaits"` | NR | Screened | No exact result |
| 61 | German web | `"nichtunitäre" "vollkommene" Zahlen` | NR | Screened | No exact result |
| 62 | Russian web | `"неунитарные" "совершенные" числа` | NR | Screened | No exact result |
| 63 | Plain numerical web search | `24 112 1984 32512 134201344 34359476224` | NR | Screened | F10, F11 |

### **2.4. Discussion archives, repositories and recent work**

| # | Source | Exact query | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 64 | MathOverflow | `site:mathoverflow.net "Lagneau" "perfect" OR "A064591"` | NR | Screened | F8 |
| 65 | MathOverflow | Question 306760, answer 463487 | 1 thread | 1 | F8 |
| 66 | Mathematics Stack Exchange | `site:math.stackexchange.com ("nonunitary perfect" OR "non-unitary perfect" OR "even divisors" "odd divisors" "reciprocals")` | NR | Screened | No decisive result |
| 67 | SeqFan | `site:list.seqfan.eu "A064591" OR "nonunitary perfect" OR "A257996"` | NR | Screened | No decisive result |
| 68 | Wikipedia | `site:en.wikipedia.org "nonunitary perfect" OR "non-unitary perfect"` | NR | Screened | No exact reduction |
| 69 | MathWorld | `site:mathworld.wolfram.com "nonunitary" "perfect"` | NR | Screened | F12 |
| 70 | Erdős Problems | `site:erdosproblems.com "odd perfect" OR "nonunitary"` | Restricted retrieval | Screened where available | No decisive result |
| 71 | GitHub | `site:github.com "A064591" OR "A257996" -iwasborninbali` | NR | Screened | No verified independent exact result |
| 72 | Zenodo | `site:zenodo.org "nonunitary perfect" OR "A064591"` | NR | Screened | No verified independent exact result |
| 73 | Recent web | `"nonunitary perfect" after:2024-11-28 -site:oeis.org -Kudriashov -Athanor` | NR | Screened | No exact recent reduction |
| 74 | Recent literature | `odd perfect numbers arxiv 2025 2026 Zelinsky` | NR | Screened; relevant preprint opened | F13 |
| 75 | AI-result collections | `"nonunitary perfect" AI mathematical discoveries conjecture -Kudriashov -Athanor` | NR | Screened | No verified independent exact result |
| 76 | viXra | Kehowski, **Power-spectral Numbers** | 1 paper | Relevant full-text section and page image | F10 |
| 77 | Japanese proceedings | Numerical fingerprint match; searches within proceedings | 1 volume | Relevant sections and tables | F11 |

The log records the substantive search queries and retrieval requests. Duplicate retries and individual page-image retrievals have been consolidated.

## **3. Findings**

### **F1. A064591 — original conjecture and existing knowledge**

Original OEIS statement

****Bibliographic record:**** The On-Line Encyclopedia of Integer Sequences, A064591, **Nonunitary perfect numbers**.

****URL:**** [https://oeis.org/A064591](https://oeis.org/A064591)

****Location:**** COMMENTS, contribution of Michel Lagneau dated 21 January 2015.

****Quotation, relevant portion:****

> then n is in the sequence iff 2*s0-s1 = 1.

The entry also records the Ligh–Wall construction and their finite computational verification. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

****Found through:**** Rows 1–6, 22.

****Status:**** `read in full text` — indexed representation of the entry. Direct retrieval returned HTTP 403.

****Relationship to claim:**** Related only; this is the conjecture being analyzed, not its reduction.

****First public date:**** 21 January 2015 for the relevant contribution, according to its OEIS attribution.

****Assessment:**** The accessible entry text does not contain the proposed characterization of the reciprocal equation as four times an arbitrary perfect number, nor the equivalence to the two open conjectures.

The revision history and pending draft could not be verified.

### **F2. Ligh and Wall — foundational theorem and conjecture**

Established theorem

****Bibliographic record:**** S. Ligh and C. R. Wall. “Functions of Non-Unitary Divisors.” **The Fibonacci Quarterly**, ****25****(4), 333–338, November 1987.

****Full text:**** Available through the journal's scanned archive. ![](https://www.google.com/s2/favicons?domain=https://www.fq.math.ca&sz=32)fq.math.ca+1

****Location:**** Page 334, Theorem 1 and Conjecture 1.

****Quotation, Conjecture 1:****

> An integer is non-unitary perfect if and only if it is 4 times an even perfect number.

Theorem 1 establishes the forward construction:

$$
2^p-1\text{ prime}
\Longrightarrow
\sigma^\#\!\left(2^{p+1}(2^p-1)\right)
=2^{p+1}(2^p-1).
$$

The paper also reports computational verification below $10^6$.

****Found through:**** Rows 24–28, 43, 47.

****Status:**** `read in full text` — including the original scanned pages.

****Relationship to claim:**** Related only as a statement of the complete result, but directly establishes one inclusion used in part (b).

****First public date:**** November 1987. The earlier manuscript submission date is not evidence of earlier public availability.

****Historical significance:**** This is the earliest verified source found for the precise conjecture that all nonunitary perfect numbers are four times ****even**** perfect numbers.

The restriction to even perfect numbers is explicit and must not be dropped.

The paper's references were inspected. No earlier explicit treatment of Lagneau's reciprocal condition was identified. ![](https://www.google.com/s2/favicons?domain=https://www.fq.math.ca&sz=32)fq.math.ca

### **F3. Hagis — odd nonunitary perfect numbers**

****Bibliographic record:**** Peter Hagis, Jr. “Odd Nonunitary Perfect Numbers.” **The Fibonacci Quarterly**, ****28****(1), 11–15, February 1990.

****URL:**** [https://www.fq.math.ca/Scanned/28-1/hagis.pdf](https://www.fq.math.ca/Scanned/28-1/hagis.pdf)

****Location:**** Theorem 1, Corollary 1, equation (3), Proposition 2.

****Quotation:****

> If n is an odd nonunitary perfect number [...] then n = M².

Hagis establishes structural restrictions on hypothetical odd nonunitary perfect numbers and reports that none exist below $10^{15}$. ![](https://www.google.com/s2/favicons?domain=https://www.fq.math.ca&sz=32)fq.math.ca+1

Of particular relevance is the normalized reciprocal equation, numbered (3) in the paper:

$$
1=
\prod_i(1+p_i^{-1}+\cdots+p_i^{-e_i})
-
\prod_i(1+p_i^{-e_i}).
$$

****Found through:**** Rows 24–28, 47.

****Status:**** `read in full text`.

****Relationship to claim:**** Related only.

****First public date:**** February 1990.

****Definition comparison:**** Hagis uses the difference between the reciprocal sums of all divisors and unitary divisors. Lagneau uses a weighted difference determined by divisor parity. These are not the same arithmetic function.

Consequently, the presence of a reciprocal equation in Hagis's paper does not constitute prior publication of part (a).

The reference list cites Ligh–Wall and a paper of K. K. Norton concerning ordinary odd perfect numbers. ![](https://www.google.com/s2/favicons?domain=https://www.fq.math.ca&sz=32)fq.math.ca

### **F4. A257996 — Lagneau repeats the condition in another OEIS entry**

Important OEIS overlap

****Bibliographic record:**** Michel Lagneau. OEIS A257996, 16 May 2015.

****URL:**** [https://oeis.org/A257996](https://oeis.org/A257996)

****Location:**** COMMENTS, Example 1, within the generalized family of equations involving $as_0+bs_1=c$.

****Quotation:****

> with (a, b, c) = (2, -1, 1) we find the sequence A064591

The entry explicitly identifies the resulting numbers with nonunitary perfect numbers. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

****Found through:**** Rows 7, 11, 15, 20, 50, 52.

****Status:**** `read in full text`.

****Relationship to claim:**** Related only; repeats the original conjecture rather than proving the proposed characterization.

****First public date:**** 16 May 2015, according to the entry attribution.

****Assessment:**** This is an important secondary location for the proposed clarification.

Unlike A064591, the relevant example is expressed as an unqualified identification. The distinction between an experimentally matching sequence and an established equality of sets is not made explicit.

The complete reduction in the claim sheet was not found there.

### **F5. A139256 — reciprocal sums of even divisors, before the conjecture**

Pre-2015 precursor

****Bibliographic record:**** OEIS A139256, twice the even perfect numbers. Contribution by Michel Lagneau, 17 July 2013.

****URL:**** [https://oeis.org/A139256](https://oeis.org/A139256)

****Location:**** COMMENTS, Lagneau's dated proof.

****Quotation:****

> The sum of reciprocals of even divisors of a(n) equals 1.

Lagneau proves this using the geometric series associated with the factorization

$$
n=2^m(2^m-1),
$$

where $2^m-1$ is a Mersenne prime. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS

****Found through:**** Rows 13–16, 20, 54–55.

****Status:**** `read in full text`.

****Relationship to claim:**** A weaker statement.

****First public date:**** 17 July 2013 for the relevant proof.

****Mathematical comparison:**** In the notation of the submitted claim, Lagneau established

$$
P\text{ even perfect}
\Longrightarrow s_0(2P)=1.
$$

Since, for even $n$,

$$
2s_0(n)-s_1(n)=s_0(n/2),
$$

his result immediately gives

$$
P\text{ even perfect}
\Longrightarrow
2s_0(4P)-s_1(4P)=1.
$$

The converse, hypothetical odd perfect numbers, and the equivalence of conjectures are not explicitly treated in the contribution.

****Priority significance:**** The author of the 2015 conjecture had already published a closely related reciprocal-divisor result in 2013. This should be acknowledged in the lab's write-up.

### **F6. A224907 and A225241 — the abundant/deficient classification**

****Bibliographic records:****

- Michel Lagneau. OEIS A224907, 25 July 2013.
- Michel Lagneau. OEIS A225241, 25 July 2013.

****URLs:**** [A224907](https://oeis.org/A224907) and [A225241](https://oeis.org/A225241).

****Location:**** Sequence definitions and FORMULA sections.

****Quotations:****

> a(n) = 2*A005101(n).

and

> a(n) = 2*A005100(n)

A005101 denotes abundant numbers and A005100 denotes deficient numbers. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

****Found through:**** Rows 13–15, 20, 53–55.

****Status:**** `read in full text`.

****Relationship to claim:**** Related results that, taken together, imply the required reciprocal classification after an elementary change of variable.

****First public date:**** Both entries are attributed to 25 July 2013. The exact dates on which their current formula lines first appeared were not verified.

A225241 records a definition correction dated 10 January 2024.

****Assessment:**** For positive integers $m$, the two formulas express the classifications

$$
s_0(2m)>1
\iff \sigma(m)>2m,
$$

and

$$
s_0(2m)<1
\iff \sigma(m)<2m.
$$

By excluding both strict inequalities,

$$
s_0(2m)=1
\iff \sigma(m)=2m.
$$

This covers the equality case irrespective of the parity of $m$.

Thus a substantial part of the mathematical content of claim (a) is implicit in these existing OEIS entries.

I did not find an explicit application of that classification to Lagneau's 2015 conjecture.

### **F7. A224832 and A325637 — a broader reciprocal-divisor classification**

****Bibliographic records:****

- OEIS A224832, numbers with integral even-divisor reciprocal sum.
- OEIS A325637, multiply-perfect numbers with even abundancy index.
- Relevant formula attributed to Amiram Eldar, 26 June 2024.

****Locations:**** A224832, COMMENTS and FORMULA; A325637, definition/comments.

****Quotations from indexed text:****

> a(n) = 2*A325637(n).

and

> Multiply-perfect numbers [...] with an even abundancy index sigma(k)/k.

![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)OEIS+1

****Found through:**** Rows 13–15, 21, 23, 55.

****Status:**** `not opened` — direct retrieval was blocked. The quoted formulas were visible in indexed excerpts, but this finding is not being counted as full-text verification.

****Relationship to claim:**** Related only as presently verified; potentially a broader known classification of the intermediate reciprocal-divisor condition.

****First public date:**** 26 June 2024 for the identified formula.

The mathematical identity underlying these entries is

$$
s_0(2m)=\frac{\sigma(m)}{2m}.
$$

The condition that this expression equal the integer $1$ singles out ordinary perfect numbers.

This is strong evidence that the elementary transformation required for part (a) belongs to an already recognized family of reciprocal-divisor results.

It is not evidence of an earlier explicit treatment of part (b).

### **F8. MathOverflow — partial progress on the Ligh–Wall conjecture**

****Bibliographic record:**** MathOverflow, question 306760, “Are all nonunitary perfect numbers in the form 4k where k is an even perfect number”, posted 24 July 2018. Answer by user JoshuaZ, 4 February 2024; edited 5 February 2024.

****URL:**** [MathOverflow question and answer 463487](https://mathoverflow.net/questions/306760/are-all-nonunitary-perfect-numbers-in-the-form-4k-where-k-is-an-even-perfect-num/463487)

****Location:**** Sole answer, opening paragraph and displayed equations (1)–(5).

****Quotation:****

> Not a complete answer, but here is a proof

The answer addresses numbers of the form $2^kp^a$, with $p$ an odd prime. ![](https://www.google.com/s2/favicons?domain=https://mathoverflow.net&sz=32)MathOverflow

****Found through:**** Rows 24–26, 43, 64–65.

****Status:**** `read in full text`.

****Relationship to claim:**** Related only; partial progress on one of the conjectures entering part (b).

****First public date:**** 4 February 2024 for the answer.

****Discrepancies:**** The displayed proof contains algebraic errors or typographical mistakes.

For example, its expression for the ordinary prime-power divisor sum uses $p^e-1$ in a place requiring $p^{e+1}-1$. Its final displayed equation is also inconsistent with the stated solution.

These defects should be noted if citing the answer as a proof.

Nevertheless, the conclusion for the specified family is correct and can be verified independently by the standard divisor-sum formula.

The answer does not address Lagneau's reciprocal condition or its connection with ordinary odd perfect numbers.

### **F9. Sellers and Sastry — subsequent nonunitary-divisor literature**

****Bibliographic record:**** James A. Sellers. “A Note on Infinitely Many Odd Nonunitary Abundant Numbers.”

The accessible manuscript is dated 16 July 1997. ![](https://www.google.com/s2/favicons?domain=https://www.d.umn.edu&sz=32)University of Minnesota Duluth+1

****Location:**** Main result and references.

****Relevant quotation, from the title:****

> Infinitely Many Odd Nonunitary Abundant Numbers

****Found through:**** Rows 44–46.

****Status:**** `read in full text` for the relevant result.

****Relationship to claim:**** Related only.

****First public date:**** Not established precisely; manuscript dated 16 July 1997.

The subject is the existence of odd integers satisfying a strict abundance inequality for the nonunitary divisor sum, rather than equality.

The paper also led to a reference to work by Sastry in **Mathematics and Computer Education**, volume 31 (1997), pages 70–82.

****Sastry work status:**** `known from a citation`.

The complete title, primary full text and exact publication date were not independently verified. I therefore do not assign it an unverified identifier or use it as evidence of priority.

****Assessment:**** The existence of infinitely many odd nonunitary abundant numbers does not imply the existence of odd nonunitary perfect numbers.

No contradiction to the claim sheet follows.

### **F10. Kehowski — A064591 under power-spectral terminology**

****Bibliographic record:**** Walter A. Kehowski. “Power-spectral Numbers.” Preprint, 2024, viXra:2409.0031v1.

****URL:**** [https://vixra.org/pdf/2409.0031v1.pdf](https://vixra.org/pdf/2409.0031v1.pdf)

****Location:**** Page 8, Table 2 and paragraph immediately preceding the proof of Theorem 4.4.

****Quotation:****

> The sequence
$\{2^{p+1}M_p\}$ is A064591.

Here $M_p=2^p-1$ denotes a Mersenne prime.

****F10 — continued.****

****Found through:**** A-number citation and numerical fingerprint searches.

****Status:**** `read in full text` for the relevant theorem and statement.

****Relationship to claim:**** Related only.

****First public date:**** 2024; exact repository posting date not verified.

Kehowski studies spectral bases arising from decompositions of residue-class rings. The identification with A064591 is unqualified, but the surrounding theorem establishes spectral properties of the Mersenne-prime construction, not the completeness of that construction among nonunitary perfect numbers. It therefore does not establish the Ligh–Wall conjecture or address Lagneau's reciprocal condition.

### **F11. Iitaka — numerical fingerprints in Japanese mathematical literature**

****Bibliographic record:**** Shigeru Iitaka (飯高茂), 「オイラー完全数の新しい展開」 (**New Developments in Euler Perfect Numbers**). Proceedings of the 2016 Algebra Mini-Symposium in Kurashiki, January 2017, pp. 1–33.

****URL:**** [Symposium proceedings (PDF)](https://www.tsuyama-ct.ac.jp/matsuda/AlgeGeo/algebraic_geometry_2016.pdf).

****Location:**** Sections 6.2 and 14.1, Tables 6 and 14.

****Quotation, translated:****

> These are four times Euclid's perfect numbers.

****Found through:**** Numerical fingerprint searches.

****Status:**** `read in full text` for the relevant sections, using extracted PDF text; page-image retrieval timed out.

****Relationship to claim:**** Related only.

****First public date:**** January 2017; manuscript dated 29 August 2016.

The tables reproduce all six numerical fingerprints. However, the defining equation involves Euler's totient function rather than reciprocal divisor sums. This is an independently studied construction of the same known numerical family, not a proof of Lagneau's characterization.

### **F12. Classical reciprocal characterization of perfect numbers**

****Bibliographic record:**** Eric W. Weisstein, “Perfect Number.” **MathWorld — A Wolfram Web Resource**.

****URL:**** [https://mathworld.wolfram.com/PerfectNumber.html](https://mathworld.wolfram.com/PerfectNumber.html).

****Location:**** Equations (20)–(22).

****Quotation:****

> The sum of reciprocals of all the divisors of a perfect number is 2.

****Found through:**** MathWorld and reciprocal-divisor searches.

****Status:**** `read in full text`.

****Relationship to claim:**** Established result immediately implying part (a) after reindexing divisors.

****First public date:**** Exact date of this exposition not established; the underlying identity is classical.

Indeed, for even $n$,

$$
2s_0(n)-s_1(n)=s_0(n/2).
$$

For $n=4P$, this becomes

$$
2s_0(n)-s_1(n)=\frac{\sigma(P)}{2P}.
$$

Odd integers give a negative value, while integers congruent to $2\bmod4$ give zero. This proves part (a) unconditionally.

### **F13. Recent research on odd perfect numbers**

****Bibliographic record:**** Pascal Ochem and Joshua Zelinsky. “On odd perfect numbers with exactly one even exponent greater than 2.”

****Identifier:**** [arXiv:2607.19746](https://arxiv.org/abs/2607.19746).

****Location:**** Introduction and Theorem 1.

****Found through:**** Recent odd-perfect-number literature searches.

****Status:**** `read in full text` for the relevant theorem.

****Relationship to claim:**** Related only.

****First public date:**** 22 July 2026.

The paper establishes restrictions on hypothetical odd perfect numbers with a particular exponent pattern. It does not settle their existence or address either named conjecture concerning nonunitary perfect numbers.

## **Answers**

### **Q1. Is the statement, or a stronger one, already established?**

****Answer:**** No explicit earlier statement of the complete reduction was located. Part (a) is an elementary consequence of the classical reciprocal-divisor identity and is substantially anticipated by Lagneau's 2013 OEIS contributions.

Part (b) is independently verified as follows. If $P$ is odd and perfect, it cannot be squarefree, and consequently

$$
\sigma^*(P)<\sigma(P)=2P.
$$

By multiplicativity,

$$
\begin{aligned}
\sigma(4P)-\sigma^*(4P)
&=14P-5\sigma^*(P)\\
&>4P.
\end{aligned}
$$

Thus four times an odd perfect number cannot be nonunitary perfect.

Combined with Ligh and Wall's theorem that four times every even perfect number is nonunitary perfect, this proves the proposed equivalence of conjectures.

****Confidence:**** High in mathematical validity; medium in bibliographic priority.

****Findings:**** F2, F3, F5–F7, F12.

### **Q2. Is it already in the OEIS?**

****Answer:**** Partly, but not explicitly in the complete proposed form.

| Entry | Relevant existing content |
| --- | --- |
| A064591 | Original conjecture |
| A257996 | Repetition of the reciprocal characterization, without explicit conjectural qualification |
| A139256 | Reciprocal-divisor property proved by Lagneau in 2013 |
| A224907 | Abundant-number analogue |
| A225241 | Deficient-number analogue |
| A224832 | Broader integral reciprocal-sum classification |
| A325637 | Related multiply-perfect-number classification |

The abundant and deficient classifications together imply the intermediate equality characterization required for part (a).

Neither the explicit reduction nor its application to the two open conjectures was located.

Pending drafts and complete revision histories remain unverified.

****Confidence:**** Medium.

****Findings:**** F1, F4–F7.

### **Q3. Is it contradicted anywhere?**

****Answer:**** No verified contradiction or counterexample was found.

All six numerical fingerprints agree with the characterization. Both parts of the claim admit unconditional elementary proofs.

Kehowski's unqualified identification of A064591 with the Mersenne-prime family should not be mistaken for a proof of the Ligh–Wall conjecture. The MathOverflow partial proof also contains algebraic errors, but its restricted conclusion is consistent with the submitted claim.

****Confidence:**** High concerning mathematical validity; medium concerning completeness of the literature search.

****Findings:**** F2, F3, F8, F10–F12.

### **Q4. Is the object known under another name or in another field?**

****Answer:**** Yes. Relevant alternative formulations and settings include:

- Four times the Euclid–Euler perfect numbers.
- Integral reciprocal sums over even divisors.
- Abundancy-index classifications.
- Power-spectral numbers in residue-class rings.
- Shifted Euler phi-perfect numbers in Japanese mathematical literature.

The latter two settings reproduce the known Mersenne-prime family, but their defining equations differ.

Repeating the priority and contradiction searches in these vocabularies revealed no explicit earlier statement of the proposed equivalence.

****Confidence:**** Medium.

****Findings:**** F5–F7, F10–F12.

### **Q5. Is someone working on it now?**

****Answer:**** Research on ordinary odd perfect numbers remains active. A recent arXiv preprint addresses a restricted exponent pattern.

The February 2024 MathOverflow contribution concerns the Ligh–Wall conjecture directly, although it falls outside the requested 24-month interval.

No verified independent work within the last 24 months explicitly addressing Lagneau's reciprocal characterization or its reduction to the two open problems was located.

****Confidence:**** Medium to low regarding current activity on the exact claim; high regarding continuing research on odd perfect numbers.

****Findings:**** F8, F10, F13.

## **Verdict**

**`follows`**

The proposed result follows from the classical reciprocal characterization of perfect numbers, elementary divisor reindexing, Ligh and Wall's Theorem 1 (1987), and multiplicativity of the ordinary and unitary divisor-sum functions. Lagneau's own 2013 OEIS contributions substantially anticipate part (a). Nevertheless, no earlier explicit statement of the complete reduction in part (b) was located. The proposed OEIS link would therefore supply a useful mathematical clarification, rather than a fundamentally new arithmetic theorem. The write-up should acknowledge these precursors and avoid an unconditional claim of bibliographic priority. Lagneau's conjecture remains open.

## **Not covered**

The following limitations prevent this report from constituting an exhaustive priority clearance.

| Source or requirement | Limitation |
| --- | --- |
| OEIS live entry | Direct retrieval blocked; indexed text substituted. |
| OEIS revision history | Complete historical revisions unavailable. |
| Pending OEIS drafts | Not accessible. |
| OEIS cross-references | Not every contextual cross-reference exhaustively inspected. |
| Native OEIS numerical search | Indexed fingerprint searches substituted in part. |
| zbMATH Open | Native retrieval blocked; indexed searches attempted. |
| Google Scholar | Native retrieval blocked. |
| OpenAlex and Crossref | Direct API retrieval unsuccessful. |
| Semantic Scholar | Complete citation graphs unavailable. |
| Citation chasing | Exhaustion to a round yielding no additional works was not achieved. |
| Sastry's 1997 work | Known from a citation; primary text not retrieved. |
| Historical theses | Not comprehensively examined. |
| SeqFan | Indexed searches only; no exhaustive archive scan. |
| Erdős Problems | Restricted retrieval. |
| GitHub and Zenodo | Public indexed searches, not exhaustive repository-content searches. |
| Field-specific databases | No comprehensive survey of multiperfect-number databases. |
| AI-generated mathematics | No exhaustive survey of agent-result repositories or formal proof libraries. |
| Conference material | Unpublished talks and seminar notes not comprehensively searched. |
| Languages | English searched extensively; French, German and Russian selectively; Japanese material reached through fingerprints. Other languages not systematically searched. |
| Search counts | Exact database hit totals and screened-record counts unavailable for many queries. |

No correspondence, registration, login, posting, or modification of external records was performed. No Athanor Lab or Aleksei Kudriashov material was counted as independent prior art.

****End of report.****
