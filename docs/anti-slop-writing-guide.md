# The Anti-Slop Writing Guide

Oct 14, 2026 · Juan Miguel Cajayon

AI can take the effort out of shaping a piece of writing. It cannot decide what is worth saying. This guide is the working system for keeping that line: an intake protocol so drafts start from your thinking, a rule set that strips the machine fingerprints, and three verification barriers that run before anything goes out under your name.

## How this works

There are three pieces. The skill is the engine: once saved, it loads on any writing request and runs the protocol without you pasting anything. The scanner and its client profiles are the enforcement, and that's the part carrying an audit trail. This guide is the reference you read, argue with, and hand to anyone else on the team.

One rule governs both. **Two separate things get checked, and a draft can pass one while failing the other.** The first is voice: does it sound like a person. The second is substance: does it say something only you could say. Most anti-AI advice stops at the first, which is why so much "humanized" copy still reads as empty. A draft that sounds conversational while saying nothing is still slop.

The practical test for substance is blunt. Strip the byline and the company name off the piece. If it could belong to anyone in your field, it is not finished, and no amount of rewriting the sentences will fix it, because the problem is upstream of the sentences. Asking an AI to make something "more personal" cannot supply an experience you never gave it.

A note on the arms race, since it is worth being honest about: every list in this guide can be fed back into a model as a constraint, and will be. Detection tools have real error rates, flag non-native English writers more often, and do worse than heavy LLM users at spotting generated text. So none of this is about beating a detector. It is about producing work that earns the reader's time, which happens to also be the only durable way to not get flagged.

## How it layers over a brand voice

This sits on top. It doesn't decide structure and it doesn't decide voice, it vetoes. Three layers, and knowing which one owns a decision is what stops the system fighting itself.

| Layer | Decides | Examples |
| --- | --- | --- |
| Structure | The shape of the piece | O'Leary cold email, SEO/AEO blog, LinkedIn post, nurture sequence |
| Voice | How it sounds | A client's brand voice, a named person's register |
| Anti-slop | What must never appear | This system |

The layer runs last and has veto power, with one exception built into the design.

### Two classes of rule

**Integrity rules are absolute.** No client, no brand guide, no voice profile can switch them off. No fabricated statistics, studies, quotes, anecdotes or client stories. No claimed achievement, tool, metric or credential that isn't in the real history. No invented people from the banned-name list. No model-markup leaks or chatbot UTM tags. No flattery. And the piece has to contain something only that brand could say.

A client asking to relax one of these is asking for help lying to their own audience. The answer is no, with the rule named.

**Form rules default to the layer and can be loosened by declaration.** Vocabulary, rhythm, punctuation, formatting. A client voice profile can relax a named form rule if it gives a reason, and the scan then reports what was relaxed and why. An undeclared deviation is still a violation.

The distinction matters because some brand voices legitimately break these rules. A blunt cold-outbound register uses exactly the stacked short sentences the layer bans, and that terseness is the whole point of the register. A style guide may mandate Title Case headings. Those are real style positions, and the system should accommodate them once, in writing, rather than arguing about them on every draft.

### The declaration contract

A relaxation is a decision the client makes once and writes down. It is never a judgment you make per draft because the copy reads better that way.

Each one needs a reason you'd defend to the client, because the reason you type is what shows up in every future scan report. A bare `true` is rejected. If you can't articulate why this voice requires it, you don't get the exception.

```json
{
  "name": "Terse B2B",
  "relax": {
    "parataxis": "Register is deliberately clipped. Stacked short sentences carry the pressure, and merging them into flowing prose kills the close."
  },
  "params": { "burstiness_floor": 0.20 }
}
```

Run it with `--profile profiles/acme.json`. The scan output then carries an audit trail: which rules were relaxed, by which profile, with the stated reason, and what would have been flagged.

### Where channel beats voice

Two form rules survive even a declaration, in resumes, cover letters, plain-text emails and DMs: em dashes and markdown. Run with `--strict` and the scan refuses the override, says which profile asked for it, and keeps blocking.

That isn't the layer being stubborn about style. An em dash that breaks an applicant tracking system's parse, or an asterisk that renders as a literal symbol in someone's mail client, is a delivery failure. Channel constraints aren't style positions, so a voice profile doesn't get a vote on them.

## Before you write: the intake

Never hand over a bare topic. "Write a post about company pages" gives the model almost nothing of you, so it fills the gap with the statistical average of everything ever written about company pages. That average is what slop is.

Five things go in before a draft comes out.

**What prompted this.** What happened, what someone said, what you noticed. Rough is fine; dictate it if typing slows you down.

**The point, in one sentence.** Not the topic. The claim. "Company pages" is a topic. "Half the pages I assess describe an offering that contradicts the company's own website" is a point, and it hands the model a particular problem to work on.

**What the reader gains that they can't get elsewhere.** If the honest answer is "a general overview," stop. That piece will be slop however well it is written.

**Who the reader is.** One person, named or described. Not a segment, not "founders and marketers," not "whether you're a startup or an enterprise."

**Two or three samples of your own writing** that you still like, plus a sentence on what matters about them. The sayings you use. The words you'd never use however impressive they sound. How formal you get, and with whom.

Then at least one of these, or the piece is interchangeable:

| Contribution | What it looks like |
| --- | --- |
| Observation | Something you noticed in your own work, with enough context to be useful |
| Judgment | How you read a situation, including where you're uncertain |
| Example | A specific case that illustrates the point |
| Distinction | When the usual advice applies, and when it doesn't |
| Consequence | What the reader can do differently, and why |

One well-developed contribution is enough. Five thin ones are not.

The last piece of the intake is permission to interrupt. Tell the model to ask rather than guess: *if something essential is missing, ask me one focused question and wait; do not invent experiences, client stories, findings or opinions.* Without that instruction, a gap gets filled with something plausible, and plausible invented specifics are worse than honest vagueness because they're harder to catch.

## The banned lists

These words are statistically overrepresented in model output compared with human writing. One appearing is coincidence. A cluster is a signature.

### Tier 1: rewrite the sentence

These almost never turn up in casual human prose. If one appears, the sentence around it is probably machine-shaped too.

| Word | What a person writes |
| --- | --- |
| delve | dig into, look at, examine |
| utilize | use |
| leverage | use, take advantage of |
| facilitate | help, enable |
| elucidate | explain, clarify |
| embark | start, begin |
| endeavor | effort, try |
| encompass | include, cover |
| multifaceted | complex, varied |
| tapestry | describe the actual thing |
| testament (a testament to) | shows, proves |
| paradigm | model, approach |
| synergy | delete the sentence and start over |
| holistic | whole, complete |
| catalyze / catalyst | trigger, cause, spark |
| juxtapose | compare, contrast |
| realm | area, field, domain |
| myriad | many, lots of |
| plethora | many, a lot |

### Tier 2: fine alone, fatal in clusters

Three or more in one paragraph means rewrite the paragraph.

robust, comprehensive, seamless, cutting-edge, innovative, streamline, empower, foster, enhance, elevate, optimize, scalable, pivotal, crucial, intricate, profound, resonate, underscore, harness, cultivate, bolster, galvanize, cornerstone, game-changer, landscape, ecosystem, vibrant, meticulous, showcase, boasts, garner, interplay, nuanced, transformative, unlock, navigate (figuratively).

Two of these deserve a special note because they are recent arrivals. **Quietly** and **grounded** turned up in mid-2026 model output and now carry the same signal "delve" carried in 2023. Literal uses are fine; "quietly powers," "quietly reshaping," and "grounded in" are not.

### Tier 3: filler, delete on sight

| Phrase | Fix |
| --- | --- |
| It's worth noting that / It's important to note | State the thing |
| Importantly, / Notably, / Interestingly, | State the thing. If it's interesting, they'll notice |
| Let's dive in / Let's explore | Start with the content |
| In this section, we will | The heading already said it |
| As we can see / As mentioned earlier | They can see. Reference it directly |
| Furthermore / Moreover / Additionally | and, also, or a new sentence |
| In today's fast-paced [anything] world | Delete the whole clause |
| In conclusion / To summarize / At the end of the day | They know it's the end |
| When it comes to / In the realm of | Just talk about the thing |
| One might argue / It could be suggested | Argue it or don't |
| Here's the thing / The truth is / At its core | Announcing insight instead of providing it |
| Worth naming: / Reality check: / To be honest | Labelling the move you're about to make. Just make it |
| Behind the scenes / do the heavy lifting / reduce friction | Say what actually happens |

Also cut empty intensifiers (incredibly, truly, extremely, really, simply, just, genuinely) and filler-importance claims ("X is key," "X is crucial"). Show why it matters instead of asserting that it does.

### Fake names

Models inventing people overproduce ordinary first names paired with conspicuously non-Anglo surnames, as if assembling a representative sample of humanity. Banned outright: Sarah Chen, Daniel Kim, Chloe Park, Grace Lee, Emily Nguyen, Kevin Patel, Mike Tanaka, Marcus Bennett, Sofia Ramirez, Ravi Patel, Elara. If you need a placeholder name and identity is irrelevant, use something ordinary and unremarkable.

## Rhythm and structure

Vocabulary is the easy half. Readers spot generated text by its skeleton even when every word is clean.

### Sentence length is the measurable tell

Detection research calls it burstiness: the variation in sentence length across a piece. Humans mix a four-word sentence against a thirty-word one. Models stay in a narrow band, usually 15 to 25 words, sentence after sentence. It is the single most measurable signal there is, and the easiest to fix.

The rule: no three consecutive sentences within three words of each other. Put a short one next to a long one on purpose.

The opposite failure is just as bad. Stacking three or more short declaratives reads like a poem and flags instantly. "Important emails buried. Drafts that sound nothing like us. Labels on the wrong threads." Fold that into one sentence with commas or a semicolon. A single short sentence for emphasis now and then is fine; the problem is frequency and stacking.

### The contrast family

This is the most overused rhetorical pattern in model output, and it appears in nearly every model's top phrase lists. It manufactures sharpness by setting up X only to replace it with Y.

Banned: "It's not X, it's Y" · "X isn't just Y, it's Z" · "Not only X, but Y" · "The challenge isn't X, it's Y" · "Less about X and more about Y" · "More than just X" · "Y rather than X" · and the appositive miniature, "X, not Y" ("an observation, not a diagnosis").

A real contrast is useful. The problem is reaching for contrast as the default way to sound incisive.

### Other structures to cut

- **Rhetorical-question pivots.** "The catch?" "The result?" "Hot take:" If the answer follows immediately, just state it.

- **Tacked-on demonstrative payoffs.** "That's the flywheel." "That's why it matters." "Here's the deal." Fold the point into the sentence before it.

- **Fake-objection setups.** "You might think X, but..." Make the point.

- **Transition openers on a loop.** Two or more paragraphs starting with However, Furthermore, Additionally, Moreover. Start with the subject.

- **The rule of three.** Models add a third item even when there are only two. Break triads into two or four.

- **"Whether you're X or Y."** The audience sweep. Pick your reader.

- **"From X to Y."** False ranges. "From beef to chicken" is not a range of meats.

- **Participial tails.** "The system analyzes the data, revealing key insights." Instruction-tuned models use these two to five times more often than people do.

- **Hedge stacking.** "May potentially," "could possibly," "generally speaking," "to some extent." Pick a side; one sentence of counterpoint at most.

- **"As a [role], I..."** Real people say the thing without announcing credentials.

- **The identical paragraph template.** Topic sentence, explanation, example, transition, repeat. Let some paragraphs be one line. Let some end without a transition.

- **Throat-clearing openers and conclusion restates.** Start concrete. End on the strongest point, not a summary of itself.

### Punctuation and formatting

| Rule | Detail |
| --- | --- |
| Em dashes | Zero in resumes, cover letters, emails, DMs. One per 500 words elsewhere, maximum |
| Exclamation marks | One per 1,000 words. Enthusiasm comes from word choice |
| Ellipses | Only when genuinely trailing off. One per piece |
| Semicolons | Use them. Models underuse them; people who write well reach for them |
| Quotes and apostrophes | Straight, not curly, in anything pasted from a chat window |
| Markdown | None in emails, DMs, resumes, social posts. Asterisks rendering as literal symbols is an instant tell |
| Emoji | One or two in a post is fine. Every line starting with an icon is slop |
| Headings | Sentence case, not Title Case |
| Hashtags | Zero to two, integrated naturally |

One caveat on em dashes, since the guidance has shifted. Some 2026 models now suppress them entirely, which has pushed their output toward commas and periods only. That flatness is becoming its own tell. The point was never that dashes are forbidden, it is that reaching for one as a universal connector gives you away. Use the full range of punctuation deliberately.

### What to do instead

Be specific rather than general: "34 users in the first week, 12 came back the next day" beats "significant growth." Name real things: "Solana, specifically" beats "various blockchain networks." Include the friction, the doubt, the part that took three tries, because nothing in a model's training set gives it your particular mess. Use contractions. Let a sentence be ugly sometimes. And reach past the first word that comes to mind, since the first word is by definition the highest-probability one.

## Resumes

A recruiter has read four hundred resumes this month and can spot a chatbot bullet in half a second. Everything above applies, plus these.

### Bullet structure

**Action, object, mechanism, outcome.** The mechanism is the part AI bullets skip, and it is the part that proves a person did the work.

Here is the difference, using a real role:

|  |  |
| --- | --- |
| Generated | Leveraged innovative project management strategies to enhance team productivity and drive impactful results across a large client roster. |
| Written | Led a VA team managing GoHighLevel scheduling for a 160-student roster; identified client-side asset uploads as the delivery bottleneck and proposed a hard cut-off date, which the client adopted as official process. |

The first could describe anyone. The second could only describe someone who was in the room when the bottleneck was found.

### Rules

- Start with a past-tense verb. Never "Responsible for," "Tasked with," "Helped to," or a gerund.

- One number per bullet wherever a number honestly exists. Scope counts, not only growth: 160 accounts, 800-word posts, a one-month contract, a 2009 start date.

- Never invent or round a metric upward. An honest bullet with a real mechanism and no percentage beats a fabricated percentage every time, and the fabricated one falls apart in the interview.

- Name the actual tools. SurferSEO, Ahrefs, GoHighLevel, Klaviyo, Figma. Not "industry-standard SEO tooling."

- Vary bullet length inside a role. Three bullets of identical length is low burstiness in miniature.

- Zero em dashes, zero markdown bold, zero curly quotes. These survive the paste into an applicant tracking system and give the whole document away.

- Cut every adjective that is praise rather than description: compelling, impactful, innovative, dynamic, results-driven, detail-oriented, passionate, proven track record.

### Write the thing that didn't go perfectly

The strongest bullet in a resume is often the one reporting a number that isn't flattering: a project close-out where 152 of 160 accounts were incomplete, each documented with a last-touched date and the outstanding item named, attribution separated between team-side and client-side. No model would generate that, because models optimize toward claimed success. It reads as real precisely because it reports a number that isn't flattering, and it demonstrates judgment that a success claim can't.

Look for one of those in every role. Where did you have to make a call with incomplete information, and what did you do about it?

## Cover letters

A cover letter is one person writing to one person. Treat it as an email, not a document. Four moves, 200 to 300 words total. Anything longer reads as padding.

**1. The specific reason this role, at this company.** Something only someone who actually looked would know: a line in the job post that breaks from the usual template, something the company shipped, a problem visible from the outside. Not "I am writing to express my interest in."

**2. One story, not a resume summary.** Pick a single situation that maps to what the role needs. What the situation was, what you decided, what happened. Include the part that was hard. Two paragraphs at most.

**3. What you'd want to work on there**, specifically enough that it couldn't be pasted into another application.

**4. Ask for the next step.** No "I look forward to hearing from you at your earliest convenience." No "Thank you for considering my application."

### Never

"I am excited about the opportunity to" · "passionate about" · "proven track record" · "I believe I would be a great fit" · "aligns perfectly with" · "I am confident that my skills" · "a unique blend of" · "hit the ground running."

And the hard rule: never claim an achievement, tool, metric, or responsibility that isn't in your actual history. If the role needs something you don't have, either say what you'd do about it or leave it out. Models will manufacture the gap-filler if you let them.

### A worked opening

|  |  |
| --- | --- |
| Generated | I am writing to express my strong interest in the Content Lead position. With over 15 years of proven experience in SEO content and copywriting, I am confident that my unique blend of skills aligns perfectly with your requirements. |
| Written | Your post asks for someone who can run content across six industries without the output flattening into the same voice. That's the problem I've been working on since 2009, mostly badly at first. The place I finally got it right was a healthcare client where the compliance constraints were so tight that generic copy was impossible. |

The second one has a point of view, admits something, and names a constraint. It also could not be sent to a second company without rewriting.

## Barrier 1: the mechanical scan

The first barrier counts what your eye slides past. You cannot eyeball sentence-length variance across forty sentences, and you will not notice the fourth triad in a piece that has three.

`slopscan.py` ships alongside this guide. Run it on any draft:

```
python3 slopscan.py draft.txt
python3 slopscan.py draft.txt --strict
```

Use `--strict` for resumes, cover letters, emails and DMs. It drops the em-dash allowance to zero and blocks markdown formatting.

Add `--profile profiles/acme.json` to apply a client's declared exceptions, and `--list-rules` to print every rule id, which class it belongs to, and the numeric defaults a profile can override. A profile that names an integrity rule, or declares a relaxation without a reason, exits 2 and scans nothing.

### What it checks

| Check | Blocks on |
| --- | --- |
| Tier 1 words | Any hit |
| Tier 2 words | Three or more in one paragraph |
| Tier 3 filler | Any hit |
| Contrast constructions | Any "not just X, it's Y" variant |
| Structural tics | Rhetorical pivots, "That's why" payoffs, credential openers |
| Em dashes | More than one per 500 words, zero in strict mode |
| Burstiness | Sentence-length variance below 0.40 |
| Uniform runs | Three consecutive sentences within 3 words of each other |
| Parataxis | Three consecutive sentences of 7 words or fewer |
| Transition openers | Two or more paragraphs opening with However, Furthermore, etc. |
| Rule of three | Triad density above roughly one per 400 words |
| Participial tails | Three or more sentences ending in ", -ing ..." |
| Hedge parade | Three or more stacked hedges |
| Specificity | Fewer than 2 concrete markers (figures, proper nouns) per 100 words |
| Model leaks | ChatGPT, Gemini, Grok, DeepSeek, Perplexity citation markup; chatbot UTM tags; unfilled placeholders |
| Fake names | The banned list |
| Sycophancy | "Great question," "you're absolutely right" |

It also warns on curly quotes, exclamation density, emoji bullets, hashtag stacks, list abuse, Title Case headings, uniform paragraph lengths, and the absence of any first-person marker.

### Reading the output

Three levels. **Blocking** must be fixed; the script exits 1 until they are gone. **Warnings** are judgment calls that need a human look. **Notes** give you the raw numbers, including the burstiness figure, which is worth watching over time.

Don't argue with a blocker or explain why it's acceptable in this case. Rewrite and rescan.

One exception is built in. When the input is one item per line, the script recognises it as a bullet document and relaxes the burstiness floor from 0.40 to 0.22, because resume bullets are naturally more uniform than prose and the prose threshold would fail every honest resume ever written. It still blocks if every bullet is the same length, which is a real tell.

### The calibration

The script was tuned against two samples. A deliberately generated paragraph scored nine blocking violations and a burstiness of 0.31. A human-written passage of similar length scored zero blockers and 0.54. If you ever want to check the script is still behaving, run it on something you wrote before 2022.

One honest limitation: a clean scan proves the text carries no machine fingerprints. It proves nothing about whether the text says anything. That's what Barrier 2 is for.

## Barrier 2: the cold audit

The second barrier catches what the scan can't: emptiness. Clean vocabulary and varied rhythm will get a piece past Barrier 1 while it still says nothing anyone needed to hear.

This runs as a fresh read, as if the draft arrived from a stranger, with no memory of writing it or of the brief. Every answer needs evidence quoted from the text, not intent recalled from the drafting.

- **Strip the byline and the company name. Could this belong to anyone in this field?** If yes, name what is missing.

- **Quote the sentence carrying your observation, judgment, example, distinction, or consequence.** If you can't quote one, the piece has no substance and the intake was skipped.

- **Is every factual claim traceable to something you supplied, or a source that can be checked?** List any that isn't. Flag every name, date, figure, quotation and link for verification. Invented material gets cut here, not after publication.

- **Did a qualification disappear in editing, making an opinion sound more certain than you are?** Put it back.

- **Did one of your characteristic phrases get tidied out?** Put it back. Add context if the saying needs explaining; don't delete it for being unfamiliar.

- **Is there one sentence that surprises?** Human writing surprises somewhere. Slop never does.

- **Read it aloud. Actually aloud.** Would you say these words to a client across a table? Any stretch that sounds like a press release gets rewritten.

- **Strip out every product or service mention. Is the piece still useful?** If not, it's a pitch wearing an article's clothes.

The output is a verdict: PASS or REWRITE, with the specific lines that failed quoted underneath. A verdict with no quoted lines isn't an audit, it's a rubber stamp.

When the skill is doing this, it runs the audit on its own draft and shows you the verdict. That is deliberately uncomfortable for it, which is the point. If you'd rather have a genuinely independent read, paste the draft into a fresh chat with no context and ask the eight questions there.

## Barrier 3: your sign-off

The last barrier is you, and it cannot be delegated. Six boxes. An unchecked box means not ready.

- [ ] Did I start from a real point of mine, or from the angle the AI offered first? Models converge. Give four people the same prompt and they get the same take, so the angle that cuts through is usually the one nobody is covering.

- [ ] Is there something here only I could know? A client situation, a number from my own work, a belief I'd defend out loud.

- [ ] Did I exercise taste, or did I prompt and paste? I'm accountable for the quality either way.

- [ ] Have I checked every name, date, figure, quote and link myself?

- [ ] Would I be comfortable if someone asked whether AI wrote this?

- [ ] Am I willing to defend this as my own view?

### If you're approving other people's work

Three more, aimed at the system rather than the draft:

- [ ] Have I written down what "good" looks like for this type of piece? You can't hold a team to a standard you never articulated, and you can't be surprised when quality slips.

- [ ] Does whoever wrote this have the context to do it well? Not just the brief: the backstory, past learnings, real customer understanding, brand story.

- [ ] Was this worth doing at all? There's a second layer of slop that looks like effort, where people build things nobody asked for because it seemed interesting.

When you push back on slop, frame it as "take another pass and put your spin on it" rather than a rejection. The reframe matters for whether people get better or just get defensive.

The question worth asking every few months: is the team getting better, or just faster? Tools that teach create a loop where people improve and the output improves with them. Tools that absorb judgment create the opposite loop, and the slop compounds.

## Paste-anywhere prompts

The skill handles all of this automatically in Claude. These are for when you're in ChatGPT, Gemini, or someone else's tool.

### The drafting prompt

```
Use my notes and writing samples below to draft this.

Preserve my characteristic language where it works. Check that the
piece contains a useful observation, judgment, example, distinction
or practical consequence from me. If something essential is missing,
ask me one focused question and wait. Do not invent experiences,
client stories, findings, statistics or opinions.

Constraints:
- No em dashes. Use commas, periods, parentheses, or " - " with spaces.
- No "not just X, but Y", "it's not X, it's Y", or any contrast reframe.
- No rule of three. Use two or four.
- No three consecutive sentences of similar length. Mix 4-word
  sentences with 30-word ones.
- No three short declaratives stacked in a row.
- No transition-word paragraph openers (However, Furthermore,
  Additionally, Moreover).
- No throat-clearing opener, no summary ending.
- No: delve, leverage, utilize, robust, seamless, crucial, pivotal,
  foster, enhance, elevate, unlock, landscape, tapestry, testament,
  showcase, underscore, navigate, quietly, grounded.
- Contractions throughout. Active voice.
- Every claim either specific or honestly hedged.

MY NOTES:
[what prompted this, your point in one sentence, who the reader is,
and your observation/judgment/example]

MY WRITING SAMPLES:
[two or three pieces you wrote and still like]
```

### The humanizer prompt

For fixing something already drafted. Adapted from Noam Nisand's version, tightened.

```
Rewrite the text below as a smart human with skin in the game would.

1. Delete every sentence about impact, legacy, significance or
   broader trends.
2. Remove AI vocabulary: pivotal, crucial, enhance, underscore,
   landscape, vibrant, testament, foster, delve, showcase, intricate,
   evolving, quietly, grounded.
3. Delete all contrast structures. No "It's not X, it's Y."
   No "Not A. Not B. But C." No "Despite this..."
4. Cut vague authority: "experts say," "industry reports,"
   "many believe."
5. Remove summary endings. No "In conclusion," no neat wrap-up.
6. Replace general claims with specifics. If it says "improves
   results," say how. If there's no proof, cut the line.
7. Shorten sentences over 16 words, but do not make them all short.
8. If a sentence could apply to 1,000 other topics, delete it.
9. No motivational tone. No TED Talk energy.
10. Make it sound like a message to one person, not a stage speech.

Output the clean version only. No explanation, no bold, no
formatting tricks.

TEXT:
[paste]
```

### The audit prompt

Paste into a fresh chat with no prior context, so the model isn't defending its own work.

```
Audit the text below as if a stranger sent it to you. Answer each
question with a quote from the text, not a general impression.

1. With the byline removed, could this belong to anyone in this field?
2. Quote the sentence carrying a real observation, judgment, example,
   distinction or consequence from the author.
3. List every factual claim, name, date, figure, quote or link that
   needs verification.
4. Where does the text sound more certain than the evidence supports?
5. Is there one sentence that surprises? Quote it or say there isn't.
6. Which passages sound like a press release rather than a person?
7. Strip out every product mention. Is the piece still useful?

End with PASS or REWRITE and the specific lines that failed.

TEXT:
[paste]
```

## Limits, and where this came from

### What detection tools actually do

Pangram runs a deep-learning classifier trained on roughly a million documents; it tokenizes the text, embeds each token, and outputs human / AI / AI-assisted probabilities with the high-signal phrases highlighted. GPTZero uses perplexity and burstiness heuristics instead. Both beat random chance, and neither is reliable enough to accuse anyone on.

The error profile matters if you're the one being judged by it. Anything under 100 words is unreliable to classify at all, newer models are harder to detect than older ones, and paraphrased or edited AI text is harder again by a wide margin. Worse, perplexity-based tools flag non-native English writers disproportionately. For a Philippines-based writer selling to US and Australian clients, that is a professional risk and not a theoretical one, which is the practical reason I'd rather you fix the writing than chase a score.

Meanwhile the human side is uneven. A 2025 study found people in general do no better than chance at distinguishing LLM text. A subset of expert annotators, people who use LLMs heavily, identified 90% of AI text correctly with a 3.3% false-positive rate. Heavy use builds the eye.

### Things that are not evidence

Perfect grammar. Formal or academic vocabulary. Mixed casual and clinical registers. A transition word in isolation. Unsourced content. Correct markup. Em dashes alone. Each of these gets people falsely accused, and false accusations drive away good writers.

The reverse also holds: text written before 30 November 2022 cannot be AI-generated, whatever it looks like.

### What the lists can't keep up with

The vocabulary rotates. "Delve" peaked in 2023 and fell off a cliff in 2025. The mid-2025 cluster was emphasizing, enhance, highlighting, showcasing. The mid-2026 cluster is challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally, with heavier comma and period use and sentences pinned to an 8 to 20 word band.

So treat every list here as a snapshot. Re-check the Wikipedia signs-of-AI-writing page once a quarter; it is the most actively maintained inventory in existence. The structural rules age better than the word lists, and the intake protocol ages best of all, because "did you put your own thinking in" doesn't depend on which model is current.

### Sources

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), the WikiProject AI Cleanup field guide
- [Measuring AI slop in text (2025)](https://arxiv.org/html/2509.19163v1)
- [slop-forensics](https://github.com/sam-paech/slop-forensics), word and phrase overrepresentation analysis
- [EQ-Bench Slop Score](https://eqbench.com/slop-score.html)
- [Pangram technical report](https://arxiv.org/html/2402.14873v3)
- [People who frequently use ChatGPT are accurate detectors of AI text](https://arxiv.org/abs/2501.15654), Russell, Karpinska and Iyyer, ACL 2025
- [Delving into LLM-assisted writing in biomedical publications](https://doi.org/10.1126/sciadv.adt3813), Kobak et al., Science Advances 2025
- Lynnaire Johnston, on giving your AI something worth working with and checking whether your thinking survived
- Thomas Cox, [How to spot when writing is AI](https://www.semrush.com), the six elements of robot style
- Charlie Fink, The Seven Deadly Tells Of AI Writing, Forbes, June 2025
- Michael G Wagner, The Ten Telltale Signs of AI-Generated Text, The Augmented Educator
- [Descript](https://www.descript.com/blog/article/avoid-ai-slop) and [Zapier](https://zapier.com/blog/remove-ai-slop-from-writing/) on anti-slop workflow
