# Strombild

**A code-first language for stocks and flows that run.** Describe a system as
quantities that accumulate and flows that move between them; the same source is at
once the **model**, the **runnable simulation**, and the **diagram**.

*Strom* (current/flow) + *Bild* (picture): the picture of the flow.

![The Strombild runner on the mitochondria model: source on the left, the live stocks-and-flows diagram on the right](screenshot1.png)

*The runner on the `mito-demand` model: the source on the left is at once the model,
the running simulation, and the diagram on the right. ATP synthase is a two-substrate
motor drawn as a spinning hub — it turns at the pace of the scarcer feed, so starving
either the proton dam (`reservoir`) or the ADP queue stalls it. Edit the source and it
re-runs.*

```
node tub : range(0, 50)               # a stock that holds water
external tap                           # a boundary source
external drain                         # and a boundary sink
tap -> tub   : constant(c = 4)         # inflow: 4 units/sec
tub -> drain : proportional(k = 0.1)   # a leak proportional to depth
```

Open `index.html` in a browser, pick an example, and press play — the graph runs
forward and the picture moves. No build step, no dependencies.

## What makes it different

A model is a **graph**: nodes are stocks (things that accumulate), edges are flows
(things that move stuff between stocks), and every edge carries a **rate law** that
says how fast it flows. The engine walks the graph forward in time, one small step
at a time, accumulating flows into nodes. That walk *is* the simulation — there is
no separate "solver file" to keep in sync with the picture.

Because the same text runs and draws, it stays honest: you can't have a diagram
that disagrees with the model, because they're the same thing.

### Pathways — composition as a first-class thing

Most stocks-and-flows tools hand you one monolithic model. Strombild makes the
*composition* of the graph something you can name and switch. A `pathway` lights up
a chosen subset of edges:

```
pathway leaky_tub : faucet->tub, tub->drain
```

The full graph can carry more edges than any one pathway uses; select a pathway and
only its subset runs — select none and everything does. **Edges carry behavior;
pathways carry composition.** So alternative regimes live in the *same* source and
toggle from a dropdown instead of being forked into separate files: a feedback loop
with vs. without one term, a factory running two competing recipes, a mechanism you
want to compare against its own absence. It doubles as the honest way to switch off
part of a model without deleting it — the "what if this pathway weren't here?"
question, answered by picking a different option rather than editing the source.

## Two channels: definition and visual

Every line has two optional annotation channels with the same grammar
`marker name(params)`:

- **`:` — definition.** What the thing fundamentally *is*. On a node, its range;
  on an edge, its rate law.
- **`@` — visual.** How it's *drawn*. A bucket filling with water, a pipe, a
  spinning rotor whose RPM tracks the flow.

Strip every `@` and the model still runs and is complete. Read every `@` and you
have the full rendering. They live on the same line as the thing they describe, so
they never drift apart.

```
node atp : range(0, 100) @ bucket(fill = dots)      # runs the same without the @
reservoir + adp -> atp : limiting(k = 2) @ rotor     # an AND-gate drawn as a motor
```

## The model is also analyzable

Because a model is a small, declared system, the language can reason about it
without you running the clock by hand:

- `equilibria()` / `knifeEdge()` — find the fixed points, and the tipping point
  between them, by scanning net rate.
- `fateScan(model, input, [readouts], {from})` — sweep one input across its range
  and report which stable state each readout latches into. `from: "lo" | "hi"`
  traces the two branches of a bistable switch's **hysteresis**.
- `orbit(model, node)` — for a model that never settles: period, frequency,
  amplitude, and whether the trajectory is at `rest`, in an `oscillation`, or
  still in `drift`. The three analyses above all ask *where does this come to
  rest*; a limit cycle has no answer, and this is how you read one instead.

All four answer *where does this end up*. **None of them answers *when*** — see
`bbb-import`, whose claim is that one failure precedes another, and whose timing
has to be computed in a loop outside the language. And `fateScan`'s boundary
detection is **one-directional**: it reports where a readout latches ON, and
returns `null` for one that starts on and goes off.

A `threshold = auto` visual draws the *computed* knife-edge, so the picture can
never drift from the math.

## Quick start

```bash
./serve.sh                 # static server on localhost
# then open http://localhost:8000/index.html
```

Or open `index.html` directly. Run the tests (zero dependencies, Node's built-in
runner):

```bash
node --test
```

## What's in here

| Path | What it is |
| --- | --- |
| `strombild.js` | The **core** — parser + forward-Euler engine + layout + analysis (`equilibria`/`knifeEdge`/`fateScan`). No DOM. Runs in the browser (`window.Strombild`) or Node (`require`). The only place the language semantics live. |
| `strombild-render.js` | The **renderer** — draws the graph on a canvas: buckets that fill, pipes that flow, rotors that spin at the flow rate. Pure rendering over the core. |
| `strombild.md` | **The language reference** — full grammar, every rate law and visual, and the worked examples that forced each feature. Start here to go deep. |
| `strombild.test.js` | Node test suite. Covers the parser, engine numerics, analysis, and that the example models parse clean. |
| `index.html` | The **playground** — editor, live validator, canvas, examples menu, play/speed controls. |
| `player.html` | An embeddable **viewer** — `player.html?model=<name>.strombild[&play][&pathway=NAME][&editor=0]`. |
| `french-flag.html`, `french-flag-bistable.html` | Dedicated **fate-map** pages built on `fateScan` — one morphogen gradient read into three cell fates. |
| `examples/*.strombild` | Example models, from a leaky tub to bistable switches to physiology. |

## Examples worth opening first

- `examples/tub1.strombild` / `tub2.strombild` — a leaky tub. The baseline: one
  stock, one inflow, one leak.
- `examples/cafe.strombild` — a café that settles either empty or packed, with a
  tipping point between: bistability from a single `hill` inflow.
- `examples/gene-express.strombild` — a self-activating gene: the *same* bistable
  switch, wearing biology's clothes.
- `examples/french-flag.strombild` — one gradient + two thresholds → three fates.
- `examples/calcium-decode.strombild` — the cell-cycle ring feeding the french-flag
  latch: an oscillation read against a threshold. Two readouts watch the same
  calcium and differ only in their leak rate, so one can see **frequency** and the
  other only spike size — and the resting membrane potential halves the frequency a
  cell demands before it commits. The first model whose input to a threshold is a
  rate rather than a level.
- `examples/bbb-import.strombild` — the blood–brain barrier as a selective
  **importer** rather than a wall with holes, after a 2026 mouse paper in which
  the barrier stops importing a protective protein *before* it starts to leak.
  It cost the language **no new rate law** — it is `iron`'s hepcidin/ferroportin
  gate with the organs changed — and it is the first model whose content is the
  **order** of two events rather than where anything comes to rest. Both gaps it
  found are readings, and both are pinned by failing-on-purpose tests.
- `examples/mtor-gate.strombild` — the cell asks **two** questions before it builds
  anything, and the answer is an AND the language cannot declare in one line. Built
  as two gates in series; translation and autophagy are two edges running in
  **opposite directions between the same pair of stocks**, governed by the same node
  through `product` and `repress`. Starve either input and net protein flux is
  negative at every setting of the other.
- `examples/mitochondria.strombild` — producer → buffer → consumer, with the proton
  flux drawn as a spinning rotor (RPM ∝ flow).
- `examples/blood-pressure.strombild` — the baroreflex as stocks and flows: the
  mechanism, not just the number on the cuff.

- `examples/erythropoiesis.strombild` and `erythropoiesis-pv.strombild` — the red-cell
  loop (kidney → EPO → marrow → red cells → kidney), and polycythemia vera as the same
  model with one edge's dependency on EPO deleted: high red cells, low EPO, a
  phlebotomy sawtooth. The molecular end of the same story is in `../Schaltwerk`.
- `examples/hes7-clock.strombild` — **the clock whose pendulum is a length of
  non-coding DNA.** Hes7 represses its own transcription; written as instant
  feedback it is a thermostat, and with the ~19 minutes its introns take to
  transcribe it is the segmentation clock that cuts the body into vertebrae. The
  two pathways are the two mice from the 2011 experiment: with the delay line,
  `orbit` reports an oscillation at 117.8 minutes; with it bypassed, rest. Sweep
  `transit` and the period moves about 1.2 minutes per kilobase of intron — with
  a floor below which there is no rhythm at all.
- `examples/red-cell-cohort.strombild` — the same loop with red cells cleared by
  **age** instead of by chance (`transit(120)` + `expire()`). An anemia corrected
  today comes back as an echo in four months, because the cohort that fixed it dies
  all at once. The memoryless version cannot show this at any parameter value.
- `examples/mg25-dial.strombild` — a collaborator's claim that magnesium-25 speeds
  up red-cell production, built as a **dial** rather than argued about. It reports
  what the claim would have to be worth: diet cannot reach the noise floor of a
  hematocrit even granting the claim in full, while an enriched supplement predicts
  a measurable effect. A worked example of making a claim cost something.

## Embedding

A viewer loads any example by name; a bare filename resolves against `examples/`:

```html
<iframe src="player.html?model=cafe.strombild&play" width="100%" height="720"
        frameborder="0"></iframe>
```

Add `&editor=0` to hide the source panel, `&pathway=NAME` to run a named subset of
edges, `&speed=5` to set the rate.

## Design rule

Add a feature — a rate law, a visual, a keyword — only when a real model forces it.
Never speculatively. Each example is expected to expose the next gap, and ships as a
runnable model with tests, so the regression net grows with the language.

---

Strombild is one of a family of little languages that render biology as
engineering. The full design story lives in [`strombild.md`](strombild.md).
