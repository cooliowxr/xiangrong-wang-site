---
title: "Five gates in farm digitalisation, and the test for each"
date: 2026-09-10
summary: "Digital programmes rarely fail on technology. They stall at five gates — data availability, definition parity, field closure, ownership and payback — and each of them needs a test that can actually be falsified."
lang: en
topic: digitalisation
topicLabel: Digitalisation
tags:
  - Digitalisation
  - Farm management
  - Decision criteria
  - Organisational delivery
tldr: "Most digital programmes do not die of technology; they die of a very plain omission, the inability to say why the thing was supposed to be useful at all. Break usefulness into five gates, data availability, definition parity, field closure, ownership and payback, give each a test that can be falsified, and ask them one by one at the start. If three or more cannot be answered, what the programme needs is a more honest definition of its goal, not a better technical solution."
keyPoints:
  - "Data availability asks whether a field is a by-product of the process or whether somebody does a job purely to fill it in. Manual entry costs you latency, a permanently non-zero missing rate, and a definition that quietly drifts."
  - "Definition parity asks whether the same metric means the same thing across plants and months. Where definitions differ, the system's cross-plant comparison means nothing in business terms, even though the report looks highly professional."
  - "Field closure asks whether the people in the barn will change tomorrow's actions because of a number on the screen. Closure only exists if front-line feedback actually flows back into the system; otherwise it breaks by itself within a month."
  - "Ownership asks who maintains the data and who answers for the conclusions the system produces. It is harder to adjust than architecture: joining two data streams needs no signature, but deciding who is accountable touches posts, appraisal and how benefit is shared."
  - "Payback asks whether the benefit lands on the front line rather than staying at department level, as cost per kilogram of gain for a given farm, team or feeder, or weaned pigs per sow per year."
faq:
  - q: What kills digital programmes most often?
    a: "Not technology selection. It is failing to answer the question of why this is supposed to be useful at all. Selecting a platform and building dashboards are easy; turning usefulness into a handful of checkable gates, each with a falsifiable test, is the hard part."
  - q: Why does definition parity matter so much?
    a: "After consolidation and expansion, feed conversion ratio, intake, target-hit rate and mortality can each mean slightly different things in different plants. That is fine inside one plant and fatal across plants: the comparison the system produces carries no business meaning, while the report still looks very professional."
  - q: Why is ownership usually discussed last?
    a: "Because it is not a technical problem. Joining two data streams needs nobody's signature, but saying who is responsible when a data field goes wrong moves posts, appraisal and the distribution of benefit. So it gets skipped in almost every programme and then surfaces all at once, about six months after go-live."
  - q: How should the five gates be used?
    a: "Not as a series of approvals, which only makes the programme slow. Treat them as a question list to run through once at the start. If three or more cannot be answered, the programme now needs a more honest definition of its goal rather than a better technical solution."
---

After driving a digital programme through a full cycle, I am increasingly certain of one thing: **most digital programmes do not die of technology. They die of a much plainer failure — they never manage to answer "on what basis would you say this works?"**

Technology selection, data platforms, dashboards: all of these are comparatively easy. The hard part is taking "useful" apart into a handful of gates you can check one by one, and giving each gate a criterion that can be falsified.

Here are the five gates I actually use to screen work.

## Gate one: data availability

**The test: is the data produced automatically by the process, or typed in by someone?**

This looks elementary, yet it is where the majority of programmes hit their first real wall.

Manually entered data has three unavoidable properties: it lags, it is entered selectively, and the definition drifts. The first two are familiar. The third is the subtler and more damaging one — the same field means something slightly different to different people in different months, but in the database it looks identical every time.

To pass this gate, one question is enough: is this value a by-product of the work, or does someone do extra work purely to fill it in?

The second is not unacceptable. But you should be clear about the price — it is always behind the process, and its missing rate stays high.

## Gate two: definition parity

**The test: does the same metric name mean the same thing across plants and across months?**

In a feed company that has grown by acquisition, inconsistent metric definitions are the norm. Feed conversion, intake, target-hit rate, mortality — each plant may define them slightly differently.

Individually no plant is wrong. The moment you compare them across sites, the trouble starts, and it produces a genuinely bad outcome: **cross-site analysis the business cannot use, presented with a professionalism the business will trust**.

The practical way through is the only way: write the definitions down, reconcile them one by one, and name one owner for each. A metric you cannot write down is usually a metric nobody has yet thought through.

## Gate three: field closure

**The test: has the system's conclusion travelled back to the farm and been verified by the people working there?**

Plenty of systems stop at producing a report. A report does not make decisions; decisions happen in the barn.

To see whether the loop is closed, watch one behaviour: **does a number on the screen change what someone does tomorrow?** If yes, the loop is closed. If no, the system is a screen that people glance at once a day.

One more thing is easily missed: **does feedback from the floor actually return into the system?** If nothing changes after someone raises a problem, then nobody raises a second one, and the loop closes itself within a month.

## Gate four: ownership

**The test: who maintains this data, and who is accountable for the conclusions the system produces?**

This gate gets skipped in almost every programme, and then comes back all at once six months after go-live.

Data goes dirty, definitions drift, models fall out of date. A system nobody is responsible for loses credibility in silence — and the loss produces no clear signal. By the time you notice, nobody trusts it any more.

Worth noting that **ownership is harder to change than architecture**. Linking a data flow technically requires nobody's signature. Defining who answers for it when the data is wrong touches roles, appraisal and incentives.

Which is why this is usually the last gate discussed seriously, and the one that should be discussed first.

## Gate five: payback

**The test: can the benefit be quantified at the level of the floor rather than at departmental level?**

Every programme calculates payback. The calculation is usually arranged so that it stops meaning anything. The familiar formula is system cost divided by avoided feed cost, divided by an allocation coefficient across departmental average output. The only function this serves is to convert an account you cannot state into a number that looks good.

The formula that is actually useful lands on the floor: at one farm, one team, one feeder, how much did the cost per kilogram of gain fall, or how many weaned pigs per sow per year did the system add?

If the answer can be expressed at that granularity, the benefit is real. If it cannot, the programme has not yet found its real point of leverage.

## How to use the five gates

I would not recommend treating them as a sequence of approvals — that makes programmes slow. Their use is closer to a **question list**, asked once at the point where a programme is framed:

1. Is our data produced automatically?
2. Does this metric mean the same thing in every plant?
3. Has the system's conclusion been verified on a farm?
4. Who maintains it, and who is accountable?
5. Can the benefit be quantified on the floor?

If three or more come back unclear, then what the programme needs right now is not a better technical proposal. It is a more honest definition of the goal.

One counter-intuitive but effective practice: **treat "we cannot answer that" as a finding rather than an obstacle**. The moment you can say clearly which gates you have not passed, the programme becomes healthier than most — because resources then go where the programme is actually stuck, instead of being spread evenly across a dashboard.

## A closing note

Not one of the five gates above is a technical question. That is probably the most uncomfortable thing about digital transformation: **technology selection is what you are good at, while the thing that decides success is what you are not good at**.

There is a compensation, though. It means the things that block you are, in general, discussable, assignable and fixable — rather than merely something you have to wait for.

---

*An original essay, written from practical experience in digitalisation at a feed company and in farm technical management. No internal data from any specific company is included.*