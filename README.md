# era-designer

**A worldbuilding skill that argues back.**

Give it an era or a technology level — historical, contemporary, futuristic, any region — and it derives a self-consistent world, then produces visual assets you can render directly.

It is not a setting generator. It is a **gated process that rejects your setting** when it contradicts itself: a civilization with light-speed travel but zero-lag administration, a seabed city with skylights, a "magic world" whose renders show no recognizable sign of the source work.

---

## The problem it solves

The hard part of worldbuilding is not ideas. It is **ideas that contradict each other**:

- You declare light-speed ships, but administration still reacts in real time.
- You put a city underwater, but the buildings have open tops.
- You say "Harry Potter world", but a viewer cannot name the work from the frame.
- You promise ten objects, but clothing or transport is missing from the list.

This skill turns those contradictions into **checkable items**. Its core is not a knowledge base — it is a process that will fail your draft.

---

## Three ways to use it

| Mode | When | Gates | Deliverable |
|---|---|---|---|
| **A · Full** | Making a film or a game world | G0→G7 | Part A text + Part B assets + Part C derivation poster + signed checklists |
| **B · Light** (default) | You only want to test the direction | G0 + G1 + one line of G3 + G4 (ten objects) | One-page anchor, feature map, eight environment items, class-to-space mapping, ten-object table |
| **C · Render only** | Setting exists, images missing | G5 + G6 | Prompts, images, QC records |

**Before anything: ask six questions.** Most of all — *"when you say this setting, which layer do you mean: the ability, the imagery, or the institution?"* Three readings produce three completely different worlds. Ask, restate in three lines, wait for a nod.

That rule exists because of a real failure: "Harry Potter world" was read as "a world with magic", three renders came back with zero recognizable traces of the work, and all three were discarded.

---

## Seven gates

```
G0 anchor → G1 environment → G2 biology → G3 institutions → G4 objects → G5 prompts → G6 render → G7 delivery
 card 01      card 02         card 03        card 04          card 05       cards 06/07/07b/07c  card 08    card 09
```

The order is not negotiable: technology is decided by environment and biology; objects are decided by institutions and technology.

| Gate | Passes when |
|---|---|
| **G0 anchor** | Two switches set (source of capability, system boundary); feature mapping and **symbol list** filled; seven hard constraints listed |
| **G1 environment** | All eight items present, each stating what it determines; the five science questions answered in prose |
| **G2 biology** | Type chosen (evolved / known / constructed); if evolved, the twelve-ring origin chain + ≥3 retro rounds + complete trophic layers |
| **G3 institutions** | Every institution states *how it is implemented*; **two radii** computed (governance vs control) |
| **G4 objects** | Twelve categories scanned, **exactly ten** core objects, all four completeness tables filled |
| **G5 prompts** | Ten fields present; countable form + at least one connection sentence; zero negative or abstract words |
| **G6 render QC** | Six machine metrics against a per-shot-type reference, plus item-by-item visual check; user asked first |
| **G7 delivery** | **Three questions**: creativity ≥6 ／ recognizability (core symbols ≥1 per frame) ／ physical branch fully carried through |

---

## Repository layout

```
SKILL.md                    Main file: three modes, seven gates, fifteen principles, discipline
README.md                   This file
references/
  checklists.md             Index: which card to pick up at which step; required items; trigger table
  cards/                    13 working cards (each = fill-in tables + checkboxes + pitfalls)
    00-ask.md               Six questions before starting
    01-anchor.md            Switches, feature map, four-layer table, hard constraints
    02-environment.md       Eight items, discipline recipe, five questions
    03-biology.md           Origin chain, retro loop, trophic completeness, construct cost
    04-institutions.md      Rewrite table, two radii, class table
    05-objects.md           Twelve-category scan, pick ten, four completeness tables
    06-character.md         Character base table, multi-view rules, modern-face exclusion
    07-costume.md           Ten costume fields, near-synonym landmine table
    07b-scene-shot.md       Panorama five essentials, craft marks, text rules
    07c-object-shot.md      Multi-view, connection sentences, four layers of material
    08-image-qc.md          Machine metrics, visual checklist, three verdicts
    09-delivery.md          Three questions, deliverable list
  01-tech-baseline.md       Six-domain tech grading
  02-tech-graph.md          Capability prerequisites and consequences
  03-objects-lens.md        Four questions for objects, twelve categories, energy chain
  04-output-templates.md    Part A fields, Part C derivation-poster spec
  05-visual-assets.md       Part B fields, how to pick the ten
  06-bio-form.md            Six-step form derivation
  07-prompt-rules-nonearth.md  Default-package traps and vocabulary swaps
  08-science-coverage.md    33 disciplines, recipes by setting type
  09-retro-loop.md          Retro loop and five-discipline checklist
  10-origin-chain.md        Twelve-ring origin chain
  11-conflict-resolution.md Four-layer split and anti-patterns
  12-scope-and-branches.md  Two switches, five capability sources, closed systems, four magnitudes of change
  13-prompt-anatomy.md      Prompt training manual (ten fields, five failure classes, default-package master table)
  14-feature-elements.md    Read before you split: four questions, deletion test, symbol list, dual prototype
  15-hard-constraints.md    Seven hard constraints, opposite environments
  16-render-paths.md        Local ComfyUI vs cloud selection
  17-delivery-quality.md    The three delivery questions
  18-completeness.md        The four completeness tables
  19-image-qc.md            Machine metrics and self-calibrated thresholds
examples/                   23 real run logs, failures included
```

> **Language note — bilingual.** The body of every file is written in Chinese, because the skill was built for Chinese-language worldbuilding and many of its traps are Chinese-specific (a "交领长袍" defaults to a Japanese kimono; "五个字" defaults to the Five Constants). **Every one of the 56 files opens with an English summary** that states what the file is for and what it actually prevents, so the method is readable end to end in English even though the working text is Chinese.

---

## Examples

`examples/` holds real run logs, **including the failures and the rewrites** — not a portfolio.

| Folder | What it stress-tested |
|---|---|
| `00-silicon-qin` | Evolved branch, full derivation, non-carbon biology |
| `01-undersea-qin` | Closed system, known biology, full G0–G7 run, three-question acceptance |
| `02-island-qin` | Environment transplant (technology frozen, geography swapped), card-by-card Mode B walkthrough |
| `03-crossovers` | Dual prototype (Harry Potter, Naruto), rule-injection magnitude, symbol layer vs structure layer |
| `04-stress-and-audit` | Category coverage matrix, G2 deep stress, card-to-document duality audit |

**The value is in the failure sections:**

- "Harry Potter world" read as "a world with magic" → three renders, zero recognizable symbols, all discarded → produced the symbol-layer rule and the six opening questions.
- The undersea case chose "needs to breathe air" and forgot the air bladder → produced the four completeness tables.
- The ten-object list was missing a category twice (clothing, then transport) → confirmed that "at least one per clothing/food/shelter/transport" is a real constraint.
- Writing "five characters" produced 仁·义·礼·中·信 → produced "text is either written out in full or replaced by a mark".

---

## The fifteen principles (abridged)

1. **Ask before deriving.** One word, several readings — ask which layer.
2. **Read before deriving.** Extract the symbol layer and the structure layer, never just "the ability". If the work is unrecognizable once its core ability is deleted, you extracted a genre, not a work.
3. Settings are derived, not guessed; every result traces back to an upstream fact.
4. Biology and environment come first, not technology.
5. Technology decides *whether*; institutions decide *who*.
6. The more important something is, the lower-tech its medium; the more important, the more offline.
7. You may not cancel the premise (explaining away technology with ruins / lost arts / monopoly means there is no setting).
8. Feature outranks scientific principle — but the physical floor cannot be broken.
9. Features live in details, never in copied overall shapes.
10. Every visual claim traces back to an environmental or institutional cause.
11. **Blank space gets filled by the model's default package.** Name the shape, the count, the content — or it will.
12. Form determines recognizability; decoration only affects detail.
13. Derive the complete set: a chosen branch carries all of its consequences; each category needs both a *transposed* and a *newly born* version.
14. Deliverables must pass three questions: creativity, recognizability, physics.
15. Rules must be executable: written as checklists, submitted, sent back.

---

## Limitations

- **It will not invent your subject.** The input must be specific enough to derive from.
- **It is checklist-driven.** Skip the cards and quality falls back to vibes.
- **The rendering sections are model-specific.** Local ComfyUI and cloud Seedream were both measured, and their behaviours are recorded in `16`; a new model needs a new round of tests.
- **The default-package traps are Chinese-specific.** `13` §4.8 has the measured table.

---

## License

MIT. All settings in the examples are fictional.
