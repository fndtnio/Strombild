# Strombild — language spec v0.1

A small, code-first language for describing systems as **stocks and flows** that
**run** over a time loop. The same source is the model, the runnable simulation,
and the diagram. Designed to be legible to a human at a glance and to a language
model in full.

This is a working draft. Scope is deliberately tiny: enough to express the tub,
the café, and (soon) the cell. Features are added only when a real example forces
them, never speculatively.

## Try it live

The **café** below is this very language, running. People draw people — a `hill`
inflow that reads the crowd — so the room settles either empty or packed, with a
tipping point between. Edit the source on the right and it re-runs.

<iframe src="player.html?model=cafe.strombild&play" width="100%" height="720px" frameborder="0" scrolling="no" loading="lazy" title="Strombild: the bistable café as a runnable stocks-and-flows model"></iframe>

The worked examples at the end of this spec are each a model like this one; for
now the café is the single live taste.

---

## Core idea

A model is a **graph**. Nodes are stocks (things that accumulate). Edges are
flows (things that move stuff between stocks). Every edge carries a **rate law**
that says how fast it flows. The engine walks the graph forward in time, one
small step at a time, accumulating flows into nodes. That walk is the simulation.

Two annotation channels, each optional, each with the same grammar
`marker name(params)`:

- `:` — the **definition** channel. What the thing fundamentally *is*.
  On a node: its range. On an edge: its rate law.
- `@` — the **visual** channel. How the thing is *drawn*. A stock visual
  primitive. Optional; sensible defaults apply.

You can read a model ignoring every `@` and it is complete and runnable.
You can read every `@` and you have the full rendering. They live on the same
line as the thing they describe, so they never drift out of sync.

---

## Comments

`#` begins a comment. Everything after it on the line is ignored.
Comments may be on their own line or trail a statement.

```
# this is a full-line comment
node tub : range(0, 50)   # this trails a statement
```

---

## Nodes

A **node** is a stock: a quantity that accumulates and depletes. It is tracked
in the state vector and integrated by the engine.

```
node <name> : range(<min>, <max>)  @ <visual>
```

- `: range(min, max)` — the node's bounds. The value is clamped to this range.
  Optional; if omitted, the node is unbounded.
- `@ <visual>` — the visual primitive. Optional; defaults to `bucket`.
- `: transit(<time>)` — makes the node a **conveyor**: its contents carry an age,
  and what goes in comes out exactly `<time>` later. Optional; without it a stock
  is memoryless. A conveyor's only outflow is `expire()`.

```
node tub : range(0, 50)
node crowd : range(0, 50) @ bucket
node red_cells : range(0, 80), init(45), transit(120)   # a conveyor: in on day 3, out on day 123
```

### Conveyors — a stock that remembers an age

An ordinary stock is memoryless. `proportional(of = x, k = 1/120)` is routinely
read as "a 120-day life", and it is not: it means each unit has a 1-in-120 chance
of leaving today whatever its age, an exponential whose *mean* is 120 and whose
most likely age at departure is **zero**. Measured: mean 116, standard deviation
109, peak outflow on day 0. For a bathtub that is right. For a red cell, which is
cleared *by age* at around 120 days, it is not.

`transit(T)` makes the stock a conveyor and `expire()` is the edge that collects
what finishes. The node's **value is still a single number** — the total it holds
— so every other law reads it unchanged and never learns it has an inside. That
is the property that makes the feature cheap: `repress(of = red_cells, ...)`
upstream needs no edit at all.

```
node red_cells : range(0, 80), init(45), transit(120) @ bucket(fill = water)
red_cells -> spleen : expire()
```

`init` on a conveyor spreads the stock **evenly over the last T**, so it discharges
evenly over the next T — the steady state. Loading it all at age 0 instead would
fire the whole initial stock back out as one pulse at `t = T`.

An **event** on a conveyor scales every cohort alike: `red_cells -= 4` draws from
all ages, as phlebotomy does, and what is left still finishes on its original
schedule. The language refuses the two ways to misuse it — `expire()` from a node
with no `transit`, and any other rate law on a conveyor's outflow.

**Why this could not be faked, which is the only reason it exists.** The standard
workaround is a chain of N ordinary stocks, whose spread narrows as 1/√N: 12
stages still gives a standard deviation of 35 days on a 120-day mean, and you need
120 stages to reach 11. Long, but survivable. What kills it is the *loop*: split
`red_cells` into 120 stages and the kidney can no longer read the hematocrit,
because **no rate law in this language reads a sum of nodes**. The feedback
physically cannot close. That is what forced `transit`, and nothing smaller would
have done it.

---

## External nodes

An **external** node sits at the boundary of the model: a node whose internals
we have chosen *not* to model. It does not accumulate and is not tracked in the
state vector. It is treated as an infinite/given source or sink.

```
external <name>
```

Whether an external acts as a source or a sink is determined by edge direction:
an edge *leaving* it makes it a source, an edge *entering* it makes it a sink.

```
external faucet   # source: faucet -> tub
external drain    # sink:   tub -> drain
```

Externals are where inputs attach. Promoting an `external` to a `node` turns an
unmodeled boundary into a modeled, finite, feedback-capable stock — this is the
single-cell-to-population upgrade.

---

## Edges (flows)

An **edge** is a flow from one node to another. It carries a rate law on the `:`
channel and, optionally, a visual on the `@` channel.

```
<source> -> <dest> : <rate_law>(<params>)  @ <visual>
```

- `: <rate_law>(params)` — how fast stuff flows. Required.
- `@ <visual>` — how the flow is drawn. Optional; defaults to `pipe`.

```
faucet -> tub   : constant(c = 3)
tub    -> drain : proportional(of = tub, k = 0.1)
```

---

## Rate laws

A closed vocabulary of flow shapes. You pick a shape; you do not write arbitrary
code. New shapes are added to the language only when an example forces one.

Every rate law that reads a node names what it reads with `of = <node>`. This is
explicit on purpose: the meaning is visible in the source, and it handles flows
whose rate depends on a node that is neither the source nor the destination (for
example, a brake that reads a third, bystander node).

Current rate laws:

| Rate law         | Meaning                                              | Params                         |
|------------------|------------------------------------------------------|--------------------------------|
| `constant`       | A fixed rate. Reads nothing.                         | `c`                            |
| `proportional`   | Rate proportional to a node: `k * of`.               | `of`, `k`                      |
| `hill`           | Saturating/cooperative curve of a node.              | `of`, `max`, `k`, `n`          |
| `gated`          | Proportional, but throttled as the destination fills (soft backpressure). | `of`, `k`     |
| `adjust`         | Negative feedback toward a setpoint: `k * (target - of)`. May be negative.  | `of`, `target`, `k`  |
| `product`        | Two stocks multiplied: `k * of * by`. The only edge rate that reads a *second* node. | `of`, `by`, `k` |
| `repress`        | The inhibitory hill: full at 0, half at `k`, falling as `of` rises. | `of`, `max`, `k`, `n` |
| `expire`         | A conveyor's discharge: whatever finished ageing. Takes no parameters — the queue sets the rate. Legal only from a node with `transit`. | *(none)* |

```
constant(c = 3)
proportional(of = tub, k = 0.1)
hill(of = crowd, max = 8, k = 25, n = 4)
gated(k = 1.5)
adjust(of = inventory, target = 20, k = 1.0)
```

`hill` computes: `max * of^n / (k^n + of^n)`.

`repress` computes: `max * k^n / (k^n + of^n)` — the same curve upside down. It is the
shape of a production held down by what it causes: the kidney makes EPO when red
cells are few and almost none when they are many (`erythropoiesis.strombild`). It
was forced by that loop; until it, no law decreased with the node it read, and a
sensor that turns a flow *down* could only be faked with `adjust` running backwards,
which invents a flow that removes what was never made.

`product` is the first edge rate law to read **two** stocks — its rate is their
product, `k * of * by` (`of` defaults to the source, `by` is the second factor).
It is for a flow that is genuinely two quantities multiplied at once: cardiac output
is heart-rate × stroke-volume, so `heart -> pressure : product(of = pulse, by = volume, k)`
lets a fast loop (the pulse) and a slow one (the filling) drive one flow together —
which no single-`of` law could express. Both factors are reads, so each draws its own
influence arrow. (This is distinct from a reaction's `mass_action`, which multiplies
the reaction's *consumed* inputs; `product` multiplies two nodes and consumes neither.)

`adjust` is the control primitive: it closes a flow's loop on a *goal* instead of
a level. Positive (a top-up) when `of` is below `target`, negative (a correction)
when above — so unlike the other laws its flow can run backwards. Sum several
adjust edges into one stock and you have an anchoring-and-adjustment policy (see
`beer-game.strombild`); drop one term via a pathway and watch the loop ring.

`gated` computes `k * of * headroom`, where `headroom` is how empty the
destination is — `1` when it sits at its `range` minimum, `0` when full. So the
flow slows to a stop as its destination fills, and the queue backs up in the
*source* instead of mass leaking away at the capacity clamp. It is the first law
that reads where a flow is **going**: the destination must declare a `range`,
because that range *is* the capacity headroom is measured against. The
destination read is drawn as a (dashed) backpressure influence — the feedback
that closes the loop. This is *soft* backpressure (a smooth throttle); a hard
block that propagates a queue backward through the graph is a separate, larger
feature, deferred until a model forces it.

---

## Visuals

A closed vocabulary of **stock visual primitives**. Each primitive encodes a
*kind of state*, not just an appearance — choosing one is a claim about what the
node means. Like rate laws, the set is curated and extended only under pressure
from a real example.

Same grammar as rate laws: `name(params)`. Optional everywhere, with defaults
(`bucket` for nodes, `pipe` for edges), so you annotate only to override.

Current visuals:

| Visual    | Applies to | Represents                          | Params (illustrative)      |
|-----------|------------|-------------------------------------|----------------------------|
| `bucket`  | node       | a tapered pail that fills and drains| `fill`, `threshold`        |
| `box`     | node       | a straight-sided crate/tank         | `fill`, `threshold`        |
| `pipe`    | edge       | a flow; thickness/animation = rate  | —                          |

A node's `fill` says what the substance *is*: `water` (continuous fluid), `dots`
(loose round units — molecules, people), or `squares` (stacked square units —
discrete manufactured goods). Container shape and fill are independent: a factory's
output reads naturally as `box(fill = squares)`, raw stock as `bucket(fill = water)`.

Planned (to be added when a model forces them — not yet implemented):
`switch` (bistable on/off — now forced by the `owing` 0/1 latch in *Savings vs
debt*, which a fillable container misrepresents; for now a `box(threshold = 0.5)`
stands in, reading full/empty since the value is only ever 0 or 1), `gauge`
(graded level on a range), and others as nodes reveal that a bucket would
misrepresent them.

```
node tub : range(0, 50) @ bucket(max = 50)
faucet -> tub : constant(c = 3) @ pipe
```

---

## Influence arrows

Not every coupling in a model is a **flow**. A pipe carries mass between two
stocks. But a rate law that reads a node via `of`, and an event that tests a guard
or resets a stock, are couplings that carry *information / causation* and move no
mass. They are exactly what close every feedback loop — and they are drawn as
**dashed arrows**, visually distinct from pipes (which are solid and animated).
Solid + animated = stuff moving; dashed + still = one thing governing another.

These are **derived**, not declared — there is no new syntax. The renderer reads
them straight off the model:

| Influence | Where it comes from | Drawn |
|-----------|---------------------|-------|
| **read** (of) | an edge's `of` node, when it isn't the edge's own source | dashed arrow from that node onto the *pipe it controls* |
| **read** (guard) | an `event`'s guard node | dashed arrow into the event glyph |
| **write** | each stock an `event`'s actions assign | dashed arrow out of the event glyph (vermilion) |

The default case — a flow set by its own source (`of == src`, e.g. a tub draining
by its own level) — is *not* drawn, so diagrams aren't cluttered with the obvious;
only a read of a *third* node, or of a flow's own *destination* (positive feedback,
as in the café), earns an arrow. An `event` is drawn as a small **diamond** (a
discrete transition) labelled with its guard: reads point in, writes point out —
which is what finally connects a counter like `divisions` that no pipe touches.

---

## Pathways

A **pathway** names which edges are active for a given model or regime. The full
graph may contain more edges than any one pathway uses; a pathway lights up a
subset. Edges carry behavior; pathways carry composition.

```
pathway <name> : <edge>, <edge>, ...
```

Edges are referenced by their endpoints.

```
pathway leaky_tub : faucet->tub, tub->drain
```

### Reactions (a recipe on the pathway)

An edge is a *transport* flow: it moves stuff between two stocks and its rate law
reads at most one node (`of`). That is exactly what it cannot do for a **reaction** —
a process whose rate depends on *several* inputs at once ("needs both A and B"),
where every participant moves at one **shared** rate, in fixed proportions.

So the recipe lives on the pathway, which already scopes the whole set of
participants. A pathway carries a reaction when its body is an *equation* followed
by a rate law:

```
pathway <name> : <reactants> -> <products> : <reaction_rate_law>(<params>)
```

Reactants and products are `+`-joined terms, each optionally prefixed with a
stoichiometric coefficient (default `1`). The engine computes one rate `r` for
the whole pathway and applies `±coeff·r` to each participant: inputs go down,
outputs go up.

```
pathway assemble  : supplyA + supplyB -> factory : limiting(k = 0.5)
pathway make_gadget : 2 supplyA + supplyB -> gadget : limiting(k = 0.5)
```

Reaction rate laws (their implicit `of` is *all the reaction's inputs*):

| Rate law      | Meaning                                              | Params |
|---------------|------------------------------------------------------|--------|
| `limiting`    | The bottleneck: `k · min(input / coeff)`.            | `k`    |
| `mass_action` | Chemistry: `k · Π input^coeff`.                      | `k`    |

Selecting a reaction pathway runs that one reaction (transport edges stay live, so
supplies keep arriving). Selecting **no** pathway runs *every* reaction at once —
which is how reactions sharing a stock **compete** for it.

---

## Events

A flow can only *ooze*: every step it moves `rate · dt` of stuff, a little at a
time. Some things in a system don't ooze — they **snap**. You don't ship 0.3 of a
truck or divide 0.3 of a cell; you wait until a level crosses a line and then,
all at once, something discrete happens and *resets* state. That is an **event**,
and no rate law can express it.

```
event <name> : <guard> : <action>, <action>, ...
```

Same two-colon shape as a reaction pathway: the first `:` ends the name, the
second splits the **guard** (when it fires) from the **actions** (what it does).

- **guard** — one or more clauses `<node> <comparator> <number>` (comparators
  `>= <= > < ==`), joined with `&` and read as a **conjunction**: the event fires
  only when *every* clause holds. A single clause is the common case; the second
  clause is what gates an event on a *latch* — e.g. `& dead == 0`, so a cell that
  has died can no longer divide.
- **action** — an assignment to a stock: `<node> = <n>` (set), `<node> += <n>`
  or `<node> -= <n>` (in/decrement). Values are constants. Results clamp to the
  node's `range`.

```
event ship   : widget >= 20 : widget = 0, shipped += 20
event divide : mpf >= 30    : cyclin = 0, mpf = 0, divisions += 1
event divide : cdk >= 10 & dead == 0 : cdk = 0, divisions += 1   # gated on a latch
```

Semantics the engine holds to:

- **Edge-triggered.** An event fires on the rising edge — the substep its guard
  goes *false → true* — not every step the guard is true. So a counter ticks once
  per crossing, even if the watched stock stays high.
- **Checked every substep**, right after the flows have moved the stocks, so a
  guard catches its crossing the instant it happens (clean sawtooth teeth, no
  overshoot).
- **Armed from the initial state.** A model that *starts* above its guard does not
  fire spuriously at reset.
- **Always live** — events are part of the model's law, not a pathway regime, so
  the pathway selector doesn't gate them.

---

## Three things that trip people up

Every newcomer hits these, and they are all one idea seen from different sides: a
flow is **conserved transport of a single substance**, and that constrains what a
lone arrow can mean.

**An arrow fills its destination.** A flow subtracts from its source and adds to
its destination, every step. So a pipe `cash -> debt` does *not* pay the debt off —
it pours money *into* the debt stock and makes it bigger. To make a stock go
**down**, an arrow must point **out** of it. Whenever a quantity should shrink,
look for its outflow; the arrowhead is wherever stuff piles up.

**Two stocks that fall together need two arrows — or a reaction — not one.**
Paying a debt drops your cash *and* your debt at once, but those are opposite-signed
things (money you have vs. money you owe), and no single conserved flow can lower
two stocks. So a payment is **two outflows**: `cash -> lender` and `debt -> lender`.
The external sink (`lender`) is doing no work — it is just "outside the model," the
endpoint every flow must have; rename it `paid` and nothing changes. If you want the
two genuinely *coupled* — one act spending a dollar of cash against a dollar of debt —
that is exactly a **reaction** (`cash + debt -> settled`, see *Reactions*): it
consumes both at one shared rate and stops on its own when either runs out.

**Stopping is a rate reaching zero — there is no halt.** Nothing freezes time or
pauses a flow. In particular **an event is not a halt**: it *snaps* stock values,
then the clock keeps ticking and every flow keeps flowing. So you never "stop the
payment" — you make its rate become zero, in one of two ways. Let the flow **read
the thing it depletes** (a `proportional(of = debt)` payment fades to nothing as the
balance clears, no event needed); or have an event flip a **latch** the flow reads
(`event done : debt <= 0 : owing = 0`, with the payment `proportional(of = owing, …)`
so it zeroes when the latch does). Either way the flow switches *itself* off by what
it reads — the event only moved a number.

---

## Worked examples

### Tub — linear (the fake leak)

Both flows are constant. The outflow does not read the level, so the tub is not
yet a real ODE — just arithmetic. This is the deliberately-boring baseline.

```
# tub linear
node tub : range(0, 50)
external faucet
external drain

faucet -> tub   : constant(c = 3)
tub    -> drain : constant(c = 0.1)

pathway leaky_tub : faucet->tub, tub->drain
```

### Tub — ODE (the real leak)

One change: the outflow becomes `proportional`, reading the tub's own level.
That single keyword is the moment it becomes a real ODE — the drain now depends
on how full the tub is (water pressure).

```
# tub ode
node tub : range(0, 50)
external faucet
external drain

faucet -> tub   : constant(c = 3)
tub    -> drain : proportional(of = tub, k = 0.1)

pathway leaky_tub : faucet->tub, tub->drain
```

### Café — bistable

The inflow becomes a `hill` that reads `crowd` itself: people draw people. That
self-reference on the inflow (a flow *into* crowd whose rate reads crowd) is the
feedback loop, visible in the source. It produces two stable states — empty and
packed — with a tipping point between.

```
# cafe
node crowd : range(0, 50)
external street
external exit

street -> crowd : hill(of = crowd, max = 8, k = 25, n = 4)
crowd  -> exit  : proportional(of = crowd, k = 0.15)

pathway cafe : street->crowd, crowd->exit
```

### Factory — a reaction with a bottleneck

Two suppliers feed one factory; the recipe consumes one of each. Because the rate
is `limiting`, the line runs only as fast as the *scarcer* supplier — the slow
supplier (A) rate-limits it, and the fast one (B) piles up to capacity.

```
# factory1
node supplyA : range(0, 50), init(0)
node supplyB : range(0, 50), init(0)
node factory : range(0, 50), init(0)
external sourceA
external sourceB

sourceA -> supplyA : constant(c = 1)
sourceB -> supplyB : constant(c = 3)

pathway assemble : supplyA + supplyB -> factory : limiting(k = 0.5)
```

Give the factory a second recipe (a second pathway) and the two products compete
for the shared supplies — the next step toward CDK/cyclin, where a complex is the
active product of two species.

### Factory — the ship (an event)

factory1, unchanged, plus one line. The dock (`widget`) fills continuously, but
shipping is discrete: when the load reaches a truckful, *snap* — the dock clears
and the delivered total jumps. `widget` sawtooths; `shipped`, which nothing flows
into, staircases up. The reset is the part no edge can do.

```
# factory3
node widget  : range(0, 50),  init(0)
node shipped : range(0, 200), init(0)
node supplyA : range(0, 50),  init(0)
node supplyB : range(0, 50),  init(0)
external sourceA
external sourceB

sourceA -> supplyA : constant(c = 1)
sourceB -> supplyB : constant(c = 3)

pathway assemble : supplyA + supplyB -> widget : limiting(k = 0.5)

event ship : widget >= 20 : widget = 0, shipped += 20
```

Rename the nouns and it is the cell cycle's discrete heart: `event divide :
mpf >= 30 : cyclin = 0, mpf = 0, divisions += 1`.

### Cell cycle — the clock

The payoff of the whole language so far: **no new feature**. `constant`, `hill`,
`proportional` — the same three rate laws that made the café settle into a fixed
state — wired into a **ring** with one inversion, stop settling and start
*ticking*.

```
# cell-cycle
node cyclin : range(0, 18), init(2)  @ bucket(fill = dots)
node mpf    : range(0, 12), init(0)  @ bucket(fill = dots)
node apc    : range(0, 12), init(0)  @ bucket(fill = dots)
external ribosome
external bin
external cdk
external apc_off

ribosome -> cyclin  : constant(c = 1)
cyclin   -> bin      : proportional(of = apc, k = 0.6)        # APC destroys cyclin  ← negative arm
cdk      -> mpf      : hill(of = cyclin, max = 4, k = 12, n = 8)
mpf      -> cdk      : proportional(of = mpf, k = 0.2)
apc_off  -> apc      : hill(of = mpf, max = 4, k = 6, n = 8)
apc      -> apc_off  : proportional(of = apc, k = 0.2)
```

The loop, each arrow "drives": `cyclin →(+) mpf →(+) apc →(destroys) cyclin`.
Two pushes and one cut — net **negative feedback** around a loop with delay, which
does not rest: it oscillates. The three buckets pulse *in sequence* (cyclin, then
mpf, then apc), and as apc peaks it tears cyclin down and restarts the loop. The
travelling wave is the clock; here the period is ~32 time units, and the amplitude
is a true limit cycle (it neither grows nor decays).

The feedback couplings here are the rate laws' `of` reads (`mpf`'s inflow reads
`cyclin`, etc.), not flow edges — so they are drawn as **influence arrows** (dashed),
not pipes. That is what makes the ring visible as structure and not only as motion
(see *Influence arrows*, above).

### Cell cycle — division (the same clock, rhythm from an event)

The smooth clock got its rhythm from a third node (the APC) *continuously*
destroying cyclin. Delete the APC and let the cell actually **divide** instead: the
rhythm now comes from a discrete reset. Same biology, two sources of the same beat.

```
# cell-cycle-divide
node cyclin    : range(0, 18), init(0) @ bucket(fill = dots)
node mpf       : range(0, 8),  init(0) @ bucket(fill = dots, threshold = 6)
node divisions : range(0, 40), init(0) @ box(fill = squares)
external ribosome
external cdk

ribosome -> cyclin : constant(c = 1)
cdk      -> mpf     : hill(of = cyclin, max = 10, k = 15, n = 8)
mpf      -> cdk     : proportional(of = mpf, k = 0.5)

event divide : mpf >= 6 : cyclin = 0, mpf = 0, divisions += 1
```

Two things to see. First, **there is no flow draining cyclin** — it is removed
*only* by the divide event. The all-at-once drop is exactly what a rate law cannot
ooze. Second, the `threshold = 6` line drawn across the MPF bucket *is* the event's
guard (`mpf >= 6`): the diagram shows you the precise level that trips mitosis.
cyclin sawtooths, MPF snaps up to the line and trips it, and the divisions crate
ticks one square per cycle — a rock-steady period (~15 here).

This is the same pairing as the factory: factory3's truck and this dividing cell
are one statement — `event <name> : <level reaches a line> : reset, count += 1`.

### French flag — the fate scan (no new language, a new *reading*)

Wolpert's flag: one morphogen gradient, read against two thresholds, yields three
territories. It forces **no new keyword** — only a way to *read* an existing model.
`morphogen` is a held node (nothing flows in or out, so it sits at its level) that
is only *read* (`of = morphogen`) by two switch inflows fed from an external. The
model is single-compartment, so "position along the gradient" is just morphogen's
value — the knob, exactly as the café's `init` is its experiment.

```
node morphogen : range(0, 100), init(45)
node switchA   : range(0, 10), init(0) @ bucket(threshold = 5)   # low threshold (~30)
node switchB   : range(0, 10), init(0) @ bucket(threshold = 5)   # high threshold (~65)
external source
external sink

source -> switchA : hill(of = morphogen, max = 10, k = 30, n = 8)
source -> switchB : hill(of = morphogen, max = 10, k = 65, n = 8)
switchA -> sink   : proportional(of = switchA, k = 1)
switchB -> sink   : proportional(of = switchB, k = 1)
```

The new *analysis* is `fateScan(model, input, [readouts])`: sweep the input across
its range, settle the readouts at each level, and report each readout's on/off
**combination**. That map of combinations is the flag — blue (both off), white
(A on), red (both on) — with the impossible fourth combination (B on, A off) never
appearing, the tell that this is one ordered input, not two independent switches.

Make the switches genuinely **bistable** (café-style self-activation `hill(of =
switchX)` plus a morphogen bias) and two things appear that monotone readouts can't:
boundaries **snap sharp**, and the switches show **hysteresis** — they trip ON
higher than they trip OFF. Fate then depends on history, so a naive field
(`fateScan(…, {from:"lo"})`) and a primed field (`{from:"hi"}`) draw different
flags from the same gradient. That gap is memory.

### Savings vs debt — which way the arrows point

The example that pins down *Three things that trip people up*. Income builds cash,
interest inflates what you owe, and a fixed payment both drains your wallet and
cancels debt — until the balance is gone, when the payment should quit.

```
node cash  : range(0, 1000), init(0)  @ bucket
node debt  : range(0, 500),  init(50) @ bucket
node owing : range(0, 1),    init(1)  @ box(threshold = 0.5)   # a 0/1 latch: full+amber while owing, empty when paid
external income
external interest
external lender

income   -> cash   : constant(c = 2)                     # take-home
cash     -> lender : proportional(of = owing, k = 1.2)   # the payment leaves your wallet…
interest -> debt   : proportional(of = debt, k = 0.018)  # 22% APR, compounding monthly
debt     -> lender : proportional(of = owing, k = 1.2)   # …and cancels that much debt

event done : debt <= 0 : owing = 0                       # balance cleared → stop paying

pathway payoff : income->cash, cash->lender, interest->debt, debt->lender
```

All three traps are visible at once: debt is **drained** (`debt -> lender`), never
filled; the payment is **two outflows** to the `lender` sink because cash and debt
fall together; and the `done` event flips the `owing` **latch** so the payments —
which read it — switch off at a zero balance instead of bleeding cash into a debt
that no longer exists. (Read the payment off `of = debt` instead of a latch and it
stops *itself*, no event required — the reaction-style version.)

Two practical notes this model answers:

- **Turning a real percentage into a `k`.** `proportional` compounds *continuously*,
  so after one tick a balance multiplies by `e^k`, not `1 + k`. To land an exact rate
  `r` per tick, use `k = ln(1 + r)`. A 22% APR on a monthly tick is `22%/12 ≈ 1.83%`
  a month → `k = ln(1.0183) ≈ 0.018`.
- **It is the café switch again.** With a flat payment `P` against interest rate `k`,
  the debt has an *unstable* fixed point at `P/k` (~67 here): start below it and you
  pay off, above it and interest outruns the payment and you spiral — the debt trap.
  `knifeEdge(model, "debt")` finds that line, and flipping `init` across it flips the
  fate, exactly as the café's `init` does.

### Bone — a strain the skeleton defends, and the first *speed limit*

"Weight-bearing exercise is good for your bones" is an arrow with no interior.
The interior answers a question the arrow cannot — *which* exercise — and it
forces the language's next gap.

Bone is torn down and rebuilt continuously, and the crew steers by **mechanical
strain**: below roughly 1500 µε the skeleton reads "over-built" and lets it thin;
above, formation switches on (Frost's *mechanostat* — a `hill` with a sharp `k`).
The loop closes on one fact:

> **strain is force ÷ how much bone there is.**

Thin bone strains *more* under the same load, which turns formation back on. So
what is defended is the **strain**; the mass is only whatever it takes to hold it.
Drop the load threefold and strain falls by well under threefold — the controller
spends bone to defend the setpoint. That is the same shape as *blood pressure*,
with one difference that matters: the defended variable here is not a stock.

```
node load    : range(0, 3000), init(1500)   # the dial: peak force through the bone
node strain  : range(0, 5000), init(1500)   # what the bone feels, µε
node mineral : range(0, 150),  init(100)    # bone mineral, % of the setpoint

ground     -> strain     : proportional(of = load, k = 2.0)
strain     -> stiffness  : product(of = strain, by = mineral, k = 0.02)   # → strain = load / bone
osteoblast -> mineral    : hill(of = strain, max = 0.4, k = 1500, n = 4)  # the mechanostat
marrow     -> mineral    : constant(c = 0.3)                              # basal formation
mineral    -> osteoclast : proportional(of = mineral, k = 0.005)          # resorption
```

Three things this model is good for:

**It makes an arrow refutable by structure.** `marrow -> mineral : constant(c = 0.3)`
is not a fudge factor, it is the claim *"formation does not require load,"* and it
is what puts a flat floor (`c/k` = 60) under disuse. Delete the line and the model
predicts zero bone at zero load. Each edge can be attacked that way; a hand-drawn
arrow cannot.

**It carries a clock, and the clock is the point.** One tick ≈ one week, so
resorption's `k = 0.005` is a time constant near 200 ticks — about four years to
re-settle after a change in load. Under 10% of the change has happened at twelve
weeks. A model with honest rate constants tells you which experiments are
*possible*, which is a different and cheaper service than telling you what is true.

**It forces `aux`.** Strain is force ÷ bone: an **algebraic** value, computed
instantly from two others, not a thing that accumulates. Strombild has only stocks,
so it is written above as a *fast stock* — inflow ∝ `load`, outflow ∝ `strain × mineral`,
which settles at `load / mineral` in about half a tick. It computes the right number
(a test pins it), but it is arithmetic wearing a bucket, and it needs a made-up
relaxation rate that means nothing. The language wants a node that is **computed,
never integrated** — what system dynamics calls an *auxiliary*. This is the first
model to force one.

### Erythropoiesis — the loop, and the disease that is one edge away

`erythropoiesis.strombild`. The kidney reads the hematocrit and makes EPO (`repress`);
EPO lets marrow progenitors survive and mature (`product(of = progenitors, by = epo)`),
the rest die (`apoptosis`); red cells live 120 days. Settles at hematocrit 45, EPO 10.
Bleed it to 30 and it is back in three weeks with EPO doubled on the way.

`erythropoiesis-pv.strombild` is the same file with the maturation edge's dependency
on EPO deleted — `proportional(of = progenitors)` — which is what JAK2 V617F does at
the receptor. Hematocrit climbs into the sixties and the kidney, working perfectly,
turns EPO down below 1: high red cells with LOW EPO, the disease's signature, is the
loop's fingerprint. A `phlebotomy` event treats the stock and shows the sawtooth.
The *other* polycythemia (PFCP, the receptor with no off switch) is a tripled `k` on
the healthy product — same words, high red cells and low EPO — and the test that
tells them apart is in the suite: set the kidney's max to 0 and PFCP's red cells fall
while PV's do not. Mechanism is what survives the experiment the outcome cannot
distinguish. (Schaltwerk draws the molecular end of both: `jak2-v617f` and `pfcp`.)

### Clonal escape — the same two files, run over a lifetime

`clonal-escape.strombild`. The PV file above models an **end state**: a marrow that
already ignores EPO. This one models the forty years before it, and the question it
answers is why a mutation acquired in childhood becomes a disease at sixty.

The move is to stop treating the rewired edge as a fact of the file and make its
**weight a stock**. A stem-cell niche of 100 slots holds `normal_hsc` and
`mutant_hsc`; the mutant out-renews its neighbours (`product(of = normal_hsc,
by = mutant_hsc)`, logistic displacement) against a `drift` term that returns share
to wild-type. The two maturation edges then run side by side: the EPO-dependent one
reads `epo`, and the V617F one reads `mutant_hsc`. **The clone's share is how much of
the marrow has stopped listening.**

One number, the `k` on the niche edge, is the whole dial, and a small clone's net
growth is `100k − drift`. It produces **three** outcomes, not two:

| `k` | clone at 85 | hematocrit | what that is |
|---|---|---|---|
| 0.0004 | 0.0% | 45 | no escape — nothing to find |
| 0.0012 | 1.8% | 45 | **escape without disease — clonal hematopoiesis** |
| 0.0024 | 78.8% | 64 | PV, criteria met at age 60 |
| 0.0050 | 90.0% | 70 | PV, criteria met at age 31 |

The middle row is the point. *Most people who carry V617F never get PV*, and the file
produces them without a second mechanism — same mutation, same physiology, a slightly
smaller advantage, and the disease runs out of lifetime. The shipped `k` puts the
diagnostic threshold at **age 60**, which is the real median age at diagnosis and was
not fitted to it.

It is also a lesson in reading a model's sensitivity rather than its output: doubling
the dial moves first abnormality from age 74 to age 38. The file therefore cannot
predict an individual's onset, and it says so in its own header — what it can do is
state how precisely that growth rate would have to be measured to be worth anything.
Time is in **years**, which means EPO and the progenitor pool run far slower here than
in life; on a decade scale that is still instantaneous, and nothing inside a month in
this file is true.

### Iron — the material, and the lesson about which constraint binds

`iron.strombild`. The two files above say when the marrow is *told* to build. This one
says what it builds *with*, and it is the file where a unit choice does most of the
work: **iron is measured in hematocrit points it could build**, not milligrams. One
hematocrit point of red cells carries about 53 mg of iron, so iron consumed equals red
cells produced, and **phlebotomy needs no iron rule at all** — the iron is inside the
cells you remove. The event says `red_cells -= 4` and says nothing about iron.

Two pools and a gate: `plasma_iron` (tiny, fast, the only iron the marrow can use),
`stores` (large, where dead red cells put theirs), and `hepcidin`, which blocks both
release from stores and absorption from the gut by having `ferroportin` destroyed.
Hepcidin is **made** in proportion to how loaded the stores are and **removed** in
proportion to marrow demand, so iron deficiency opens its own gate.

Shipped as PV with phlebotomy, every figure an output:

| | |
|---|---|
| phlebotomy interval, first → settled | 73 → 130 days |
| iron stores, start → settled | 19.1 → 11.1 |
| hepcidin, start → settled | 1.0 → 0.47 |

**The interval lengthens because the iron is gone.** Nordstern's record for this
disease reads "venesection every few weeks at first and every few months once
stable"; that lengthening is produced here by iron alone.

Three levers, one edit each, and the third one is why the file is worth reading:

- **the stock** — phlebotomy. Works, and never stops.
- **the substrate** — a hepcidin mimetic (rusfertide, approved 2026-08-28). Raise the
  hepcidin edge's `max` to 4.3. Phlebotomies stop, hematocrit holds at 43.5–44.7, and
  **the stores stay full at 19.2 instead of falling to 11.** Same hematocrit, opposite
  iron, which is the drug's clinical case. The window is narrow and overshooting it is
  anaemia, which is the real dose-limiting toxicity.
- **the edge** — a JAK2 inhibitor. Lower the maturation `k`. **It does nothing, at any
  dose.** At a sixth of normal, hematocrit, stores and interval are unchanged; the only
  thing that moves is `plasma_iron`, which backs up in front of a slower marrow.

That null result is the point. **A model with one binding constraint can only report
"inert" or "decisive", never "therapeutic."** Iron is the only brake here, so the
marrow lever is inert and the iron lever is nearly decisive — which is also why the
drug's window came out so sharp. `erythropoiesis-pv.strombild` has the mirror fault:
the marrow edge is the only brake and iron does not exist. **Neither file can say
which constraint binds in a patient, which is the question a clinician has.** Merging
them is the next rung.

A conservation test guards the file, and it exists because of a real bug: the release
edge first read `hepcidin` alone and not `stores`, so an empty store kept releasing
iron for ever. The model manufactured the material it was supposed to be running out
of, and produced a tidy steady rhythm that was pure artefact.

### VO₂max — two arms on two clocks, and why a `product` is an argument

Bone answered *which* exercise for one tissue. This one answers *HIIT or long slow
distance*, and the answer is a multiplication sign.

Fick's equation says VO₂max is a **product**: cardiac output × (a-v)O₂ difference —
**delivery** (central: blood volume → stroke volume) times **extraction**
(peripheral: mitochondria and capillaries). Max out either arm alone and the other
one is your ceiling.

```
cardiac_stress -> plasma : hill(of = intensity, max = 0.26, k = 70, n = 6)  # a THRESHOLD
baseline       -> plasma : constant(c = 1.0)
plasma         -> renal  : proportional(of = plasma, k = 0.25)              # τ = 4 weeks

aerobic_load -> mito      : proportional(of = volume, k = 0.0072)           # a DOSE
baseline     -> mito      : constant(c = 0.25)
mito         -> mitophagy : proportional(of = mito, k = 0.0625)             # τ = 16 weeks

fick   -> vo2max   : product(of = plasma, by = mito, k = 8.0)               # delivery × extraction
vo2max -> measured : proportional(of = vo2max, k = 4.0)
```

**The `product` carries the whole argument.** Sedentary (intensity 40, volume 1)
settles at 33. Volume alone (40, 12) buys +10; intensity alone (95, 1) buys +7;
both together (95, 12) buys **+20** — more than the sum of the parts. A model that
*added* the two arms could not produce that. Polarized training, derived from the
`×` rather than from a study.

**The two rate laws are the claim.** `hill` on one arm and `proportional` on the
other say *intensity is a threshold, volume is a dose* — the arms respond to
different quantities in different shapes, so any study that varies only one of them
is structurally unable to see the interaction. Both halves are pinned by tests.

**The two time constants are the actionable part.** Delivery is fast on and fast
off (τ ≈ 4 weeks); extraction is slow both ways (τ ≈ 16). So two weeks off costs
~7%, nearly all of it the fast arm, and it returns in a month — while twelve weeks
off costs ~22% and takes four months. One word, "detraining", two different
injuries, and no single half-life can tell them apart.

**And it is the first model in the set you can run on yourself.** Eight weeks moves
VO₂max ~22% here against a ~3% lab-test CV — signal beats noise sevenfold, so an
N-of-1 is possible. Bone is the opposite: a 12-week BMD signal sits *inside* DEXA's
precision error, so an individual can never resolve it. That is an *answerability*
calculation, done from the mechanism before any data is collected, and it is a
different and much cheaper service than telling you what is true. A test asserts
both sides of the contrast.

`vo2max` is not a stock — it is Fick's product, computed instantly — so it is
written as a fast stock exactly like bone's `strain`. **Two independent models have
now forced the same missing thing**, which is what promotes `aux` from an idea to
the next feature.

---

### Red-cell cohort — the assumption hiding inside a rate law

`red-cell-cohort.strombild`. This is `erythropoiesis.strombild` with one edge
changed, and the change is not to the biology. It is to something that had been
asserted in a comment and never modelled.

```
before:  red_cells -> spleen : proportional(of = red_cells, k = 0.00833)   # "a 120-day life"
after:   node red_cells : ... transit(120)
         red_cells -> spleen : expire()
```

The old comment was false in the way that matters. An exponential with a 120-day
mean puts its peak outflow on day 0, so the file's red cells were dying mostly as
newborns. The new edge clears them by age.

What that buys is a behaviour the old file could not produce **at any parameter
value**. Start anemic at hematocrit 35 and let the loop recover: EPO rises, the
marrow runs hot, and the count is normal within a month. Then watch day 120. The
cohort over-produced to fix the anemia dies all at once, one lifespan later, and
the loop has to replace it — so the recovery *echoes*, ringing at the period of a
red cell's life and damping over years.

```
peaks:    day 120: 47.05    day 240: 46.95    day 364: 46.74    day 491: 46.49
troughs:  day 131: 42.14    day 266: 43.49    day 402: 44.11    day 538: 44.47
```

Eleven turning points in 800 days. Run the same file with the old `proportional`
edge and you get **zero**: a flat 45.40 for ever. This is delay-driven oscillation,
the mechanism behind cyclic hematopoiesis — a long fixed lag inside a negative
feedback loop, needing no new physics, only a stock that remembers an age. The
file is honest that a conveyor is the *opposite* simplification from an
exponential: perfectly sharp where the other is perfectly memoryless. Real
lifespan is near the sharp end but not at it.

### Magnesium-25 — turning a disputed claim into a measurable consequence

`mg25-dial.strombild`. A collaborator proposed that the **magnetic isotope
effect** reaches erythropoiesis: `25Mg` has nuclear spin where `24Mg` and `26Mg`
have none, so an ATP step running through a radical pair could run faster, and
shifting your isotope ratio could shift red-cell production.

The physics is contested — Buchachenko's group reported 2–3×, and the one serious
independent replication (Crotty, Silkstone, Coey *et al.*, PNAS 2012) found no
effect — and the model **takes no view on it**. Instead the claim becomes a dial,
`E`, the excess ATP rate at pure `25Mg`, and the file answers a question the
argument cannot: *how big would the effect have to be before an instrument could
see it?* That has an answer even while the physics is unsettled.

Granting the claim in full (`E = 1.6`, the 260% figure):

| `f25` | reachable by | hematocrit | change |
|---|---|---|---|
| 0.1000 | natural abundance | 45.400 | — |
| 0.1003 | diet, a generous 3‰ | 45.403 | +0.003 |
| 0.2000 | an **enriched** supplement | 46.316 | +0.92 |
| 0.5000 | an **enriched** supplement | 48.433 | +3.03 |

The result is not the one either side expects. **The claim does not have to be
wrong for the dietary story to fail.** All food and ordinary supplements sit at
natural abundance and biological magnesium fractionation is a per-mil business, so
diet moves `f25` by under a tenth of a percent — which this model says is +0.003
hematocrit points, roughly 170× *below* the reproducibility of the instrument you
would measure it with. Dragging that to a one-point change needs `E ≈ 1600`, a
thousand times the disputed claim. The dietary route dies on arithmetic, with the
radical-pair argument left entirely untouched.

And the same arithmetic keeps the other route alive, which is why this was worth
modelling rather than dismissing: an **enriched** supplement at 20% predicts nearly
a full hematocrit point. That is a real, cheap, falsifiable experiment, and it is
the one the claim actually implies.

The two features meet in the last finding. Switch the supplement on and the
hematocrit does not climb smoothly — it overshoots and rings, peaking at days 120,
243, 371, 502. Delete `transit(120)` and the ringing vanishes while the endpoint
stays. So the "harmonic" the proposal predicted is real, and it belongs to the
**red cell's lifespan**, not to the isotope. Isotopes set the size of the step; the
conveyor sets the ringing. They are separable, and only one of them is disputed.

### Calcium decode — a rhythm read against a threshold

`calcium-decode.strombild`. The language already had an oscillator
(*cell cycle*) and a threshold that snaps and remembers
(*french flag — bistable*). This file is the first to wire one into the other,
and it is the first model whose **input to a threshold is a rate rather than a
level**.

The biology is a decoding question, asked in one sentence by George & Bates
(*Mechanisms Underlying Influence of Bioelectricity in Development*, Front Cell
Dev Biol 2022): **"When cytosolic calcium rises how does the cell know whether
to divide, die, send a molecular signal, or migrate?"** One messenger, four
outcomes. The review's proposed answer is that the information is in the
*rhythm*, and that a cell's resting membrane potential sets how easily a
threshold is crossed.

The ring is the cell cycle's, in calcium's clothes: calcium opens ER channels
(fast, positive) and also inactivates them (slow, the delayed cut). The knob
`ip3` buys **three** regimes, and two of them are a stock sitting still —

| `ip3` | kind | what it is |
|---|---|---|
| ≤ 1.0 | `rest` | calcium 0.18 — nothing happens |
| 1.25–1.5 | `rest` | calcium 2.30 — a **raised plateau with no rhythm in it** |
| ≥ 1.75 | `oscillation` | period 23.4 → 6.4 as the knob rises |

Two readouts then watch the same calcium through the same steep hill, differing
only in their leak rate. `follower` drains fast and reports **spike size**: its
peaks clear its line on every spike while its average never does. `integrator`
drains slowly *and* reads itself (café-style positive feedback), so it is
bistable — `equilibria` finds off at 0.20, a knife-edge at 3.44, on at 9.02 —
and it reports **rate**: it latches only when spikes arrive often enough, then
holds. Same messenger, same detector, two memories, and only one of them can see
frequency.

`vmem` is the second knob, a held node read as a steady bias into the
integrator, and it reproduces the review's claim directly:

| `vmem` | 0 | 3 | 6 | 9 |
|---|---|---|---|---|
| latches at `ip3` | 3.95 | 3.25 | 2.65 | 2.15 |
| i.e. frequency | 0.104 | 0.080 | 0.067 | 0.055 |

**The frequency a cell demands before committing falls by half across that
range.** Two cells, the same rhythm, different decisions, differing only in what
they were resting at. Drop the one bias edge (`pathway no_vmem_bias`) and
resting potential stops mattering at all.

**What it cost: no new rate law** — `hill`, `proportional` and `product` were
all already here, the same payoff the cell cycle had. What it forced was two
*readings*, because every reading in the language was a settle-and-read and this
signal never settles. See `orbit` and `fateScan`'s `average` below.

**What it does not claim.** The review asks how a cell chooses among four fates;
this model has two decoders and names neither of them a fate, because which one
gates division and which gates death is exactly what nobody knows. Naming
`integrator` "divide" would invent the answer. The file also states three holes:
the ER never depletes (a competing published mechanism this model cannot
distinguish), amplitude is not held constant across the band, and `vmem` is a
single number where the review's other half is Vmem *patterns across a tissue* —
which is spatial, and Strombild is single-compartment.

### Hes7 — a clock whose period is a length of DNA

`hes7-clock.strombild`. *Red-cell cohort* forced `transit`, and used it for a red
cell's 120-day life. This file uses the same conveyor for something that is not a
lifetime at all: **the time it takes to read a gene.** Hes7 represses its own
transcription, and the transcript spends about nineteen minutes in transcription
and splicing before any protein exists. That lag is the whole difference between a
thermostat and a clock.

The two `pathway` lines are the two mice from Takashima et al. (PNAS 2011), who
predicted from a model that removing the introns would abolish the oscillation and
then made the animal: *"In these mice, Hes7 expression did not oscillate but
occurred steadily, leading to severe segmentation defects."*

| pathway | `orbit(model, "protein")` | period | amplitude |
|---|---|---|---|
| `with_introns` | oscillation | 117.8 min | 12.31 |
| `no_introns` | drift | — | 0.05 |

Sweeping `transit` is the finding, and it has two halves. **There is a floor**:
below about three minutes of delay the loop does not oscillate at all, and between
four and eight minutes it oscillates with an amplitude nothing downstream could
read. A clock is not something you get by degrees. **And above the floor the
period is nearly linear in the delay** — about 2.4 minutes of period per minute of
delay, or roughly 1.2 minutes per kilobase of intron at a polymerase rate of
2 kb/min. That is a falsifiable number about non-coding DNA, produced by a dial.

The model added no rate law and no visual. What it did was find a second use for
`transit` far from the one that forced it: the first was *how long a thing lives*,
this is *how long a thing takes to read*, and the language cannot tell them apart —
which is the right answer, because the loop cannot either.

### mTOR — an AND the language could not declare, built in series instead

`mtor-gate.strombild`. *Mito-demand* needed both of its feeds and said so in one
line: `reservoir + adp -> atp : limiting(k)`, the wheel turning at the pace of the
scarcer input. mTORC1 needs both of its inputs too and **cannot use that law**,
because it does not consume what it reads. Amino acids and a growth-factor signal
are conditions, not ingredients; `limiting` is a reaction rate over consumed
inputs. `product` reads a second node and only one.

So the AND is **built rather than declared**, as two gates in series on two routes
that know nothing about each other — amino acids dock the complex at the lysosome,
a growth signal loads Rheb with GTP, and only a docked complex meets an active
Rheb. mTOR carries three states summing to 1, so the switch is a conserved cycle
rather than a level. The AND emerges from the couplings, the way *cell fate*'s
checkpoint does.

The grid is the result, and it is computed rather than asserted — net protein flux
(translation − autophagy) across both dials:

|  | growth 0 | 15 | 30 | 60 | 100 |
|---|---|---|---|---|---|
| **food 0** | −2.00 | −0.94 | −0.69 | −0.55 | −0.49 |
| **food 30** | −2.00 | +0.08 | +0.40 | +0.56 | +0.63 |
| **food 60** | −2.00 | +0.94 | +1.30 | +1.49 | +1.57 |
| **food 100** | −2.00 | +2.00 | +2.46 | +2.72 | +2.83 |

**The whole top row is negative and the whole left column is −2.00.** No amount of
growth signal rescues a starving cell and no amount of food rescues an unsignalled
one. An OR gate has one safe corner; this has none.

Two further things the file shows that prose does not. **The output is not a
throttle, it is a reversal**: translation and autophagy are two edges running in
*opposite directions between the same pair of stocks*, governed by the same node
through `product(by = mtor_on)` and `repress(of = mtor_on)`. Turn mTORC1 off and
the cell does not stop; it starts eating itself. At food 60 with the growth signal
at zero the amino acid pool settles at 70 and the protein is **gone** — the cell
ate itself while swimming in the stuff it is made of.

And **`aa` appears twice, in two roles**: as the `by` on the docking edge (a
signal, read and not spent) and as the *source* of the translation edge (a brick,
spent). The same pool is the message and the material, which is the thing about
leucine that a pathway diagram cannot draw.

The model added no rate law and no visual. What it exposed is in the deferred list
below.

## Reading a model that never settles

`equilibria`, `knifeEdge` and `fateScan` all ask *where does this come to rest*.
A limit cycle has no answer, and the cell-cycle clock and the calcium oscillator
rest nowhere. What carries their information is the shape of the loop.

```
orbit(model, "calcium")                  -> { kind, period, frequency,
                                              amplitude, min, max, mean, cycles }
orbit(model, "calcium", { pin: { ip3: 3 }, warm: 200, run: 400 })
```

`kind` is one of three, and no more until a model forces a fourth:

- **`rest`** — flat. The amplitude floor is relative, so a stock resting at 9.8
  and one resting at 0.02 are both at rest.
- **`oscillation`** — crosses its own mean twice or more. `period` is measured
  first-crossing to last over the interval count, interpolated between samples so
  it does not quantise to the substep.
- **`drift`** — moving, but it has not turned yet: a transient the observation
  window was too short to resolve. It is reported as drift rather than handed a
  period, because a period measured from half a turn is a fabrication.

**The amplitude floor is the whole reason this is not three lines.** A resting
stock still wobbles in the last bits of a float, and every wobble crosses the
mean; counting them reports a confident period for a trajectory standing still.
`calcium-decode` hits exactly this at `ip3 = 1.25`.

`fateScan` gains two options from the same pressure:

```
fateScan(model, "ip3", ["integrator", "follower"],
         { average: 150, orbit: "calcium" })
```

- **`average: T`** reads each readout as its **mean over a window** instead of
  its value at one instant. On a model that settles the two agree, which is why
  the default is still the snapshot. On a model that *oscillates* the snapshot
  reports where the clock happened to stop — and since the stopping phase marches
  with the sweep, the readout reads ON at a scattering of columns that is
  **aliasing dressed as a boundary**. `calcium-decode`'s fast readout swings
  0.00 → 3.34 over four time units at one pinned input; averaged, it correctly
  reads ON nowhere.
- **`orbit: "<node>"`** measures that node over the same window and hangs the
  result on each column, so a scan can report the **frequency** the readouts are
  being driven at rather than only the knob setting that produced it. When the
  signal is a rhythm, that is the real x-axis.

## How it runs (engine sketch)

Each step of the time loop:

1. For every `node`, sum the flows in (edges pointing at it) minus flows out
   (edges leaving it), each evaluated from its rate law and the current state.
   Then add each active reaction: compute its one shared rate and apply `±coeff·r`
   to every participant (inputs down, outputs up).
2. That sum is the node's rate of change. Nudge: `node += rate * dt`.
3. Clamp each node to its `range`.
4. Fire events: for each `event`, test its guard; on a false→true crossing apply
   its actions (the discrete resets), clamped to range.
5. `external` nodes are skipped — they supply or absorb but do not accumulate.
6. Repeat.

Cycles in the graph (a flow whose rate reads a node it feeds, directly or
through a loop) are the feedback loops; they are what require step-by-step
integration rather than one-pass evaluation.

---

## Not yet in the language (deferred until an example forces it)

- **`aux` — an algebraic node**, computed from others every step and never
  integrated. **Now the leading gap, and the only one forced twice**: *bone*, where
  strain is force ÷ bone, and *vo2max*, where the readout is Fick's product of two
  capacities. Neither value accumulates or has a timescale of its own; both are
  faked today as fast stocks, which works but invents a relaxation rate that means
  nothing and puts a bucket on the canvas that is not a stock. The first genuinely
  new *kind of node* the language has needed — and the design question it raises is
  whether `aux` gets its own rate-law vocabulary or reuses the existing one.
- **Time-varying inputs** on externals — the "dataset / busy-morning vs
  quiet-afternoon" scenario, which points at a model-vs-scenario split. Every
  external is presently a constant boundary. *bone* makes this acute: the real
  question is "what happens if I start lifting at 45", which is a step change
  partway through a run, not a different `init`. *vo2max* makes it worse still:
  its whole detraining story — two weeks off vs twelve — is a step change and
  cannot be told without one.
- **A shared budget across models.** Nothing stops *vo2max* from dialling intensity
  100 *and* volume 15, and nothing stops bone and vo2max from each claiming all of
  your week. Real training is bounded by recovery and by hours, and that bound is a
  conservation law rather than a preference. It is what would let a *set* of models
  answer "what should I do" instead of each answering "is more of me good" — and it
  is the first thing that would need models to compose rather than sit side by side.
- **Different clocks on the two arms of a turnover loop.** *bone* uses one
  resorption constant for both directions, but real bone is lost fast and regained
  slowly, and formation lags resorption by the months a remodeling unit takes to
  complete. Splitting the crew into a resorbing and a forming stage would give the
  lag — and that lag really is *a stock*, not a new operator.
  **Resolved in part, and the old advice here was half wrong.** This bullet used to
  end "which is worth knowing before anyone adds a `delay`", and for *bone* it still
  holds: a soft lag is a stock, and bone needs no new keyword. But *red-cell-cohort*
  found the case it does not cover. A **fixed-age** delay inside a feedback loop
  cannot be built from stocks at all — not because the chain is long, but because
  splitting the stock destroys the loop: no rate law reads a sum, so the sensor
  loses sight of the total it is supposed to defend. That forced `transit`. The rule
  the episode leaves behind is sharper than the old one: *a lag is a stock; an age
  is not.*
- **Orbit / fate detection** — classifying whether a trajectory rests, loops, or
  is latched. First piece landed: `fateScan` reads the latched on/off *combination*
  of a set of stocks as one input is swept (the French flag), with `{from:"lo"|"hi"}`
  tracing the two branches of a bistable switch's hysteresis.
  **Resolved, and the warning in the old text understated it.** This bullet used to
  end "still deferred: seeing an **oscillation** (the cell-cycle limit cycle), which
  a settle-and-read scan can't", and `orbit` now sees one: period, frequency,
  amplitude and a `rest`/`oscillation`/`drift` classification (see *Reading a model
  that never settles*). What the old wording missed is that a settle-and-read scan
  does not merely fail to see an oscillation — **it reports a confident wrong
  answer**, because the phase it stops at marches with the sweep and the resulting
  scatter looks like a boundary. That is a bug, not a gap, and it was live in
  `fateScan` from the day the French flag landed; `average` fixes it.
  Still deferred: `latched` as a *kind*. A latched stock reads as `rest` at a high
  level, which is true but says less than it could, and nothing yet forces the
  distinction — `calcium-decode` gets at it with `{from:"lo"|"hi"}` instead.
- **A boundary that knows which way it crossed.** `fateScan`'s `boundaries` scans
  for `!on[i-1] && on[i]` — an off→on transition — and returns `null` otherwise.
  Its own doc comment says so ("the input level where it first latches ON (null if
  never)"), so this is a stated limitation and not a bug; what the limitation
  assumed is that **every fate is a turn-on**, which was true of every model in the
  French-flag lineage. `bbb-import` is the first one whose outcome of interest turns
  **off**: sweeping its driver returns `{ synapses: null, leakage: 4.92 }`, and the
  `null` is for the readout the model is about. It is indistinguishable from *this
  readout never changed*, and the information is sitting in `columns` the whole
  time. The fix is small and non-breaking — report the direction, or carry a
  falling boundary beside the rising one — and the reason to wait is the naming:
  `boundaries` currently means one thing and would come to mean two.
- **A reading whose answer is a TIME.** Every reading in the language answers
  *where does this end up*: `equilibria` and `knifeEdge` find fixed points,
  `fateScan` settles and reads, `orbit` measures a rhythm. **None reports when
  something happened.** `bbb-import` is built on a published claim that is purely
  an ordering — the barrier stops importing *before* it leaks — and on its `ageing`
  pathway the quantities that state it (synapses fall at t = 152, leakage opens at
  t = 247, the gap is 95) are all hand-rolled in a loop in the test file. The gap
  between two events is also the therapeutic window, which makes it the most
  clinically interesting number in that model and the only one the language cannot
  say. Shape of the thing: given a trajectory and a set of nodes with lines, return
  the time each crossed and in which direction. **It is the third kind of reading,
  after settle-and-read and `orbit`, and the first that is about the path rather
  than the destination.** Note it subsumes the bullet above — a crossing has a
  direction — so the two should probably land together.
- **Addressing one of several parallel edges.** Two edges with the same source and
  destination share an id (`s->a`), and a `pathway` resolves every reference to the
  **first** of them. Listing `s->a` twice activates one edge twice and silently
  drops the other — a wrong model, with no error and no warning. `calcium-decode`
  hit this with a basal leak and a CICR release both running `store -> calcium`, and
  worked around it by giving the two fluxes distinct boundary sources (`leak` and
  `store`), which reads better anyway. The fix is a question about edge *identity* —
  names? ordinals? — and should not be invented without a model that the workaround
  fails.
- **An AND over nodes a flow does not consume.** `limiting` takes the minimum of a
  reaction's *consumed* inputs; `product` multiplies two nodes but is a product, not
  a bottleneck, and reads only two. A flow gated by two or more species it neither
  consumes nor produces — a complex that switches on only in the presence of both —
  has no single law, and `mtor-gate` builds it as two gates in series instead. That
  workaround is arguably the better model, because the cell does it in series too,
  so **this is a gap with a good workaround rather than a missing feature**, and it
  should not be filled until a model arrives where the serial form is wrong.
- **Multiple swappable visual views** of one model — only if the teaching tool
  wants "see the same model as buckets or as a phase portrait."
- Additional rate laws and visual primitives, added one at a time as real models
  demand them.
```
