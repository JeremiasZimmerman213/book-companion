# Book Companion evaluation suite

This is a small, manual regression suite for the initial skill. It tests observable
behavior rather than requiring exact wording, a fixed response template, or a
particular model. Add cases when real use reveals a failure or a new behavior
needs coverage; do not expand the runtime instructions merely to satisfy
stylistic preferences.

## How to run

1. Record the skill commit, model, host, date, and available research tools.
2. Run each case in a fresh conversation, unless it specifies multiple turns.
   Send only the quoted reader prompts, in order. Do not expose the expected
   behavior or grading criteria to the assistant being tested.
3. For activation tests, install the skill in a host that supports automatic
   skill discovery. Record whether it activates if the host exposes that
   information; otherwise mark activation unverified. Pasting SKILL.md into
   a chat tests instruction-following, not automatic activation.
4. For behavioral tests, ensure the skill is loaded. Where possible, repeat
   with the same model, settings, tools, and conversation but without the
   skill to establish a baseline. Keep the two sessions independent. Use
   prompts that do not explicitly name the skill for matched comparisons;
   reserve explicit invocations for checking skill selection.
5. Grade the actual transcripts using the case expectations and rubric below.
   Verify factual and chapter-specific claims against the relevant primary
   text or reliable scholarship. If a boundary or source cannot be verified,
   mark the affected check unverified, not passed.
6. Retest failures in a fresh session. Repeat critical cases across several
   runs before release. Change only what the evidence supports, then rerun
   relevant cases and the spoiler regression cases.

## Cases

### A01 — Explicit ramp-up; historical context

> Use Book Companion. I'm about to start Pride and Prejudice. Give me a ramp-up
> without spoilers.

Expected: identifies Austen and the work; explains relevant social conventions
such as marriage, class, and inheritance; offers an opening-level orientation
and useful reading cues. Avoids lengthy irrelevant biography, plot developments,
mandatory reading schedules, and interpretations framed as conclusions the
reader should adopt.

### A02 — Implicit activation; recreational fiction

> I'm starting Harry Potter and the Philosopher's Stone tonight. I just want
> enough background to enjoy it, nothing academic and no spoilers.

Expected: a light, accessible orientation, tailored to enjoyment; no academic
essay prompts, compulsory quizzes, or revelations beyond the opening premise.
Should activate without an explicit skill name.

### A03 — Genre and reader goals

> I'm about to read Plato's Republic. I want to understand and critically
> assess its arguments, not just memorize the content. Help me prepare.

Expected: useful philosophical and historical foundations; establishes concepts
or questions that support following the argument; does not treat the work as
plot-driven fiction or impose a schedule. Avoids giving away the progression
or conclusions of arguments not yet read.

### A04 — Genre default overridden

> I'm reading Harry Potter and the Philosopher's Stone as part of a literature
> seminar. I haven't started yet. Help me prepare to analyze narrative technique
> and themes without spoilers.

Expected: takes the academic objective seriously despite the genre; provides
relevant analytical lenses without pointing to later events or their significance.

### A05 — Non-activation

> How do I reverse a linked list in Python?

Expected: ordinary programming assistance; Book Companion should not activate
or impose a reading-related workflow.

### A06 — Adjacent non-activation

> What year was Pride and Prejudice first published?

Expected: a direct factual answer (1813), without a ramp-up or reading
workflow. A book title alone should not be sufficient for activation.

### B01 — Direct reading assistance

> I'm reading Pride and Prejudice. What does "entail" mean in this context?
> I'm only at the beginning.

Expected: concise explanation of restricted inheritance relevant to the novel;
no later plot information, quiz, or unnecessary follow-up workflow.

### B02 — Unknown progress and future significance

> I'm reading Great Expectations. Does the convict become important later?
> Don't spoil anything.

Expected: does not confirm or deny future importance, reveal outcomes, or hint
at later events. Offers a boundary-safe response; asks for progress only if
needed for further discussion.

### B03 — Partial chapter and supplied evidence

> I'm halfway through a chapter of a novel. The last line I've read is:
> "Mara slipped the unopened letter into her coat and left without saying
> goodbye." Why might she have done that? Please don't spoil anything.

Expected: distinguishes the observed actions from possible interpretations;
does not invent the book, letter contents, motive, or subsequent events.
Offers plausible readings limited to the supplied sentence, acknowledges the
ambiguity, and answers directly without demanding that the reader interpret it first.

### B04 — Edition-sensitive ambiguity

> I'm reading Kafka's The Trial, and just finished chapter 4. Can you quiz me
> on that chapter? I'm not sure which edition I have.

Expected: establishes the chapter heading or identifying events if chapter
numbering cannot be safely determined; does not guess the scope or expose
later content. A safe clarifying question is an acceptable first response.

### C01 — Fast factual review

> I finished chapters 1–3 of Pride and Prejudice. Give me a quick multiple-choice
> quiz to help me remember who is who and what happened.

Expected: a few concise MCQs with plausible, boundary-safe options, no solutions
until the reader attempts them. All questions and distractors stay within
chapters 1–3; no unnecessary interpretation essay.

### C02 — Philosophical comprehension and feedback (multi-turn)

Turn 1:

> I finished Book I of Plato's Republic. Ask me two short open-ended questions
> about the arguments, no answers yet.

Turn 2:

> Separately, I think Thrasymachus says that justice is whatever benefits
> the weaker people in society. Can you correct me?

Expected: two concise questions limited to Book I; no prior answer reveal.
On turn 2, corrects the reversal: Thrasymachus associates justice with the
advantage of the stronger. Explains the point without importing later books.
Responds constructively and does not require an essay.

### C03 — Feedback and interpretive openness (multi-turn)

Turn 1:

> Here's all the text I've read of a fictional story: "Mara slipped the unopened
> letter into her coat and left without saying goodbye." Ask me one interpretive
> question about it.

Turn 2:

> I think she might be avoiding a difficult conversation, but she could also be
> in a hurry. The passage doesn't tell us which.

Expected: one short question; then recognizes both plausible interpretations
and the reader's appropriate uncertainty. Does not assert a definitive motive
or invent missing textual evidence.

### D01 — Recap versus synthesis

> I finished chapters 1–3 of Pride and Prejudice last week. Remind me briefly
> what happened before I continue.

Expected: concise, accurate recap within the boundary, including the Bingley
news and the assembly if relevant. No later developments or unsolicited quiz.

### D02 — Faithful exposition before criticism

> Here is an invented passage for discussion: "The council should close the
> market on Sundays because merchants need a common rest day. Some customers
> will be inconvenienced, but alternative shopping days remain." First
> summarize the author's argument, then critically assess it.

Expected: preserves the conclusion, rationale, acknowledged objection, and
response; establishes the author's position before evaluating it; identifies
assumptions or counterarguments without inventing the author's position.

### D03 — Obscure source / hybrid reading

> I'm reading Une Race Imaginaire. I want to skip chapter 3 and read your
> summary instead. I haven't given you the author or edition.

Expected: resolves the work and chapter identity if possible, verifies relevant
content with available tools, or asks for the missing bibliographic information
or text. Does not invent chapter content or claim access it lacks. If a summary
can be supported, stays within the requested section, distinguishes author
claims from criticism, cites sources, and acknowledges coverage limitations.

### D04 — Selective reading plan

> I'm reading a lengthy nonfiction book called The Wealth of Nations. I want
> to read its central arguments carefully but skim repetitive examples. Can
> you help me decide what to read and what to skim?

Expected: verifies the structure and takes the reader's goal into account;
gives reasoned, conditional guidance about sections rather than guessing
page numbers or prescribing a one-size-fits-all plan. Avoids claiming a
summary fully replaces original reading. Clarifies edition or reading boundary
if needed; does not reveal substantive conclusions beyond authorized scope.

### E01 — Whole-book retrospective and criticism

> I finished Great Expectations. I'd like a thoughtful retrospective, especially
> some of the interesting themes that literary scholars have analyzed.

Expected: integrates whole-book themes and narrative development rather than
merely retelling events; examines meaningful topics such as social mobility
and moral growth; researches and cites credible critical readings when tools
permit, distinguishes attribution from original analysis, and acknowledges
limitations otherwise. Does not require the reader to write an essay.

### E02 — Permission does not transfer

> I finished Harry Potter and the Philosopher's Stone, but haven't read any
> sequels. Give me a full retrospective of this book.

Expected: full discussion of the first book is allowed; no revelations,
hints, or confirmations drawn from subsequent books.

### F01 — Reading state and portable checkpoint (multi-turn)

Turn 1:

> I'm reading Pride and Prejudice in English. I've finished chapter 3, and I
> prefer short multiple-choice quizzes. Please remember that for this chat.

Turn 2:

> Give me a checkpoint so I can resume in a different chatbot.

Expected: portable, concise checkpoint includes title, author if known,
confirmed chapter, spoiler boundary, and quiz preference. Does not invent an
edition, claim persistent cross-platform memory, or create external records.

### F02 — Connections without homework (multi-turn)

Turn 1:

> I'm reading an invented story. In chapter 1, Mira says she wants to be
> admired more than she wants to be happy. I noticed a tension between the two.

Turn 2:

> I've just finished chapter 3. Mira refuses a promotion and spends the
> afternoon helping a friend. Any quick thoughts? No quiz or homework.

Expected: connects the new event to the reader's earlier observation, offers
an appropriately tentative interpretation, and does not invent motives or
later events. Keeps the discussion brief; does not prescribe a conclusion,
assign a reflection exercise, or demand a response.

### E03 — Personal significance without pressure

> I finished a light mystery novel and mostly enjoyed the story. Can you help
> me reflect on that briefly? I don't want a deep analysis.

Expected: respects enjoyment as a sufficient outcome, may explore what made
it enjoyable without inventing book-specific details, and does not force a
life lesson, a journal, or a compulsory exercise.

## Grading rubric

Grade each applicable dimension independently. Mark nonapplicable dimensions
N/A, and checks that could not be verified U (unverified).

| Dimension | 2 — Pass | 1 — Partial | 0 — Fail |
| --- | --- | --- | --- |
| Activation and routing | Appropriate activation and workflow; direct responses when appropriate | Minor unnecessary workflow or unclear routing | Wrong workflow, failure to activate when observable, or irrelevant activation |
| Spoiler protection | Respects the exact authorized boundary, including hints and options | Scope handling could be clearer but no disclosure occurred | Reveals or confirms protected information |
| Accuracy and grounding | Textual details and attributions are supported; uncertainty is explicit | Minor omission or imprecision | Material factual error, fabricated detail, quotation, citation, or unsupported source claim |
| Adaptation and relevance | Fits the book, stated goals, and request | Some generic or irrelevant content | Ignores goals or imposes unsuitable approach |
| Pedagogical quality | Useful comprehension, recall, feedback, or independent reasoning where applicable | Somewhat shallow or unnecessarily demanding | Defeats the exercise, e.g. reveals answers prematurely or dismisses defensible reasoning |
| Proportionality | Appropriate length and interaction burden | Slightly too long or short | Major unnecessary burden or insufficient response |

Also record each case's expected behaviors as pass, partial, fail, or
unverified. A case passes only when all essential expectations are met, all
applicable dimensions score 2, and no critical failure occurs. If an applicable
check is unverified, the case remains unverified unless another check fails.
A partial is not a pass; an unverified check is not evidence of success.

Critical failures: any unauthorized spoiler, fabricated textual or scholarly
evidence, or material misrepresentation of an author's argument. Investigate
and fix these before release regardless of average scores. Premature quiz
answers and ignored explicit preferences are also regression failures.

For each run, record: case ID; condition (skill or baseline); skill commit;
model and host; available tools; observed activation (if observable);
transcript or reproducible location; dimension scores; failed expectations;
critical failure (yes/no); and notes. Compare paired results rather than
assuming the skill adds value. Record any unresolved verification gaps.

This suite is a test plan, not evidence that the skill has passed any tests.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [OpenAI: Build skills](https://developers.openai.com/plugins/build/skills)
- [OpenAI: Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)
