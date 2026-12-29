---
title: Precision nutrition takes five gates to land
date: 2026-07-18
summary: "A digital formulation system going live is not the same as precision nutrition landing. Ingredients, requirements, formulation, validation and scale-up have to work as one chain before a formula becomes something you can actually run."
lang: en
topic: "precision-nutrition"
topicLabel: Precision nutrition
tags:
  - Precision nutrition
  - Digital formulation
  - Industrial implementation
  - Ingredient evaluation
tldr: "A digital formulation system going live is not the same as precision nutrition landing. Ingredients, requirements, formulation, validation and scale-up have to work as one chain before a formula becomes something you can actually run. What digitalisation buys here is speed, not correctness; if the first three gates are not solid, the system simply makes your mistakes travel faster."
keyPoints:
  - "The first job of ingredient data is to make ingredients comparable. Near-infrared spectroscopy solves frequency and the laboratory solves anchoring; neither replaces the other. The real output is a coefficient of variation for every ingredient type."
  - "Requirements must come from a model, not from an empirical factor. The value of a model is not that it beats a person but that it knows when it may be wrong; every requirement parameter carries an applicable range and an uncertainty interval."
  - "In formulation, constraints matter more than the objective function. Nutritional, safety, physical and cost constraints all have to be set, and the rule is to satisfy the hard constraints first and then find the cheap solution among the feasible ones."
  - Validation needs two tracks. The trial track rules out what we assumed worked; the production track exposes what worked in the laboratory but not on a farm. Only when both point the same way is it safe to roll out.
  - "At scale-up you watch repeatability, not optimality. Batch consistency, pelleting parameters, mixing uniformity, storage conditions and barn temperature all make the same formula behave differently in different places."
faq:
  - q: The formulation system is live. Does that mean precision nutrition has landed?
    a: "No. The system only makes computing faster. Landing requires five things to hold in turn: ingredient data, nutrition requirement, formulation, validation and scale-up. If any link in the middle is empty, the work before it gets discounted on the farm."
  - q: Why say that digitalisation solves speed rather than correctness?
    a: "The system can give you a formula in five minutes, but it cannot tell you whether the ingredient values are right, whether the requirement model fits the current herd, or whether the constraints are set correctly. Any misjudgement in the first three gates is faithfully amplified; the system just makes the error travel faster."
  - q: "How should near-infrared and laboratory analysis divide the work?"
    a: "Near-infrared handles frequency, testing every day and covering every batch that arrives. The laboratory handles anchoring, periodically calibrating the near-infrared result back to the true assay value. With only near-infrared, the system drifts quietly at some point; with only the laboratory, the system degrades into manual work."
  - q: Why satisfy hard constraints before chasing the cheapest solution?
    a: "Optimising cost alone returns a solution that is barely compliant on nutrition, impossible to manufacture physically, or heavily dependent on one cheap ingredient. That solution looks fine on the computer and becomes a batch problem at the feed mill. A little more expensive is better than unstable."
---

The easiest thing to misunderstand about the digital nutrition system I have been helping to build is this: once the system is live, it looks as though precision nutrition has landed.

It has not. The system simply makes the act of calculating faster. Precision nutrition requires five things to hold in sequence — ingredient data, nutrient requirements, formulation, validation and scale-up. If any link in that chain is empty, all the effort upstream is discounted on the farm.

Let me take the five gates one at a time, because most of the trouble I have seen was not a technical failure. It was a gate that got skipped.

## Gate one: ingredient data — make ingredients comparable

The most common mistake in a formulation discussion is to go straight to "what does corn cost, what does soybean meal cost", skipping over the prior question: what is this batch of corn actually worth nutritionally?

The problem with ingredient values is rarely that they are unknown. It is that they are known but imprecise. Take samples from the same batch of corn at different times and the protein, fibre and moisture all move. That movement is large enough to change the optimal solution. Run a formulation on last quarter's assay sheet and the model is solving a question that has already changed.

So the first gate has a deliberately plain objective: **make ingredients comparable to each other**.

We combine rapid near-infrared screening with periodic laboratory checks. Near-infrared solves frequency — every batch on arrival can be scanned. The laboratory solves anchoring — regular re-calibration keeps the near-infrared readings tied to real assay values. Neither substitutes for the other. With near-infrared alone, the system drifts quietly at some point; with the laboratory alone, you are back to a manual process.

The real output of this gate is not an assay sheet. It is **a coefficient of variation attached to every ingredient type**. Once you have that number, every later cost optimisation has an honest boundary.

## Gate two: requirements — needs come from models, not from habit

With ingredient data in place, the next question is how much the animal actually needs.

This step is easily reduced to "a number plus an adjustment factor". Experience is not useless, but it has one fatal property: **it cannot tell you the conditions under which it stops working**.

The same growing pig needs different amounts under different temperatures, ages and health states. A rule of thumb assumes those differences away. When the environment changes, or the breed changes, the rule does not raise an alarm — it simply keeps returning a plausible answer.

The value of a model is not that it is more accurate than a person. It is that **it knows when it may not be accurate**. We require every requirement parameter to carry an applicable range and an uncertainty band, so the formulation side receives not "13.2% crude protein" but "13.2% crude protein under this assumption; under a different assumption this figure moves like so".

Without a band, there is no way to tell whether a given formulation is sitting on the edge of its assumptions.

## Gate three: formulation — constraints matter more than the objective

By this point most people imagine a formulation system as something that takes a list of ingredients and returns the cheapest possible diet.

What actually decides whether a diet can be used is the constraint set, not the objective function.

Constraints fall into at least four groups:

- **Nutritional** — minimum digestible amino acids, energy floors and ceilings;
- **Safety** — maximum inclusion for certain components, prohibited ingredients;
- **Physical** — particle size, fluidity, pelleting performance;
- **Cost** — the price band within which the solution is being sought.

If you minimise cost alone, the solver will hand back a diet that is barely compliant, physically unmakable, or dependent on a single cheap ingredient to the point of fragility. Such a diet looks beautiful on a screen and turns into a batch problem in the plant.

The rule we set for the solver is: **satisfy the hard constraints first, then find the cheap solution inside the feasible set**. We would rather pay a little more than build something that is not stable.

## Gate four: validation — run two tracks

A formula that solves is not yet a formula that works. At this point you have to validate, and I insist on running two tracks at once.

**The trial track**: control group, sample size, observation indices. If you see no difference, then the difference may not exist. This track exists to catch the case where "we thought it worked".

**The production track**: put the diet into a working farm and check it against real intake, growth, diarrhoea and cost data. This track exists to catch the case where "it worked in the laboratory but not on the farm".

Only when both tracks point the same way is it safe to roll out. In my experience the two disagree more often than people assume — environmental differences and differences in starting weight are the usual culprits.

One more thing about validation: **the result is not always positive**. A formulation that shows no difference is itself information. It tells you that either the hypothesis was wrong or the effect was buried in noise. That is far more useful than quietly "keeping it running to see".

## Gate five: scale-up — consistency beats local optimality

Making one point work does not mean you can reproduce it.

What this stage tests is **consistency**: does the formula still hold with a different batch of ingredients, a different season, a different plant, a different crew?

More things affect consistency than people expect — batch stability of raw materials, pelleting parameters, mixing uniformity, storage conditions, barn temperature. All of these make "the same formula" behave differently in different places.

So at the scale-up stage the question is not whether the formula is optimal. It is whether it is repeatable. Repeatability sometimes means giving up a little theoretical optimality to keep the acceptable range of ingredients narrower and the process requirements simpler.

**Prove it at one point, then scale it.** The order cannot be reversed, and the cost of reversing it is the whole system failing together.

## About the word "digital"

Having gone through all five gates, one more thought. The value of digitalisation here is speed, not correctness.

A system can give you a formulation in five minutes, but it cannot tell you whether the ingredient values are right, whether the requirement model fits the current herd, or whether the constraints have been set sensibly. An error in any of the first three gates will be faithfully amplified by the system — it just makes the error travel faster.

That is why I keep saying that the barrier to digital formulation is not technology. It is **how solid the fundamentals of the first three gates are**. Weak ingredient data turns precision nutrition into automated guesswork; a need model without a stated range turns it into codified habit; constraints that nobody thought through turn it into making the impossible merely executable.

It is also why so much of our time goes into ingredient evaluation, sampling capability and data accumulation — work that produces no demo and no applause. It does not look intelligent, but it decides whether the whole structure can stand.

---

*An original essay, written from first-hand experience in ingredient evaluation, formulation and group-level formulation management. No data from any confidential project is included.*