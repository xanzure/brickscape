# BrickScape: case study

How I built an MCP server that grounds AI agents in verified data and hard physical rules,
what I traded off along the way, and how I measured whether it worked.

## TL;DR

- **Problem:** ask an AI for a LEGO model and it confidently returns parts that don't exist,
  colours LEGO never made, bricks pushed through each other, and parts floating in mid-air.
  None of the plain-model builds in my benchmark could actually be built.
- **Approach:** a headless "context layer". The model only describes *intent*. BrickScape owns
  the facts (~65,000 parts, ~115,000 part/colour combinations, real part geometry and
  connection points) and the rules, and refuses to call anything valid that fails a strict
  physical check.
- **Result:** on 6 benchmark briefs, scored by independent judges with position-swapped
  rounds: **6/6 buildable vs 0/6**, **8.9x cheaper**, **7.9x faster**, and better on accuracy
  (8.2 vs 4.2 out of 10) and looks (7.4 vs 4.8).
- **Shipped:** on PyPI with signed provenance, in the official MCP registry, on Glama,
  mcpservers.org and mcprush (security grade A). Releases are automated from GitHub, and
  CI runs on Python 3.10 and 3.12. About 8,400 lines of Python and 41 tests.

## 1. The problem

Language models are good at turning a vague request into a plan, and bad at constraints they
can't see. LEGO makes this painfully clear, because every constraint has a yes-or-no answer:

| Question | Ground truth |
|---|---|
| Does this part exist? | the LDraw library and Rebrickable's catalog |
| Is it made in this colour? | Rebrickable's element table (part + colour = a real element) |
| Do two parts overlap? | the parts' 3D meshes |
| Is every part held by something? | typed connection points (studs, bars, clips, pins...) |

A model writing a LEGO file by hand has to get all four right for hundreds of parts, from
memory, with coordinates in a unit system (LDraw units) it can't check. It usually doesn't,
and it can't tell.

That makes LEGO a good test bed for a general question: **how do you make an AI agent's
output correct, not just plausible, when the domain has hard rules and a large set of facts?**

## 2. The core idea: plan, don't place

Instead of letting the model write coordinates, BrickScape splits the job:

```
AI client ──JSON plan──▶ compile ──▶ repair ──▶ validate ──▶ .io file, renders, parts list, instructions
 (intent)                 (BrickScape owns the facts and the rules)
```

- The **model** writes a short plan: `hill` here, `path` there, `tree` by the stream, with
  areas in studs.
- The **compiler** turns each operation into real parts using generators built on real building
  techniques (hollow frames, leaning cliff faces, leaves seated on studs).
- **Repair** removes what can't be fixed and recolours what can.
- **Validation** is strict, and every report says what was changed and what was *not* checked.

The engine is **headless**: no interface of its own. The same code runs behind any MCP client
(Claude Code, Claude Desktop, Glama's inspector), a command line (`brickscape build`,
`brickscape check`) and a Python API. The model's client is the interface.

## 3. Key decisions and trade-offs

### Intent-level plans vs. letting the model place parts
- **Chose:** operations like `hill`, `water`, `tree` with areas in studs.
- **Gained:** correctness and cost. A plan is about 1 KB, where a hand-written model is
  hundreds of lines of coordinates. Most of the 8.9x saving comes from the model not doing
  geometry in its head.
- **Gave up:** expressiveness. The generators cover landscapes, not buildings or vehicles.
- **Escape hatch:** `brick` and `ldraw` operations take exact parts, and they go through the
  same checker, so nothing skips validation.

### Real geometry vs. bounding boxes
- Bounding boxes are fast but wrong for LEGO: studs sit *inside* the part above, and a leaf's
  box overlaps everything around it.
- **Chose:** ray-cast each part's mesh into columns of solid boxes 1.25 LDU wide (hollow
  undersides stay hollow). Parts clash if they overlap by more than 0.8 LDU. Leaves get 4 LDU
  of tolerance, because real leaves bend.
- **Cost:** this is far slower than a box test. Fixes: cache each part's solid on disk, and
  check box-against-box first so the expensive test only runs on near misses. The box
  prefilter alone made the collision check **25x faster**.

### Repair vs. reject
- Rejecting every imperfect build gives the model nothing to act on. Silently "fixing"
  builds hides problems.
- **Chose:** repair only what's safe:
  - remove loose or clashing parts that nothing else depends on;
  - remove parts past the board edge;
  - move impossible part/colour pairs to the nearest real colour, measured by perceived
    colour distance (CIELAB), not RGB.
- Every change is listed in the report.
- The report also states what is *not* checked (gravity, clutch strength), so "valid" never
  overclaims.

### Pluggable part sources
- LEGO isn't the only brick maker. Every check runs against a **part source**: a small class
  with four methods (`resolve`, `colours`, `price`, `substitute`).
- Official LEGO is the default. GoBricks adds its own colours and prices.
- The same build can be valid for one company and not the other. That's by design: the facts
  are scoped to what that user can actually buy.

### Don't bundle third-party data
- The LDraw library, the LDCad connection data and Rebrickable's tables have their own
  licences and update cycles, so they're downloaded at setup instead of shipped.
- **Cost:** a slow first run, which broke hosted directories that start the server straight
  away.
- **Fix:** the server starts setup in the background on first launch, and tools give a clear
  error until the data is ready.

### A strict schema vs. client compatibility
- Plans are validated by typed models, one per operation, so an error names the exact field:
  `ops.2 (tree).size: Input should be 'small', 'medium', ...`.
- The first version published that schema with JSON `$ref`s, which some MCP clients couldn't
  resolve.
- **Chose compatibility:** the `build` tool takes the plan as a JSON string, and the full
  schema is published separately as a resource. It's less elegant but works everywhere.

## 4. Measuring it: the benchmark

Saying "it's better" isn't enough, so I built a benchmark harness (`bench/run.py`).

**Setup:**
- 6 briefs: 3 broad ("a forest clearing with a stream") and 3 constrained ("16x16, one large
  tree, under 250 parts").
- Each brief is built by two fresh, isolated agent sessions, with and without BrickScape.
  Both get the same requirements, no memory and no project instructions.
- Both outputs go through the **same** renderer (four fixed camera angles) and the **same**
  strict checker.

**Scoring, in three separate categories, because "better" means different things:**
- **Efficiency** is measured, not judged: cost and wall-clock time.
- **Accuracy** is judged: does it deliver the brief and keep its limits? The judge sees renders
  plus measured facts (part count, colours, checker results).
- **Looks** is judged from the renders alone.

**Controls:**
- Each judged category runs **twice with A and B swapped**, so a judge's preference for the
  first or second option can't decide it. Win both = win, split = tie.
- The harness resumes after usage limits, and doesn't save judge rounds that were cut off.
- I started with 16 prompts and cut to 6. Plain-model builds took up to 45 minutes each, and
  6 diverse briefs answered the question.

**Results (run v1):**

| | BrickScape | plain model |
|---|---|---|
| buildable (passes strict checker) | **6 / 6** | 0 / 6 |
| total cost, 6 builds | **$2.06** | $18.35 |
| total time, 6 builds | **21.5 min** | 170.5 min |
| accuracy (W-T-L, avg score) | **5-1-0**, 8.2 | 4.2 |
| looks (W-T-L, avg score) | **5-1-0**, 7.4 | 4.8 |

The two ties were fair calls, and I kept them in. On the cliff brief, one judge felt
BrickScape's rock spread over the whole board instead of forming a wall along the back. That
became a design rule in the agent skill (`skills/brickscape/SKILL.md`), so the benchmark fed
straight back into the product.

## 5. What went wrong, and what it taught me

- **The checker found my own bugs first.** Run on my earlier generators, it found 89
  intersecting part pairs in a terraced hill and 63 in rolling hills. I rewrote plant and rock
  placement to check fit as each part goes down: try turning a part about its stud, and leave
  it out if no turn fits. That took them to 9 and 13, and repair handles the rest.
  *Lesson: build the strict checker before the generator, not after.*
- **"What counts as ground?"** Boards that aren't multiples of 16 get a plate floor instead of
  baseplates, and the checker flagged the whole floor as loose. The fix was a real definition:
  parts resting on the table are roots. That also means a single-layer floor isn't really one
  piece, so floors are now two crossed layers. *Lesson: a validator's edge cases are usually
  unstated assumptions about the domain.*
- **A one-character geometry bug.** Operations claimed the cells they covered using the wrong
  entry of the rotation matrix, so later operations could land on earlier terrain's overhangs.
  The renders mostly looked fine, which is exactly why this kind of bug survives.
- **Shipping is its own engineering problem.** Getting listed on Glama surfaced four separate
  failures:
  - the schema's `$ref`s;
  - a console script that couldn't be launched in their container;
  - data missing on first start;
  - a 403 from the LDraw site, which blocks Python's default user agent.

  Each was invisible locally. I added a sandbox test that installs from PyPI or GitHub into a
  throwaway home folder and exercises every tool over MCP, like a brand-new user.
- **Security scans read code literally.** mcprush graded the first release B. The cause was a
  `pickle.load` on the collision cache: harmless here, but pickle can run code if the file is
  ever tampered with. Switching the cache to plain numpy arrays (`allow_pickle=False`) took it
  to **A**. *Lesson: prefer data formats that can't execute, even for "internal" caches.*

## 6. Shipping and operations

- **Releases:** publishing a GitHub release builds the package, checks that the tag matches
  `pyproject.toml` and `server.json`, uploads to PyPI with trusted publishing (no stored token,
  signed provenance), then publishes to the official MCP registry via GitHub OIDC.
- **CI:** tests on Python 3.10 and 3.12, with cached part data so runs stay fast.
- **Distribution:** PyPI, the official MCP registry, Glama, mcpservers.org and mcprush; a
  one-line installer; and an agent skill file that teaches an agent the workflow and the design
  rules that scored well.
- **Tool design for agents:** every tool has a title, read-only hints and a description that
  says when to use it, what it returns and which files it writes. Agents choose tools from
  these descriptions, so they're part of the product.

## 7. What I'd do next

- **Hosted endpoint:** a remote HTTP version, so clients connect by URL with nothing to install.
  The search, build and check tools don't need Blender; only rendering does.
- **Data freshness:** stamp every report with the catalog version and date, and refresh on a
  schedule. A grounding layer is only as good as how current its facts are.
- **Physics:** gravity and clutch-strength checks, the two things "valid" doesn't cover today.
- **Reference benchmark:** the photo-recreation prompt is written but wasn't in run v1.

## 8. The pattern beyond LEGO

The idea isn't specific to bricks. Any domain where an agent has to be **correct** rather than
**plausible** has the same shape:

1. a large body of facts the model can't hold reliably (parts and colours here; companies,
   contacts or products elsewhere);
2. rules with a definite answer (physics here; data permissions, freshness or business rules
   elsewhere);
3. a client that should only express intent.

The recipe carries over: put the facts and rules behind a headless interface the agent can
call, validate everything that leaves it, be explicit about what was changed and what wasn't
checked, and measure the difference against the model on its own.
