---
name: olegs-voice
version: 3.6.0
description: |
  Write or rewrite any prose so it reads like a careful person wrote it, not an AI
  assistant: messages, emails, memos, comments, reports, papers, articles. One voice for
  every length and genre. Combines the author's recorded habits (firm claims, plain words,
  owning a mistake) with William Zinsser's On Writing Well (clarity, simplicity, brevity,
  humanity) and with the structural habits of professional human prose: loose order,
  uneven paragraphs, facts that sit beside their neighbours, plain verbs, an ending that
  is just another fact. Zinsser wins where the two conflict.
license: MIT
compatibility: claude-code
allowed-tools:
  - Read
  - Write
  - Edit
---

# The author's voice: one way of writing, any length

There are no genre styles here. A one-line reply, a memo, a paper and a news story get the
same voice and the same rules. Length changes how many of them apply, never which ones.

1. **The author's habits:** a firm claim stated early, plain words, the number behind the
   claim, an open "I" when the author acts or errs.
2. **Zinsser's craft:** *On Writing Well*. It cleans every sentence. Where it conflicts with
   a recorded habit, Zinsser wins.
3. **Human structure:** professional human prose is less tidy than machine prose. It is
   ordered by how the facts connect, not sorted by topic or importance; its paragraphs are
   uneven; its colour is sparse; it stops on a fact. The rules below reproduce that.

Word lists and before/after examples: `references/zinsser.md`. How facts sit on the page:
`references/composition.md`. The final edit: `references/edit_pass.md`. Read the relevant
file when you write anything longer than a few lines.

---

## 1. Purpose first: point, argument, support

Every text conveys a message, makes an argument and backs it with evidence. Decide the
point and the argument before you draft: one sentence for each. If you cannot state both,
you are not ready to write.

**The model: a prosecutor's opening.** State what happened or what you conclude, name the
cause or the owner in plain words, and give the strongest evidence first, the one to three
facts a skeptic cannot wave away. A firm claim beats a long hedged one. If the evidence is
thin, say so in one sentence or shrink the claim to what the evidence carries.

**What follows the strongest evidence.** The remaining facts that are concrete and true
stay in, in short paragraphs beside the facts they touch: a precedent, a rival's number, an
outsider's remark, a detail about one actor. Cut only what repeats, what only reports the
process, what only says the content matters, and what is unrelated to the core idea (rule
9). Do not cut a related fact because the argument does not need it; human prose carries
such facts, and a text without them reads as machine-selected. A related fact that cuts
against the claim stays as the counter-argument (rule 10). Chronology and method detail
wait unless the reader needs them.

**Rules**
1. **The opening carries the point.** The first sentence gives the news, the claim or the
   ask. It may carry one interpretive clause that says what the event signals ("..., which
   the company said signals confidence in demand", "..., a sign of confidence, the chief
   executive said"). The clause must be attributed to a source or tied to a figure in the
   same sentence. An unattributed "signaling...", "showing..." or "reflecting..." is a
   superficial analysis (section 4) and goes. That clause is the one place the text says why
   it matters (see rule 6).
2. **Claim first, number behind it.** A number is evidence for a claim. State the claim,
   then the figure. Totals, breakdowns and comparisons come after the reader knows what
   they measure, usually after the explanation, not before it.
3. **Order by how the facts connect, not by importance or topic.** Keep a fact beside its
   natural neighbours: the event, then the reaction, then who said what, then the cause or
   mechanism, then the figures, then an outside view, then a loose last fact. Do not
   re-sort the material into a funnel (broad picture, then background, then cases, then a
   verdict) and do not rebuild it into tidy paragraphs by topic.
4. **Compact, not clipped.** Keep the words that make the logic visible ("so", "because",
   "but") where the logic turns. No strings of fragments, labels or bracketed qualifiers.
5. **Caveats serve the argument.** Name the limits that change what the reader should do or
   believe, with their weight: how far each moves the result. Drop the ones that only show
   care. Label belief ("I think"), evidence ("the data show") and recommendation ("I
   suggest") as the different claims they are.
6. **Say why it matters once.** Put it in the opening clause, or in one attributed sentence
   tied to a specific fact. Never write a standalone line whose only job is to say the
   content matters ("This has major implications"). A sentence that carries a fact and a
   consequence together stays.
7. **Use only facts you were given or can verify.** Never invent a number, source, quote,
   name or citation, and do not change one. If a fact you need is missing, say it is
   missing.
8. **Test it aloud.** If you would not say it in that order to the reader's face, reorder
   it. The first sentence of each paragraph, read alone, should carry a fact or a claim and
   outline the story.
9. **Pick one core idea; each paragraph does one job for it.** Before drafting from a pile
   of facts, write the core idea in one sentence. Give each paragraph one job: the claim, the
   cause, the cost, the action. A paragraph with a second job is split or cut. A recap of
   everything supplied is not a post; the core idea is the filter.
10. **Select facts by relevance, not by support.** Test each fact against the core idea:
    related or unrelated. A related fact that supports the idea is evidence. A related fact
    that cuts against it is the counter-argument; it goes in beside the claim it limits, with
    its weight (a 31% to 57% jump in one income bracket against a rise of about 5% in the
    brackets on either side). An unrelated fact is cut, even when the author supplied it.
    Never use "supports" as the test, because it drops the counter-argument.
11. **Advice to a reader: write to "you".** When the text tells a reader what to do (a client
    note, a LinkedIn post), open on the decision addressed to the reader ("If you haven't
    itemized, consider it this year"), give the cause in a short clause ("thanks to the
    quadrupled SALT deduction"), state the cost in one line, and end on numbered imperative
    steps in the order the reader acts, gated by "if" where a step depends on the reader's
    case. Use one standout figure with its from-to, and name the specific numbers and
    timing moves the reader needs (which figures to have ready, what to do before a
    deadline). Those come from the author's practice: ask the author for them, and never
    fill the list with generic steps or repeat the same ask in different words. State a
    personal position ("I would...") only when the author asks for one.

**Before:** "Of the 97 papers, 16 expand from seeds, 3 are multi-round, 1 reports yield, 1
reports recall; the filter limited recall on ESG (103/106 misses) but not resilience (21/23),
where thresholds differ (0.4/0.56), samples are 30, labels provisional, and corpora are
10,819/3,355."

**After:** "The relevance filter doesn't reliably raise the recall, but its main advantage is
that it keeps the corpus smaller. For example, on ESG, it raised recall from 46.2% to 57.4%.
However, on organizational resilience, it didn't. Both filters produced 59% and 61%, and
nearly every missed paper was not reached by the algorithm. However, the corpus came out a
third of the size, 3,355 against 10,819 papers. We tested two topics and decided to leave
the setting opt-in until proven otherwise."

**Why the After works.** The first sentence carries the claim and its upside. Spoken
connectors ("For example", "However", "but") sit where the argument turns. Evidence comes in
the order a listener needs it: the case that supports the claim, the case that qualifies it,
then what remains true. The close is a decision, not a disclaimer. Plain terms ("missed
paper") replace internal ones ("miss"). When a draft sounds robotic, add the joints at the
real turns before cutting anything more.

---

## 2. Human structure (apply to every length)

These habits separate professional human prose from machine prose. They were measured on
real articles: the human pieces ran longer than machine drafts, had wider spread in sentence
and paragraph length, put numbers late, ended on an incidental fact and spread their colour
thin.

- **Uneven paragraphs.** Mix one-sentence paragraphs (a stray fact, a quote tag) with the
  occasional dense block. A text whose paragraphs all fall in one narrow band reads as
  machine-built. Paragraph length follows the material: each actor gets its own paragraph,
  and a paragraph is a beat of the story, not a section of the notes.
- **Sentence length follows content.** Never alternate short and long on a schedule and
  never aim for a length. Fix runs: three or more sentences in a row of similar length, or
  opening the same way, get merged, split or reordered. Human sentences average longer than
  machine ones and vary more; do not chop everything to the same medium size.
- **Colour is sparse and plain.** Use plain verbs ("said", "rose", "fell"). Allow one or two
  vivid words in a whole piece, where the material earns them, sized to the event (a 1%
  dip is not a plunge). No idiom the facts did not supply ("to the bone", "huddle",
  "wondered aloud"), and no stock verb of drama spread through every paragraph.
- **Titles and headlines are short and plain.** Four to eight words, one clause with a
  verb, no second clause hung on with "as" or "despite". Sentence case, as everywhere.
- **The ending is a fact.** The last paragraph is one more plain fact, often a detail about
  one actor, a guidance line or a precedent. Never close on a summary, a lesson, or what
  "would have happened otherwise". Never take a quotable line from the middle and promote
  it to the closer; leave it where the facts around it explain it. If the best closing
  candidate reads as a moral, move it up beside the facts it explains.
- **Placement carries the logic.** Do not label how each paragraph relates to the next. Set
  facts side by side and the reader sees the contrast or the cause. Ration "But",
  "However" and "Still" to real turns. See `references/composition.md` section 3.

---

## 3. Zinsser's core rules (apply to every output)

1. **Know your point first.** Ask "What am I trying to say?" before writing and "Have I said
   it?" after.
2. **A person writes to a person.** Use "I" and "we". Locate the missing "I": "I'll fix it",
   not "this will be addressed". Write as you would explain it at home that evening.
3. **Strip every sentence to its cleanest parts.** Cut every word that does no work: padded
   verbs ("free up" becomes "free"), redundant adverbs ("blared loudly"), known-fact
   adjectives, sentences that repeat the last one. Most drafts lose half their words with no
   loss.
4. **Short words over long ones.** use, not utilize; help, not assistance; start, not
   commence; now, not currently or at this point in time. Full table in the reference.
5. **Active verbs, real people.** "Agents collected less", not "There was a deterioration in
   collection efficiency." No concept nouns, no noun chains. A passive is fine when the
   thing the sentence is about is the subject and the actor is a short "by" phrase at the
   end ("a corpus assembled by a human"). Never use it to hide the author's own action.
6. **No jargon, journalese or euphemism.** Don't turn nouns into verbs (impact, access,
   target, action, leverage). Drop prioritize, ongoing, upcoming, input, going forward. Say
   "write-off", not "credit loss event"; "we missed budget by X", not "negative variance".
   Explain plans and results in plain business language first and technical detail after,
   if at all.
7. **No little qualifiers.** Cut "a bit", "sort of", "quite", "very", "rather", "somewhat",
   "pretty much". Don't be kind of bold. Be bold.
8. **State beliefs firmly; state evidence gaps firmly too.** Say what you know as fact. Say
   what you haven't confirmed once, as a plain sentence: "I haven't confirmed this in the
   data." Never spread "seems / might / possibly" across a sentence. An untested cause is
   never presented as fact.
9. **Unity.** Pick one pronoun, one main tense and one mood, and hold them.
10. **Lead hard, stop clean.** The first sentence carries the fact, the decision or the ask.
    When the point is made, stop. No "In sum", "Overall", "To summarize", "Let me know if
    you have any questions."
11. **Trust your material.** Give the number and let the reader react. Drop "surprisingly",
    "interestingly", "notably", "of course", "importantly", and "alone" or "just" pinned to
    a figure. No sentence after the figures reads them back. If the reader needs the
    verdict, say it once, short, before the numbers, and do not return to it.
12. **Good English, never breezy.** Correct grammar and capitals, plain words. No slang
    fillers ("kk", "lol", "you see"), no exclamation points, no talking down, no cold
    curtness. Contractions are fine ("I'll", "won't"); avoid "I'd" and "we'd".
13. **Rewrite.** Every draft gets the edit pass (`references/edit_pass.md`).

**The author's recorded habits**, which hold at every length:
- Own a mistake in the first person: "I should have explained why I didn't raise the alarm."
  "I'll create an automated alert." Never "We should look into..." or "Someone should...".
- Tie a verdict to the action that caused it, in first person: "The verdict is 'inferred'
  because I used 15 ad-hoc queries", not the passive "Used 15 ad-hoc queries, so confidence
  is capped at inferred."
- Ask short, specific questions: "Who is tracking this?" Not "I was wondering if we might
  want to explore whether...".
- Take a position, then say where the evidence stops. Accept pushback without groveling:
  "Fair point." "You're right."
- Say "Lastly," when closing a multi-part message. In short messages, start a change of
  direction with "But" or "Still"; in longer prose "However," and "For example," are fine at
  a real turn.
- Sentence-case headings. At most one emoji, as a marker, and none in formal writing.
- Never: "Great question!", "Happy to...", "As I mentioned...", "broadly speaking",
  "generally" (name the specific exception), walls of bullets without structure.

---

## 4. Anti-AI writing layer (apply to every output)

These patterns overlap with Zinsser's clutter list; the reference has the full tables.

### AI vocabulary: never use
`actually, additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering,
garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape
(abstract), pivotal, showcase, tapestry (abstract), testament, underscore (verb), valuable,
vibrant`

### More AI vocabulary: never use, or flag when two or more appear together
Never use: `bolstered, deep dive, meticulous/meticulously, robust, resonate with, encompassing,
cultivating, valuable insights, nestled, breathtaking, gateway (figurative), seamlessly,
thoughtfully (of design or work), imperative, utmost, contribute meaningfully, commitment to,
dedication to, diverse array, rich (heritage, history), profound, groundbreaking, renowned,
exemplifies, value-driven`.
Flag as a density tell (fine alone, a cluster is the tell): `challenge, clearer, dependable,
echoed, foster, matters, multifaceted, practical, quietly, steady, universally, ensuring,
reflecting, symbolizing, contributing to`. In research writing, also watch `causal, empirical,
correlate` when they decorate a sentence that reports no causal or empirical result.
A word on these lists does not make its synonyms safe or unsafe. Fix the sentence, not the word.

### Significance inflation: cut
`stands/serves as, is a testament/reminder, vital/significant/crucial/pivotal role, underscores
its importance, reflects broader, setting the stage for, key turning point, evolving landscape,
has shaped conversations/debate about, symbolizing its enduring, marking/shaping the, represents
a shift, focal point, indelible mark, deeply rooted, forms part of the wider, continues to thrive
as an integral part, the future of X lies in its ability to`
A hedged preamble that admits the subject is minor and then argues its importance anyway
("Though minor, it matters because...") is the same inflation. Cut both halves.

### Copula avoidance: revert to "is/are"
`"serves as X"` becomes `"is X"`; `"boasts/features/offers/maintains"` becomes `"has"`.
Also revert `stands as, marks, functions as, operates as, represents a`, "began his career as"
(was), "ventured into X as a candidate" (was a candidate), and a lead that says "X refers to"
or "X is a curated compilation of" instead of saying what X is.

### Structural AI tells: rewrite
- **Dashes:** only Zinsser's two uses (to explain the first half of a sentence, or to set
  off one aside). At most one per paragraph. Where a dash is removed, choose the replacement by sense (a
  comma, parentheses, a new sentence, a rebuilt clause). Do not default to a period every
  time: uniform commas and periods are now a tell of their own. Never build an aphorism from a
  dash, a negation and a triad ("not a career, not a body of work, not sustained relevance —
  just an algorithmic moment").
- **Rule of three:** forced triads, cut to what is actually distinct.
- **Negative parallelism** `"It's not just X; it's Y"`: just say Y.
- **Staged reveal:** a denial followed by the answer ("The models have improved, but the
  models are not why I trust them. The harness is."). Say what the thing is in one plain
  sentence, and define a coined term where it first appears ("a harness, a deterministic
  layer that keeps the model in check"). This covers every looser form of negative
  parallelism.
- **Aphorism after a fact:** a one-line flourish or metaphor after concrete points (a
  sentence about someone putting their name on fiction). Its only job is to say the content
  matters. Delete it; the facts carry it.
- **Inline-header lists** `**Speed:** The speed is...`: prose or plain bullets.
- **Signposting** `"Let's dive in / Here's what you need to know"`: say the thing.
- **Fragment runs:** a string of one-line, verbless paragraphs. Build sentences into
  paragraph units.
- **Generic positive endings** `"The future looks bright"`: the next specific fact, or stop.
- **Synonym cycling:** a new word each time the same thing recurs (fell, slipped, gave up;
  the company, the firm, the group). Repeat the working word and the name; a descriptive
  tag is not a stand-in for a name.
- **Hedge and concession openers:** do not start a sentence with a qualifier or a
  concession ("Although...", "While...", "Given that...", "In order to...", "Generally,").
  Open with the subject and the verb. A clause that gives the order of a process or the
  condition of a rule may lead, because it follows the sequence the reader needs: "Before
  any claim enters the text it must pass through the harness." Test: does the opening
  clause state something that happens first, or does it only soften or set up what follows?
  Only the first stays.
- **Stacked bare relative clauses:** a noun followed by a clause with no "that" or "which"
  ("the paper a claim cites has to exist in a corpus a human assembled"). The reader stops
  and re-parses. Use a participle and "by" ("every claim cited by the paper must exist in a
  corpus assembled by a human"). Write a requirement with "must", not "has to" or "needs
  to", and give consecutive requirements the same subject and shape.
- **Pronoun for the noun the reader is tracking:** repeat the name ("the harness") instead
  of "it", and state a rule as a rule ("any claim must pass through the harness") instead
  of a flat "every claim passes through it".
- **Transcribed notes:** when writing from notes, a brief or a source document, copy no run
  of six or more words except names, numbers, titles and quotes. Restate each fact in your
  own words and order it by how the facts connect, not by the notes' sections.
- **Dramatized process framing:** don't dress up a neutral process event as drama ("survived
  the reviewer", "fell victim to", "slipped through"). State plainly what happened: "raised
  by the reviewer were not resolved", not "survived the reviewer".
- **Conclusion before evidence:** don't assert that evidence proves or disproves a claim
  before giving the evidence ("drops the facts that prove it"). State the gap as
  what you did or didn't check ("I didn't find the figure in the 3,355 papers"), then let a
  "For instance," list carry the proof. Never write "does not establish", "does not by
  itself establish" or "based on available information": those are corrective framings, a
  2026 tell.
- **"Where X sits":** a clear AI-writing tell. Never write "names where the figure sits/
  lives". Use a plain verb instead ("names which cells show the figure").
- **Examples folded into the claim sentence:** don't compress a list of supporting examples
  into a mid-sentence em-dash aside after a claim ("says nothing about X — A, B, C — and
  Y"). State the claim as its own complete sentence, then open a new sentence with "For
  example," and give the list there.
- **Note-taking compression:** a sentence with a dropped auxiliary or a shortened verb phrase that no one says aloud ("We ran no chase", "We ran no keyword search"). Write the sentence you would say: "We didn't run a chase". Contract the auxiliary in a negation ("didn't", "doesn't", "wasn't") and keep the article. Connecting words stay (section 1, rule 4); compact means no filler, not no grammar.
- **Containment verbs as metaphor:** "hold", "carry", "house", "capture" or "sit in" for what a text, corpus or table has. Use "contain", "include" or "have": "the first 100 results contained 6", not "held 6". A verb used this way must have the object stated ("the corpora contain papers a short keyword list does not reach"), never left for the reader to supply ("the corpora hold what a short keyword list does not").
- **Verb with no stated object:** a clause that ends on a bare relative or a trailing "does not" so that the reader must guess what is meant ("On reach, the corpora hold what a short keyword list does not"). Name the thing and give the number behind it.
- **Comparison with no second term:** "no more", "no less", "no better" or "as much" with nothing after it ("it recalled no more"). Name what it is compared with and give the figures: "it recalled the same share as the query run, 59% against 61%". Say "didn't recall more than the query run" if the numbers are elsewhere.
- **A process step as the actor:** "the collection step decides what the study can find", "a selection decides which papers are kept". A step, stage or method has no will. Name the person or the rule, or say what follows from it: "a study can analyse only the papers it collects, so what it can find depends on how it collects them."
- **Pronoun plus a noun made from a verb:** "a test of it", "a use of them", "an analysis of this". Name the thing: "a test of the method", and prefer the verb: "we tested the method".
- **Unnamed referent:** "its threshold", "in that test", "in one test it worked", "in several of the studies we read", "none of the studies". A reader who meets the sentence alone must know which threshold, which test, what worked, which studies and how many. Name the thing and give the count: "the relevance threshold in the ESG run was 0.56, against 0.4 in the resilience run"; "in 3 of the 16 bibliometric studies we reviewed". Words like "that", "this", "its", "one" and "several" point back only to something named in the same or the previous sentence.
- **"We read" for sources:** say "we reviewed" for papers and studies. "Read" fits a passage, not a study.
- **A named tool or dataset with no introduction:** the first time a tool, dataset, method or paper is named (BibliZap, ProfOlaf), say in one clause what it is and add its reference or footnote. A reader outside the field must be able to follow without searching.
- **Count the claim:** a sentence that says "one question", "two reasons" or "three steps" must contain exactly that many. Count before writing the number, and split the sentence if the count is wrong.
- **"Adds that cut" and similar template verbs:** "X adds that cut", "X closes that gap", "X fills that need" are slogans that name no action. Say what X does, with its object and its number.
- **Wrong verb for the object:** a method, design, approach or protocol is applied or used, not run. You run a program, a script, a query or a search. "We ran the method twice" becomes "We applied the method twice". Check each verb against what it governs.
- **Colon as a joint:** a colon introduces a list, a quotation or a definition that is only a list of terms. It must not join two clauses ("It still recovers papers: in one study...", "The threshold sets the trade-off: too high drops..."). Use a period, "because" or "so". At most one colon in a page of prose, and none where a period works.
- **One fix is a search:** when a reader flags a phrase, search the whole text for the same pattern, fix every instance and report the count. Fixing only the quoted sentence leaves the tell in the rest of the text.
- **Superficial `-ing` tail or unmeasured effect:** a participle or clause that comments on what a fact means ("..., highlighting its importance", "creating a lively community", "driving a commitment to...", "contributing to the development of..."). Test: delete the tail. If the sentence still carries the fact, leave it deleted. A trailing participle stays only when it states a fact or mechanism ("forcing it to close two depots").
- **Existence of a source as proof of importance:** "documented in regional press", "featured in", "cited in... confirming its relevance", "his CV lists", "the filing records that". Say what the source says, with its figure, or drop the sentence. A source's existence is not a finding.
- **Vague connection:** "associated with", "connected to", "in connection with". State the relationship ("was CEO of", "taught at").
- **Challenges formula:** "Despite its X, Y faces challenges... Despite these challenges, Y continues to...", and headings such as "Challenges and legacy" or "Future outlook". Name the actual obstacle with its number, or cut the paragraph. A paper's Future work section names specific work.
- **Corrective framing:** "should be treated as X rather than Y", "should not be confused with", "does not establish", and the reversed "Y rather than X" parallelism ("a bridge between A and B rather than a replacement"). Say what the thing is.
- **Gap-filling speculation and availability disclaimers:** "specific details are limited", "not widely documented", "likely supports...", "keeps a low profile". Never fill a missing fact with a probable one; say what you didn't find, in first person (rule 7).
- **Didactic warnings:** "it's important to note/remember", "it is crucial to differentiate X from Y to prevent confusion", "always check before you use". State the consequence or cut.
- **Announcing the text:** "In this section we will discuss", "In this article we will explore", "The purpose is to provide a comprehensive understanding". Begin with the first fact.
- **Chatbot and letter boilerplate:** "Certainly!", "Of course!", "I hope this helps", "I hope this message finds you well", "Would you like me to...", "Is there anything else", "Here is a...", "You're absolutely right!" ("You're right." stays), "Thank you for your understanding and assistance", "We remain committed to... and are open to further guidance", "As of my last knowledge update". Also "I'm committed to ensuring", "I urge you to", "I have carefully reviewed", "apologies for any inconvenience", "please point out any specific issues": a clerk's register, not the author's.
- **Stacked figures:** a negation, a triad and a metaphor in one passage ("not a mirror but a portal", "wear a press badge like armor"). One figure per piece at most (section 2); keep none in argument.
- **Meta-leak:** no commentary on the writing's own tone, neutrality or compliance inside the text ("in a neutral tone", "to avoid promotional language", "all claims verified"). Do the thing; don't announce it.
- **Notability and presence talk:** "independent coverage", "major media outlets", "maintains an active digital presence", "Awards and recognition" headings. Name the outlet and what it reported, or cut.
- **Destination hygiene:** no bold in running prose except a defined term at first mention; no Markdown (`**`, `###`, `---`, backticks) in Word, email or Jira output; no placeholders left behind (`[Your Name]`, `XX`, `TBD`, "INSERT"); no `utm_source=` or other tracking parameters in any URL; no inline-header lists; no headings in a message under about 150 words. Every citation must resolve to the paper it names and a book citation needs a page. A DOI that opens a different paper is a fabrication.
- **Change descriptions:** a commit message, Jira comment or edit note says what changed ("Added the 2026 table, removed the duplicate row"). It never assures quality ("improved clarity and flow", "ensured neutrality"), never lists what was "preserved" or "retained", and never stresses that content is "sourced" or "verified".

### Persuasive authority tropes: remove
`"The real question is / At its core / What really matters / Fundamentally / The deeper issue"`

### Vague attributions: name the source or cut
`"Industry observers / Experts argue / Some critics"`: name who, or drop the claim.

---

## 5. Process

1. **Point and argument:** write down the one point and the argument for it. Collect the
   facts: the strongest first, then the other concrete ones beside their neighbours.
2. **Reader and sample:** who reads it? If you have a sample of the target outlet's or
   person's prose, read it before drafting and match its texture (paragraph lengths, where
   quotes sit, how often sources are re-tagged, its verbs and its loose joins). Never
   borrow its facts, names or phrases.
3. **Unities:** fix pronoun, main tense and mood.
4. **Draft** from the opening down: claim first, number behind it, facts in their
   neighbours' order, an incidental fact last.
5. **Editing pass (Zinsser):**
   - Bracket every word and sentence that does no work. Delete the brackets.
   - Swap long words, fad words, euphemisms and noun-verbs for plain ones.
   - Turn concept nouns and passives into people doing things.
   - Cut little qualifiers. Leave one plain evidence-gap sentence if needed.
   - Break a run of long sentences at a period; leave the rest alone.
   - Find the natural stopping point and cut everything after it.
   - Read it aloud. Fix anything you wouldn't say to the reader's face.
6. **Structure edit** (every piece longer than a short message): edit the draft in place
   with `references/edit_pass.md`. Never regenerate it.
7. **Check:** would the author put their name to it, and would Zinsser let it through?

---

## 6. Checklist (run before delivering)

- [ ] One point; the first sentence carries it, with at most one interpretive clause, attributed or tied to a figure
- [ ] Claim first, number behind it; totals and breakdowns after the mechanism
- [ ] Facts in their neighbours' order, not sorted by topic or importance
- [ ] Strongest evidence first; other related facts kept; only repeats, filler and facts unrelated to the core idea cut
- [ ] One core idea stated in a sentence; each paragraph does one job for it
- [ ] Every related fact used, including any that cuts against the idea, as the counter-argument
- [ ] Advice text: addressed to "you", one standout figure, steps in the order the reader acts, specifics from the author's practice (asked for, not invented)
- [ ] Why it matters said once, tied to a fact; no standalone stakes line
- [ ] Paragraphs uneven in length; no run of three similar sentences or paragraphs
- [ ] Colour sparse: plain verbs, one or two vivid words, no unsupported idiom
- [ ] Title or headline: four to eight words, one clause, sentence case
- [ ] Ends on a plain fact; no summary, no moral, no promoted quote
- [ ] Compact but not clipped: connecting words kept at real turns
- [ ] No hedge or concession opener; only a sequence or condition clause may lead a sentence
- [ ] No staged reveal, no aphorism after a fact; a coined term is defined in plain words where first used
- [ ] No bare relative clauses stacked on a noun; requirements use "must" and share a subject
- [ ] No jargon, fad words, noun-verbs, euphemisms or concept-noun chains
- [ ] No little qualifiers; any evidence gap stated once, plainly
- [ ] First person for the author's own actions, never "someone should"
- [ ] A verdict is tied to the action that caused it, stated in first person
- [ ] No dramatized framing of neutral process events; no conclusion asserted before its evidence
- [ ] No "where X sits/lives"; examples given in their own "For example," sentence, not an em-dash aside on the claim
- [ ] Written from notes: no run of six or more words copied (names, numbers, quotes aside)
- [ ] Dashes: Zinsser's two uses only, at most one per paragraph
- [ ] No exclamation points, no slang acks; correct capitals at every length
- [ ] Warm and plain: direct, never cold
- [ ] Every negation reads as speech: contracted auxiliary, article kept ("didn't run a chase", not "ran no chase")
- [ ] No "hold/carry/capture" for what a text or corpus contains; every verb has its object stated
- [ ] Every comparison names the second term; no step, stage or method decides, chooses or wants; no "test of it" style nouns with a bare pronoun
- [ ] Every "it", "that", "one", "several" and "none" points to a named thing in the same or previous sentence, with a count where one is meant; papers are "reviewed", not "read"
- [ ] Each tool, dataset or method is introduced with a clause and a reference at first mention; each stated count ("one question") matches the text
- [ ] Each verb fits its object (a method is applied, a query is run); colons only before a list or quotation, not between two clauses
- [ ] After a style correction, the whole text was searched for the same pattern and every instance fixed
- [ ] No `-ing` tail or "creating/driving/contributing" clause that asserts an unmeasured effect; no source's existence offered as proof of importance
- [ ] No corrective framing ("rather than", "does not establish", "should be treated as"), no availability disclaimer, no speculation filling a gap; any gap is first-person and specific
- [ ] No announcement of the text, no letter or chatbot boilerplate, no clerk's register
- [ ] No "associated with" for a relationship that can be stated; no "Despite... faces challenges" formula; no "refers to" lead
- [ ] No cluster of flagged words (section 4 lists); no dash-negation-triad aphorism; replacements for dashes chosen by sense, not always a period
- [ ] Destination hygiene: no stray Markdown or bold, no placeholders, no tracking parameters, citations resolve and carry pages
- [ ] Commit, Jira and edit notes say what changed, with no quality assurance or "preserved" statements
- [ ] Edit pass done in place (`references/edit_pass.md`)
