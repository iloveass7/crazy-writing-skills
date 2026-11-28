# crazyWritingSkills

An agent skill for Claude that writes, rewrites and reviews text using three pattern sets:

- **Signs of AI writing (A1–A108):** Wikipedia's field guide to patterns typical of AI chatbots, such as inflated significance, "-ing" tails, vague attribution, negative parallelisms, AI vocabulary by era, leaked chatbot markup and placeholder text.
- **Google's XYZ formula (X1–X10):** "Accomplished [X] as measured by [Y] by doing [Z]", with templates for resumes, contribution lists and headline results.
- **Scientific writing rules (S1–S67):** IMRaD, the hourglass, C-C-C, OCAR, ABT, the four-sentence and Nature abstracts, CARS, MEAL, PEEL, Toulmin, Heilmeier, Gopen and Swan's sentence rules, and evidence and integrity rules.

The skill repairs meaning before wording: it puts back the missing fact, number or source instead of only deleting buzzwords. Where a fact is missing, it leaves a visible placeholder rather than inventing one. It does not judge who wrote a text and is not a tool for passing AI detectors.

## Contents

```
SKILL.md                         Workflow, frame choice, conflict rules, output formats
references/ai-signs.md           A1-A108, ineffective indicators, signs of human writing
references/google-xyz.md         X1-X10
references/scientific-writing.md S1-S67
scripts/check_patterns.py        Lists candidate patterns with line numbers (standard library only)
evals/                           Three test cases in the claude plugin eval format
```

## Install

**Claude Code:** copy the folder to `~/.claude/skills/crazy-writing-skills/` for all projects, or `.claude/skills/crazy-writing-skills/` inside one project.

```bash
git clone https://github.com/iloveass7/crazy-writing-skills ~/.claude/skills/crazy-writing-skills
```

Then ask Claude to review or rewrite some text, or type `/crazy-writing-skills`.

**Claude.ai:** zip the folder (without `evals/`) and upload it under Settings, Capabilities, Skills.

## Pattern checker

```bash
python scripts/check_patterns.py draft.md paper.tex
```

It reports candidates by pattern ID, with counts and line numbers. It gives no score or verdict: many hits are correct uses, such as "robust standard errors" or a real "rather than" contrast, and most patterns can't be found by regex at all.

## Tests

```bash
claude plugin eval . --allow-tools Write,Edit,Bash
```

In one run per test (November 2026), the skill passed 9 of 9 checks and a run without it passed 8 of 9. The clearest difference was that the version without the skill invented two claims in an abstract rewrite. That is a small sample, not a benchmark.

## Sources and credits

- **AI-writing signs:** paraphrased from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), with its [Style](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Style), [Markup](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing/Markup) and [Comments](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_use_in_comments) subpages, by Wikipedia contributors (WikiProject AI Cleanup), read 25 November 2026, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes: condensed, reorganized, numbered, and "Fix" notes added.
- **XYZ formula:** Laszlo Bock, "My Personal Formula for a Winning Resume", LinkedIn, 29 September 2014.
- **Scientific writing:** each rule links its source in `references/scientific-writing.md`, including Mensh and Kording (2017), Gopen and Swan (1990), Swales' CARS model, Nature's formatting guide, Schimel's *Writing Science*, Olson's ABT, Peyton Jones and DARPA's Heilmeier Catechism. Rules marked † rest on secondary sources; check the originals before citing them.

## License

[CC BY-SA 4.0](LICENSE), as required for material adapted from Wikipedia. Reuse with credit and share changes under the same license.
