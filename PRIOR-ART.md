

## Search of 15 November 2026 (independent agent, `verification/agent-2026-11-15/REPORT.md`)

Lagneau's conjecture is in A064591 (2015). Ligh and Wall, Functions of non-unitary divisors, Fibonacci Quarterly 25
(1987), prove the forward inclusion and state the converse as Conjecture 1. Hagis, Odd nonunitary perfect numbers,
Fibonacci Quarterly 28 (1990), restricts odd nonunitary perfect numbers. MathOverflow 306760 and Zelinsky's 2024 answer
treat a special case of the Ligh-Wall conjecture. Related entries A048146, A064595, A064599. No earlier statement of
the reduction was found; some history pages were not accessible, so the search is not exhaustive.

## Search of 29 November 2026 (the guide, before submission)

- OEIS: `https://oeis.org/search?q=id:A064591&fmt=text`, revision #68 of 16 Oct 2026: Lagneau's conjecture of
  21 Jan 2015 is still there as a conjecture; the newest lines are Max Alekseyev's a(9) > 10^28 (15 Oct 2026) and the
  confirmation of a(8) (13 Oct 2026); nothing about the reduction.
- MathOverflow 306760 (read through the Stack Exchange API): one answer, Zelinsky's of 4 Feb 2024 on numbers of the form
  2^k p^a; last activity 5 Feb 2024. No statement of the reduction.
- Not searched again: the literature beyond what the search of 15 Nov covers. The search is not exhaustive.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** (a) 2*s0 - s1 = 1 holds exactly for n = 4P with P perfect (even or odd). (b) Hence Lagneau's
conjecture of 21 Jan 2015 is equivalent to the Ligh-Wall conjecture together with the nonexistence of odd perfect
numbers. Fingerprints: 24, 112, 1984, 32512, 134201344, 34359476224. Sentinels (withheld from the agent):
MathOverflow 306760; Ligh and Wall (1987) was given as an anchor.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/`. Its reply stopped in the middle of
its tenth finding and was continued in the same thread on request; `REPORT.md` holds both parts. `IDENTIFIERS.md`:
29 identifiers, 28 resolve (the one that does not is a history page). It found the sentinel (its F8). (2) The guide:
14 queries, `prior-art/2026-11-29-guide/search-log.md`; they list MathOverflow 306760 and Hagis's paper of 1990.

**Findings resolved by the guide** (read in the live entries on 29 Nov 2026):

| Work | Place | What it says | First public |
|---|---|---|---|
| OEIS A139256, comment of Michel Lagneau | comment of Jul 17 2013 | "The sum of reciprocals of even divisors of a(n) equals 1", with proof, for twice the even perfect numbers | 17 Jul 2013 |
| OEIS A224907 and A225241 (Lagneau, 2013) | names and formulas | the sum of the reciprocals of the even divisors of n is > 1 exactly for n = 2*abundant, and between 0 and 1 exactly for n = 2*deficient; so it equals 1 exactly for n = 2*perfect | 2013 |
| OEIS A257996 (Lagneau, May 16 2015) | name | the companion condition 3*s0 - 2*s1 = 1 | 16 May 2015 |
| Left to Solve, problem `oeis-a064591` | the problem page | the conjecture is listed as open, with a Lean statement of the conjecture itself | read 29 Nov 2026 |

Since 2*s0(n) - s1(n) = s0(n/2) for even n, the entries of 2013 give part (a) in one line. Reported by the agent
and not opened by the guide: P. Hagis, Odd nonunitary perfect numbers, Fibonacci Quart. 28 (1990); an answer of
4 Feb 2024 to MathOverflow 306760 (partial progress on Ligh-Wall); Kehowski, viXra:2409.0031; Iitaka (2017).

**Verdict: `follows`** for part (a): an elementary consequence of the classical fact that the reciprocals of the
divisors of a perfect number sum to 2, and already implicit in Lagneau's own entries of 2013. Part (b), the
reduction of the conjecture to the two open problems: `not-found` in the sources and queries listed, as of
29 Nov 2026; it is a short argument, not a deep one.

**What follows.** The link may still be submitted (it tells a reader that the conjecture cannot be settled before
odd perfect numbers are), with Lagneau's 2013 entries credited in the write-up. Low priority.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet not reached; the agent read OEIS entries from indexed
copies; pending drafts of A064591 not examined.
