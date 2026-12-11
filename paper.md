---
title: "A Determinate Order: The Sign Runs of the Keiper-Li Second Differences"
description: "An ontological bridge essay on four papers about the signs of the Keiper-Li second differences: what is unconditional, what holds under the Riemann hypothesis, and what needs an independence hypothesis."
author: "Michaël Perreault"
date: "2026-12-11"
format: "article"
mainfont: "Latin Modern Roman"
mainfontoptions: "SmallCapsFont=Latin Modern Roman Caps"
sansfont: "Latin Modern Sans"
monofont: "Latin Modern Mono"
greekfont: "cmunrm.otf"
greekfontoptions: "BoldFont=cmunbx.otf,ItalicFont=cmunti.otf,BoldItalicFont=cmunbi.otf"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "A Determinate Order: The Sign Runs of the Keiper-Li Second Differences"
---

**Abstract.** This Ontological Bridge Essay reads four papers on one sequence, the second differences $c_n=\lambda_{n+1}-2\lambda_n+\lambda_{n-1}$ of the Keiper-Li coefficients, as one study of how a sequence that looks erratic is in fact fixed down to its longest run. Unconditionally, $c_n$ takes both signs infinitely often and is positive exactly up to $n=117$ [SC26]; assuming the Riemann hypothesis, every run of one sign has length at most $621$ [SR26], then $592$ [TP26], then $590$ [LR26]; and assuming in addition a hypothesis of linear independence on the zero angles, the longest run is exactly $590$ [LR26]. On 20 November 2026 Levent Alpöge released a Lean-verified proof of the Riemann hypothesis [Alp26], with peer review ongoing; with it these upper bounds become unconditional, and only the exact equality needs a further hypothesis. Part A states only these results, each with the hypotheses it uses and the way it was checked; nothing in this essay is itself a proof of the Riemann hypothesis. Part B is a philosophical and physical synthesis that reads the sequence as the interference of the zeros of the zeta function and links it to the Principle of Sufficient Reason as *The God Series* states it; it is argued, not proved, and none of it follows from the theorems.

**Keywords.** Riemann hypothesis, Keiper-Li coefficients, second differences, sign runs, zeros of the zeta function, ontological mathematics.

*Version 1.0.2, 2026-12-11. This text is licensed under CC BY 4.0.*

# Introduction {#sec.intro .unnumbered}

This essay rests on four mathematical papers about the signs of one sequence:

- **[SC26]** *Sign changes of Keiper-Li second differences*,
- **[SR26]** *Sign runs and the density of sign changes of Keiper-Li second differences*,
- **[TP26]** *The longest sign run of Keiper-Li second differences: a torus problem and its dual*, and
- **[LR26]** *The longest sign run of Keiper-Li second differences is exactly 590*.

The four papers form a ladder. The first step stands on no hypothesis at all. The next steps stand on the Riemann hypothesis (RH), together with certified lists of zeros of the zeta function. The top step also needs a hypothesis of linear independence on the angles of those zeros. A reader who wants only the mathematics can stop at the end of Part A, and should know at each rung which hypotheses hold it up.

**A note on the Riemann hypothesis.** The second, third and fourth papers [SR26, TP26, LR26] explicitly assume RH, and this essay reports their results in that form. On 20 November 2026 Levent Alpöge released a proof of the Riemann hypothesis as a Lean library [Alp26]. On 21 November 2026 the Lean FRO and the Mathlib Initiative confirmed that it compiles against Mathlib's own statement of the hypothesis using only the standard axioms `propext`, `Classical.choice` and `Quot.sound` [LeanRH26]. A human-readable exposition and peer review are ongoing. With that proof, the RH-conditional bounds $\le621$, $\le592$ and $\le590$ become unconditional, still using the same certified zero data, and the exact equality $=590$ is left needing only the linear independence hypothesis $\mathrm{LI}_\theta$ defined in Section A.2.

The essay keeps two registers apart. **Part A** states only what the four papers prove, with the hypotheses of each result and the way it was checked. **Part B** is interpretation: it reads the same results through the physics of waves and through the metaphysics of sufficient reason as *The God Series* sets it out. It is offered as synthesis; no sentence in it should be read as a theorem.

# Part A: What Is Strictly Proved (and Under Which Hypotheses) {#sec.partA .unnumbered}

In the four papers, only the results of Section A.1 are free of hypotheses. Every result of Section A.2 is stated there under the Riemann hypothesis, and the sharpest of them assume in addition a linear independence hypothesis, written $\mathrm{LI}_\theta$ below. None of the four papers proves or disproves the Riemann hypothesis, and none of them claims to; the proof noted in the Introduction is separate work by another author. Several results use certified tables of zeros of the zeta function, computed by others and taken as named inputs; this is said again where it applies.

The objects are classical. Let $\rho$ run over the nontrivial zeros of the Riemann zeta function, counted with multiplicity, and let
$$\lambda_n=\sum_\rho\Bigl[1-\Bigl(1-\frac1\rho\Bigr)^{n}\Bigr],\qquad n\ge1,$$
with $\lambda_0=0$, be the Keiper-Li coefficients [Kei92, Li97]. Li's criterion states that RH holds if and only if $\lambda_n\ge0$ for every $n\ge1$. Keiper studied the second differences
$$c_n=\lambda_{n+1}-2\lambda_n+\lambda_{n-1},\qquad n\ge1,$$
and showed that RH implies $|c_n|\le2\lambda_1$ [Kei92]. The four papers ask a narrower question: what is the sign of $c_n$, and how long can it stay the same?

## A.1 The unconditional floor {#sec.A1 .unnumbered}

The first paper proves two facts without any hypothesis [SC26].

1. The sequence $c_n$ is positive for infinitely many $n$ and negative for infinitely many $n$.
2. The values $c_1,\dots,c_{117}$ are all positive and $c_{118}$ is negative. This is a computer-assisted certificate in exact interval arithmetic, and the value of $c_{118}$ agrees with an independent public table of Keiper-Li coefficients.

In particular a conjecture of Xiao, that $c_n>0$ for every $n\ge2$ [Xia20], first fails at $n=118$, which is $n=119$ in Xiao's indexing [SC26].

\begin{figure}[H]
\centering
\includegraphics[width=0.92\linewidth]{figures/fig1_sign_pattern.pdf}
\caption{The values $10^3c_n$ for $1\le n\le600$, positive in blue and negative in orange. The curve is an illustration computed from the first $2000$ zeros with a constant tail, not a certificate; the certified statement is $c_1,\dots,c_{117}>0>c_{118}$ [SC26].}
\end{figure}

The figure shows why the question of runs is natural. After the long positive stretch up to $n=117$, the sequence swings between the two signs with runs of a few dozen indices, and the swings follow a slow carrier wave. The first $600$ values hold no run near the length that Part A.2 bounds. The longest runs are rare events far out in the sequence, which is why they are studied through a model on a torus and not by listing values.

## A.2 The conditional ladder {#sec.A2 .unnumbered}

**The zero formula.** Assume RH and write the zeros in the upper half plane as $\tfrac12+i\gamma_k$ with $0<\gamma_1\le\gamma_2\le\dots$, so that $\gamma_1\approx14.1347$. Then $1-1/\rho$ lies on the unit circle, and a short computation turns the definition of $c_n$ into a sum of cosines:
$$c_n=\sum_{k\ge1}a_k\cos(n\theta_k),\qquad \theta_k=2\arctan\frac{1}{2\gamma_k},\qquad a_k=\frac{2}{\tfrac14+\gamma_k^2},$$
with each zero counted with its multiplicity. The amplitudes are positive and their sum is the constant $\sum_k a_k=2+\gamma_E-\log4\pi\approx0.0461914$, where $\gamma_E$ is Euler's constant. The angles are small, $\theta_1\approx0.070718$, and decrease like $1/\gamma_k$. The first cosine alone would change sign at a rate $\theta_1/\pi\approx0.0225$ per index, about once every $44$ indices, which matches the swings of Figure 1.

**Every run has length at most $621$.** Assuming RH, every window of $622$ consecutive indices contains both a positive and a negative $c_n$, so every run of one sign has length at most $621$ [SR26]. The proof is computer-assisted: it uses RH and a certified list of zeros and nothing else. Its constants are verified in ball arithmetic, and the deduction of the bound is checked in Lean 4. The same paper proves, under RH, that each sign has runs of length at least $312$, occurring with positive lower density.

**Independence, and what it buys.** The sharper statements about how often long runs occur use a hypothesis on the angles. Write $\mathrm{LI}_\theta$ for the statement that $\pi$ and the angles $\theta_k$, counted with multiplicity, are linearly independent over $\mathbb{Q}$, and $\mathrm{LI}_\theta(K)$ for the same statement about the first $K$ angles only. Under RH and $\mathrm{LI}_\theta(700)$, runs of $392$ positive values, and of $392$ negative values, occur with positive lower density; with $\mathrm{LI}_\theta(1400)$, runs of $476$ [SR26]. Under RH and the full $\mathrm{LI}_\theta$, the sign changes of $c_n$ have a density $\delta$, and
$$\frac{\delta}{\theta_1/\pi}\in[0.969481285147,\;0.971027176735],$$
so the sequence changes sign slightly less often than its first cosine alone [SR26].

**The torus problem.** The third paper replaces the phases $n\theta_k$ by free phases $x_k$ and studies the torus sum
$$F_x(j)=\sum_{k\ge1}a_k\cos(j\theta_k+x_k),\qquad x=(x_1,x_2,\dots)\in\mathbb{T}^\infty.$$
At $x=0$ the sequence $F_0(j)$ is $c_j$, and moving along the sequence moves the point $x$ by the angles $\theta_k$. The torus value is the longest window of consecutive $j$ on which $F_x$ keeps one sign, over all points $x$. Under RH it bounds every run of $c_n$ from above. The third paper [TP26] proves four things about it.

1. Under RH every run of one sign of $c_n$ has length at most $592$. This bound is certified in ball arithmetic and in exact rational arithmetic. Lean checks an earlier version of the bound, $593$, together with $40$ `native_decide` axioms and two named hypotheses on the zero intervals and the tail; Lean does not check the step from $593$ to $592$.
2. The torus value lies between $589$ and $592$. The upper end uses RH and a certified list of $2000$ zeros; the lower end uses RH and a trusted count of the first $1400$ zeros.
3. Under RH and $\mathrm{LI}_\theta$, the torus value equals the longest run of $c_n$ (proved). The bracket is therefore two-sided for $c_n$ only under that hypothesis.
4. A duality theorem identifies the best certificates of the earlier method with a relaxation of the torus problem, and shows that a finite certificate exists exactly above the torus value. As a consequence, the method of [SR26] cannot give a window of $534$ or more; this exclusion is checked by the Lean kernel.

The same paper shows that under RH, the trusted zero count and $\mathrm{LI}_\theta$ for the zeros up to height $2\cdot10^5$, runs of $589$ values of each sign occur with positive lower density.

**Exactly $590$.** The fourth paper closes the bracket on the torus [LR26]. Write $L^*_{\mathrm{strict}}$ for the longest window on which $F_x$ is strictly positive and $L^*_{\mathrm{closed}}$ for the longest on which it is non-negative, over all $x$. Assuming RH,
$$L^*_{\mathrm{strict}}=L^*_{\mathrm{closed}}=590.$$
The upper bound is a finite dual certificate that excludes every window of length $591$. It conditions on the phases of the first two zeros, uses a Taylor bound over slabs of the first phase, and is checked in exact rational arithmetic. The lower bound is an explicit witness: a point $x$, built from the first $20{,}000$ zeros with an aligned tail, at which $F_x$ stays positive on $590$ consecutive indices, with smallest value at least $7.5362389\cdot10^{-8}$. Both bounds use certified zero data (Platt, Platt and Trudgian, and the LMFDB) as named hypotheses. There is no Lean proof of this paper's result.

The consequence for the sequence itself has two halves, and they must be kept apart. Under RH, every run of one sign of $c_n$ has length at most $590$. Under RH and $\mathrm{LI}_\theta$, the longest run of $c_n$ is exactly $590$.

\begin{figure}[H]
\centering
\includegraphics[width=0.92\linewidth]{figures/fig2_ladder.pdf}
\caption{The ladder of results, as the four papers state it; the proof of RH in [Alp26] discharges the first hypothesis. Each band lists what holds under the hypotheses named in its heading, and the arrow on the right points toward more assumptions. Citations in brackets give the paper that proves each statement.}
\end{figure}

Read from the bottom, the figure is a statement of cost. The lowest band costs nothing and says little about runs: only that the sign changes infinitely often, and where it first changes. The middle band costs the Riemann hypothesis and certified zero data, and buys a sharp upper bound, which descends from $621$ to $590$ as the method improves. With [Alp26] the first of these two costs is paid, and the certified data remain. The top band costs a further hypothesis of independence, and buys equality: the bound $590$ is then attained. No statement moves down a band in this essay.

## A.3 What is not claimed {#sec.A3 .unnumbered}

This essay does not prove the Riemann hypothesis, and none of the four papers does. The proof noted in the Introduction is Alpöge's [Alp26]; this essay relies on the public announcements and has not checked it independently. As the four papers are written, every bound on the length of a run is conditional on RH, so the ladder above the floor stands on that proof together with the certified data.

The statement that the longest run of $c_n$ is exactly $590$ is not proved under RH alone. It needs $\mathrm{LI}_\theta$, a hypothesis that is widely believed and unproved. Under RH alone, what is proved is the upper bound $590$ for $c_n$ and the exact value $590$ for the torus.

The certified zero data enter as named hypotheses, and the formal checks are partial: Lean checks the deduction of the bound $621$, the bound $593$ (with $40$ `native_decide` axioms), and the exclusion at $534$, and nothing in [LR26]. The figure of $c_n$ in Section A.1 is an illustration from truncated data, not a proof.

Finally, nothing in Part B adds to these statements. The interpretation that follows is a reading of the results, and the results do not depend on it.

# Part B: Ontological and Physical Interpretation {#sec.partB .unnumbered}

*Everything below is synthesis. It is argued, not proved.*

## B.1 Physics: a sequence made of waves {#sec.B1 .unnumbered}

Under RH, the zero formula of Section A.2 says that $c_n$ is a sum of cosines, one for each zero of the zeta function, each with its own angle $\theta_k$ and its own weight $a_k$. In the language of waves, $c_n$ is a sampled interference pattern: a superposition of infinitely many pure tones, all starting in phase at $n=0$, sampled at the integers. The first tone is the loudest. Its weight $a_1\approx0.01$ is about a fifth of the total $\sum_k a_k\approx0.046$, and it sets the carrier visible in Figure 1. The other tones are quieter and slower, and their sum decides, at each index, whether the carrier's sign survives.

In this reading, a sign run is a stretch of constructive interference. For $c_n$ to stay positive for $590$ indices, the pattern must hold the first tone's sign through about thirteen of its half periods, so the remaining tones must arrange themselves to cancel the first tone's negative swings, again and again, for that whole stretch. That they can do so at all, and that they cannot do so for $591$ indices, is a statement about how the weights of the zeros are distributed.

\begin{figure}[H]
\centering
\includegraphics[width=0.74\linewidth]{figures/fig3_torus_projection.pdf}
\caption{The torus picture. A point $x$ of the torus $\mathbb{T}^\infty$ fixes one phase for each zero; at each step every phase turns by its own angle $\theta_k$. The weighted sum of the cosines gives a sign at each step, and the sequence of signs is a projection of the motion on the torus. At $x=0$ it is the sign sequence of $c_j$.}
\end{figure}

The figure shows the change of viewpoint that drives the third and fourth papers [TP26, LR26]. On the left, each zero is a clock hand turning at its own constant rate; on the right, only the sign of their weighted sum is kept. The sequence $c_n$ is one orbit of this motion, the orbit that starts with every hand at zero. The torus problem asks about all starting points at once. Under $\mathrm{LI}_\theta$ the rates have no rational relation to each other or to $\pi$, so the single orbit from zero passes arbitrarily close to every point of the torus, and the longest run along it equals the longest run anywhere. Under RH alone, the orbit is still one of the points, so the torus value is still an upper bound.

A physicist would recognise the situation from quasi-periodic motion: a finite or infinite set of incommensurate frequencies, a phase space that is a torus, and a trajectory that fills it densely. In that setting, the extreme behaviour along one trajectory is set by the geometry of the whole torus. The fourth paper [LR26] computes that geometry for the zeros of the zeta function and finds the number $590$. A separate essay, *Orthogonal Resonance* [OR], examines spectra through the counting of eigenvalues; the present essay keeps to phases and signs.

## B.2 Metaphysics: a determinate order {#sec.B2 .unnumbered}

**The rationalist method.** The God Series argues from the Principle of Sufficient Reason, in Leibniz's form. Its statement is plain: "Nothing exists, or can exist, without a sufficient reason for its existence. For every fact there is a reason why it is so and not otherwise. Nothing comes about arbitrarily." [GS, Book 3]. The steps below set out how this essay reads the four papers in that light. Each step says whether it restates the God Series or gives this essay's own reading.

**Step 1: randomness explains nothing (the God Series).** The God Series sets the principle against chance. It speaks of "Leibniz's principle of sufficient reason, which is the opposite of randomness." It adds: "Like God, randomness explains nothing." [GS, Book 8]. It holds: "Although scientific causality is consistent with the principle of sufficient reason, scientific randomness is not." It also holds: "It's certainly the case that the principle of sufficient reason does not play dice." [GS, Book 9]. It concludes: "To sum up, reality is based on the principle of sufficient reason. The foundations of existence are wholly rational" [GS, Book 9]. It also gives an argument from the absence of limits: "If it were somehow true that something could come from nothing then there would be no sufficient reason to prevent it happening all the time." [GS, Book 3].

**Step 2: a sequence that looks random and is not (this essay's reading).** The sequence $c_n$ is a natural test case for this claim. Its signs look erratic: after $117$ positive values they alternate in runs of irregular length, with no visible rule. A statistician given only the signs might model them as noise. The four papers show that this would be a mistake of kind. Under RH, every run is bounded by $590$, and under RH and $\mathrm{LI}_\theta$ the bound is reached. In this essay's reading, the longest run is the sequence's sufficient reason made visible: the signs are what they are, and not otherwise, because the zeros are where they are. The apparent irregularity is the trace of an order too fine to read off the signs alone. The same reading has a limit, which Step 5 states: the order is fixed by the zeros, and where the zeros lie was for a long time the open problem.

**Step 3: mathematics as the ground of order (the God Series).** The God Series holds that order and mathematics are the same thing seen twice: "Without mathematics, there could be no order and organisation in the cosmos. In the absence of mathematics, there would be nothing but randomness and chaos. There would be no patterns, no laws, no relationships between things." [GS, Book 2]. It gives the primes a central place in that order: "Why are prime numbers so important? They are to natural numbers what atoms are to molecules in chemistry: the essential building blocks." [GS, Book 8]. The zeros of the zeta function encode the primes through the explicit formula, so the angles $\theta_k$ are, in a precise sense, a transform of the distribution of the primes. In this essay's reading, the sign pattern of $c_n$ is a pattern of the primes, seen through that transform.

**Step 4: the frequency domain behind the sequence (the God Series, then this essay's reading).** The God Series holds that numbers have an ontological reading as frequencies: "Ontologically, numbers are frequencies of energy waves (sines and cosines)." [GS, Book 4]. It holds that reality has two domains linked by a transform: "There are two domains: one of being and one of becoming, just as Plato always asserted." In them, "each domain is the mathematical transform of the other. Local features in one domain are global in the other." [GS, Book 6]. It holds that "The frequency domain is outside space and time, while the space and time domains are, by definition, inside space and time." [GS, Book 6], and that "The *same* information can be presented in two different domains: the spacetime domain and the frequency domain. The frequency domain is the more fundamental." [GS, Book 10]. Its account of the Fourier transform is the one used in Part B.1: "A Fourier transform is about converting any simple or complex pattern into the simple basis waves of which it is composed." [GS, Book 7]. It locates the source of those waves in Euler's formula: "By introducing the imaginary number to the exponential function, exponential growth is tamed and converted into an eternal circle." [GS, Book 14].

This essay reads the zero formula through these passages. The index $n$ plays the part of the domain of becoming: it is a sequence, read one step at a time, in which runs begin and end. The zeros play the part of the frequency domain: a fixed list of angles and weights, given all at once, from which every value of the sequence follows. A local feature of the sequence, such as a run of $590$ signs, is in this reading a global feature of the frequency list, a fact about how all the weights balance together. The torus of Figure 3 makes the dictionary exact for the mathematics: each zero is a circle, the eternal circle of the Book 14 passage, and the sequence is a shadow cast by motion on those circles.

**Step 5: the honest boundary (this essay's reading).** The God Series holds that the final answer, for rational people, is "a system of inevitable logic, lacking any capriciousness, randomness or contrivedness." [GS, Book 1]. The four papers come close to that ideal for one small question, and Part A shows exactly where they stop. The ladder is inevitable logic only above the hypotheses that hold it up. For a long time the first of them was the Riemann hypothesis itself, so the bound $590$ for $c_n$ was a conditional fact. Alpöge's Lean proof [Alp26], with peer review ongoing, removes that condition: what had been assumed is now derived, step by step, which is the rationalist ideal of deduction in a small instance. The equality still needs $\mathrm{LI}_\theta$. In this essay's reading, the boundary is itself instructive: sufficient reason does not license a claim beyond its proof. A determinate order can be asserted where it has been shown, and has to be marked as conditional where it has not.

**Why the bound is exact.** One feature of the results deserves emphasis because it fits the rationalist reading closely. The duality theorem of [TP26] shows that a finite certificate of exclusion exists exactly above the torus value, and [LR26] produces such a certificate at $591$ and a witness at $590$. The answer is therefore given twice, from two sides, and the two sides meet. In this essay's reading, this is what a sufficient reason looks like in mathematics: a reason why the run can be $590$ and a reason why it cannot be $591$, both finite, both checkable.

**Two projections of one order.** The God Series describes the ground of reality as "an enormous ocean of sine and cosine waves all interacting with each other using mathematical symmetry (including antisymmetry)" [GS, Book 6]. The torus sum is a small, exact instance of such an ocean: infinitely many cosines, each with its own frequency, whose interaction produces both the long positive stretch at the start of the sequence and every later change of sign. The positive and negative runs are, in this essay's reading, two projections of one order, and neither is more fundamental than the other.

**One order, conditionally known.** The four papers pin down how long a run of one sign can be in a sequence built from the zeros of the zeta function. Unconditionally, the sequence changes sign infinitely often and is first negative at $118$. Under the Riemann hypothesis, for which a Lean proof is now announced, no run exceeds $590$, and under independence of the angles the run of $590$ is attained. This essay has read that ladder as an instance of the God Series' claim that order is mathematical and that nothing in it is arbitrary. The reading is offered as synthesis. The mathematics stands without it, and the conditional status of the mathematics stands with it.

# Use of AI {#sec.ai .unnumbered}

Claude (Anthropic) and Gemini (Google) were used in December 2026, under the author's direction, for literature and primary-source search, figures, checks and drafting.

# References {#sec.refs .unnumbered}

[Alp26] L. Alpöge, Lean proof of the Riemann hypothesis, released 20 November 2026, [alpo.ge/remark.pdf](https://alpo.ge/remark.pdf).

[GS] M. Hockney, *The God Series*, 32 vols.: Books 1 (*The God Game*), 2 (*The God Factory*), 3 (*The Last Man Who Knew Everything*), 4 (*Hyperreality*), 6 (*The God Equation*), 7 (*The God Secret*), 8 (*Hyperreason*), 9 (*The Noosphere*), 10 (*The Omega Point*), 14 (*The Mathematical Universe*).

[Kei92] J. B. Keiper, "Power series expansions of Riemann's $\xi$ function", Math. Comp. 58 (1992), 765-773.

[LeanRH26] Lean FRO and Mathlib Initiative, "Lean verification of the Riemann Hypothesis", 21 November 2026, [leanprover-community.github.io](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/).

[Li97] X.-J. Li, "The positivity of a sequence of numbers and the Riemann hypothesis", J. Number Theory 65 (1997), 325-333.

[LR26] M. Perreault, *The longest sign run of Keiper-Li second differences is exactly 590*, v1.0.1, 2026, [doi:10.5281/zenodo.24982612](https://doi.org/10.5281/zenodo.24982612).

[OR] M. Perreault, *Orthogonal Resonance: Discrete Balance and Continuous Confinement*, v1.0.1, 2026, [doi:10.5281/zenodo.25063707](https://doi.org/10.5281/zenodo.25063707).

[SC26] M. Perreault, *Sign changes of Keiper-Li second differences*, v1.0.6, 2026, [doi:10.5281/zenodo.24447746](https://doi.org/10.5281/zenodo.24447746).

[SR26] M. Perreault, *Sign runs and the density of sign changes of Keiper-Li second differences*, v1.2.4, 2026, [doi:10.5281/zenodo.24486137](https://doi.org/10.5281/zenodo.24486137).

[TP26] M. Perreault, *The longest sign run of Keiper-Li second differences: a torus problem and its dual*, v1.3.2, 2026, [doi:10.5281/zenodo.24517615](https://doi.org/10.5281/zenodo.24517615).

[Xia20] H. Xiao, "Recurrence relations of Li coefficients", arXiv:2006.13103 (2020).
