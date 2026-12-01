# anti-slop

A working system for keeping AI-assisted writing publishable under a real name. A rule set, a Python scanner that enforces the measurable half of it, and a Claude skill that runs the whole protocol on any writing request.

AI can take the effort out of shaping a piece of writing. It cannot decide what is worth saying.

## The two checks

A draft can pass one and fail the other.

**Voice** - does it sound like a person. Vocabulary, sentence rhythm, the structures models overuse.

**Substance** - does it say something only this author could say. Strip the byline and the company name. If it could belong to anyone in the field, it is not finished, and rewriting the sentences will not fix it.

Most anti-AI advice stops at voice. That is why so much humanized copy still reads as empty.

## Three barriers

| Barrier | What it catches | How |
| --- | --- | --- |
| 1. Mechanical scan | Machine fingerprints | `slopscan.py`, exits 1 on any blocking violation |
| 2. Cold audit | Emptiness | Eight questions, answered with quotes, ending PASS or REWRITE |
| 3. Sign-off | Everything else | Six boxes, checked by a person, not delegable |

## Install

### The scanner

```bash
git clone https://github.com/USER/anti-slop.git
cd anti-slop
python3 slopscan.py draft.txt
python3 slopscan.py draft.txt --strict
```

No dependencies beyond the standard library.

| Flag | Effect |
| --- | --- |
| `--strict` | Em-dash allowance to zero, markdown blocked. For resumes, cover letters, plain-text emails, DMs |
| `--profile profiles/acme.json` | Apply a client's declared exceptions |
| `--list-rules` | Print every rule id, its class, and the numeric defaults a profile can override |

Exit codes: `0` clean, `1` blocking violations, `2` invalid profile.

### The skill

```bash
cp -r skills/anti-slop-writing ~/.claude/skills/
```

It loads on any writing request and runs the intake, the rule set and the self-audit without pasting anything.

## Two classes of rule

**Integrity rules are absolute.** Nothing switches them off:

- no fabricated statistics, studies, quotes, anecdotes or client stories
- no claimed achievement, tool, metric or credential outside the real history
- no invented people from the banned-name list
- no model-markup leaks or chatbot UTM tags
- no flattery

A client asking to relax one of these is asking for help lying to their own audience, so the answer is no, with the rule named.

**Form rules can be loosened by declaration.** Vocabulary, rhythm, punctuation, formatting. A profile relaxes a named rule only with a stated reason, and the scan output then carries the audit trail: what was relaxed, by which profile, with the reason, and what would have been flagged.

```json
{
  "name": "Terse B2B",
  "relax": {
    "parataxis": "Register is deliberately clipped. Stacked short sentences carry the pressure, and merging them into flowing prose kills the close."
  },
  "params": { "burstiness_floor": 0.20 }
}
```

A bare `true` is rejected. If you cannot articulate why the voice requires it, you do not get the exception.

Em dashes and markdown survive any declaration in resumes, cover letters, plain-text emails and DMs. An em dash that breaks an applicant tracking system's parse is a delivery failure rather than a style position, so a voice profile does not get a vote on it.

## Layout

```
slopscan.py                         the scanner
docs/
  anti-slop-writing-guide.md        the full rule set and reasoning
skills/
  anti-slop-writing/SKILL.md        the Claude skill
profiles/
  example.json                      the declaration contract, worked
```

## On detection tools

None of this is about beating a detector. Pangram and GPTZero both beat random chance and neither is reliable enough to accuse anyone on. Perplexity-based tools flag non-native English writers disproportionately, which for a writer outside the US or UK selling into those markets is a professional risk rather than a theoretical one.

The lists rotate, too. "Delve" peaked in 2023 and fell off in 2025. The structural rules age better than the word lists, and the intake protocol ages best, because "did you put your own thinking in" does not depend on which model is current.

The guide has the full sourcing, including what is *not* evidence of AI writing, since false accusations drive away good writers.

## Licence

MIT - see [LICENSE](LICENSE).
