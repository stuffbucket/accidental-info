# Plan: An Accidental Guide to… So You Have a Yeti

Slug `so-you-have-a-yeti`. Collection Around the house (a yeti arriving is a domestic
emergency). Builder copied from `drafts/chirping-smoke-detector/` with `new_guide.py` (grey
blocks, callouts, packed entries, no drawn diagram). Target under 1,100 printed words, about
7 pages. Real-world facts only from `sources.md`.

## The reader

A ten-year-old who has just found this booklet as one stop on a scavenger hunt, and who is
being told, with a straight face, that they now own a yeti. They read well, like true facts
that sound made up, and will notice if the guide talks down to them. They have read no other
Accidental Guide and need none.

## The question

What do I do now that I have a yeti?

## The answer, in order

1. A yeti is a large, hairy creature from the stories of people who live in the Himalaya.
   Nobody has ever proved one is real, so an owner has something no scientist has.
2. On day one it needs a name, a cold den, food it would find in the mountains, a brush and
   someone to keep its footprints secret.
3. Each of those parts comes with a real fact: what people call yetis, where they're said to
   live, what bears there eat, what scientists found when they tested "yeti" hair, and why
   footprints in snow look bigger than they are.
4. Is it really a yeti? Every sample tested so far turned out to be something else. That
   proves nothing about the one you have.

The care advice is pretend, told deadpan. The facts it hangs on are real and sourced.

## Key concepts

Five. Each has an entry and a filled tile. Families matched by analogy, as in the other
household guides.

| No. | Part | Key | Family | Colour | Meaning (draft) |
|---|---|---|---|---|---|
| 01 | Name | Nm | Dm decisions people make | pink | What you call your yeti, and what people in the Himalaya and elsewhere call yetis |
| 02 | Den | Dn | Us things it uses | red-orange | The cold, quiet place a yeti sleeps |
| 03 | Food | Fd | Us things it uses | red-orange | What a yeti eats, modelled on what Himalayan bears eat |
| 04 | Fur | Fu | Wr things you write down | purple | The shaggy coat, and the hairs scientists have tested |
| 05 | Footprints | Fp | Nu numbers and claims | blue | The big tracks a yeti leaves, and why tracks in snow grow |

Plain words, no tile: yeti, Himalaya, Sherpa, bear, scientist, snow.

Checked on 15 December 2026 against `list_concepts.py`, `registry.json`,
`collections.json` and every builder: none of Nm, Dn, Fd, Fu, Fp is in use or reserved.
Household guides aren't in `registry.json` (as with the other household drafts).

## Pages

| Page | Section | What it does | Words |
|---|---|---|---|
| 1 | front matter | Cover, five tiles | 40 |
| 2 | `{#why}` What is a yeti? | Two short paragraphs, then Term / Meaning on a grey block | 170 |
| 3 | `{#fit}` What does it need first? | One paragraph, a grey Step / What to do block, one callout | 160 |
| 4–6 | `{#entry}` × 5, packed two to a page | Identify by, What, So what; field marks; Confused with | 5 × 110 |
| 6 | `{#apart}` Is it really a yeti? | Three-column grey table Found / Turned out to be / What it means; one closing sentence | 120 |
| 7 | `{#sources}` Sources | About 6 to 8 sources | 100 |
| | | Total | about 1,100 |

## Entries

Field mark labels, the same on every entry: Needs, Watch for.

| Entry | Identify by | Confused with |
|---|---|---|
| Name | What you call it when it comes when called | Bigfoot |
| Den | The coldest, quietest corner you have | Cave (or another real-place pairing from sources) |
| Food | Whatever goes missing from the kitchen | Yak |
| Fur | Long, shaggy, everywhere | Bear fur |
| Footprints | Big, bare, in a line | Melted bear tracks |

## Cross-references

None. It builds on no other guide.

## Builder changes

- `build_guide.py`: `PART_FAMILY` and `NAME2MONO` for the five parts.
- `content.py`: voice comment for a ten-year-old reader and the make-believe rule.
- `README.md`: copied-from line and the Confused with example.
