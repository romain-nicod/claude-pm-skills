# Research orchestration

How to run the evidence sweep with parallel agents, what to put
in the briefing, and what it costs the person watching.

Skip this file if parallel agents are not available. The method
in SKILL.md works fine with sequential search, it is just
slower.

---

## Announce the cost before launching

Read this first. It is the rule most easily forgotten and the
one users notice most.

Parallel agents feel asynchronous. They are not, whenever a
human approval sits in the loop. Every page an agent opens can
trigger a permission prompt, and running five agents at once
does not divide that work, it multiplies it and delivers it as
a burst. A parallel run with manual approvals costs the human
more than a sequential one, which is the opposite of the
intuition.

So before launching: state in one line how many approvals are
expected, of what kind, and what setting removes them. Then
launch. The count belongs before the run, not in the apology
after it.

Two related rules:

- If the user sends an authorisation message mid-run ("just
  allow everything", "approved, go ahead"), treat it as
  evidence of a cost already paid. Stop the source of the
  interruptions immediately rather than continuing.
- If the user is away, the same setup fails in the opposite
  direction: everything stalls at the first prompt and nothing
  progresses for hours. Same cause, inverted symptom.

## Fan-out shape

One agent per idea when auditing several ideas. One agent per
dimension when auditing a single idea in depth: competitors,
demand evidence, technical feasibility, regulatory exposure,
available public data.

Keep agents independent. They should not need each other's
output. Anything requiring cross-agent synthesis is done
afterwards, by the person writing, not by another agent.

Four to six agents is the useful range. Beyond that the
marginal finding drops and the reading cost rises.

## Briefing template

Adapt the bracketed parts. Keep everything else, especially the
first paragraph and the output contract.

> You are running a short, FACTUAL market study for a product
> idea. Use web search and page fetching. Never invent: if you
> cannot find something, write "not found".
>
> IDEA: [one paragraph. What it does, for whom, at what moment.
> Include the specific mechanism, because vague ideas produce
> vague research.]
>
> RETURN (compact notes, no marketing prose, no introduction,
> no conclusion):
> 1. Existing competitors and products addressing all or part
>    of this problem. For each: name, URL, what it actually
>    does, price if public. At least [N], distinguishing true
>    competitors from neighbours, and separately listing what
>    incumbent platforms already ship natively.
> 2. [The single most important question for this idea. Make it
>    explicit and tell the agent it is the most important part
>    of the research. Examples: what the native features of the
>    big platforms already do on this exact use case, with
>    official documentation URLs. Or: which public data sources
>    could feed this product, named, with whether they are
>    structured or only web pages.]
> 3. Demand signals, quantified and sourced. URL mandatory for
>    every figure.
> 4. What is missing from current offerings.
> 5. Three credible extrapolation angles, one sentence each on
>    why it is credible.
> 6. The main counter-argument: why this product might not
>    exist. Structural reason, not a style reason.
>
> Format: numbered headings, short bullets, every factual claim
> followed by its URL. This is a working note, not a report.

## Why the anti-fabrication clause matters, and what it costs

"Never invent, write not found" is what makes the output usable.
Without it, agents produce confident, plausible, unverifiable
market summaries, which is worse than no research because it
reads as authoritative.

It has a side effect worth knowing: an agent forbidden from
inventing, and required to source every number, will open pages
to confirm rather than trusting search snippets. That is
precisely what generates approval prompts. The quality rule and
the interruption cost are the same rule. Do not remove the
clause to reduce the cost, announce the cost instead.

## Consuming the output

Agent output is raw material. Never paste it into a deliverable.

Three reasons. It arrives in a generic register that readers
recognise instantly. It is structured for collection rather than
for reading. And the person who signs the analysis has to have
handled every claim in it.

Read all agent outputs, then write the analysis in one voice.
Keep the URLs, drop the prose.

Two checks before writing:

- Cross-agent contradiction check. When two agents report
  different figures for the same thing, that divergence is a
  finding and belongs in the deliverable.
- Myth check on every famous statistic returned, per the number
  hygiene rules in SKILL.md.
