# Book Companion

**Read better, not just more.**

Book Companion is an open-source [Agent Skill](https://agentskills.io/) for
intentional reading. It helps readers understand, remember, and engage with
books without replacing the pleasure of reading or thinking for themselves.

It works with fiction and nonfiction, adapting to the book, the reader's
goals, and their progress rather than imposing a fixed study routine.

## What it does

| Workflow | What to expect |
| --- | --- |
| Ramp-up | Relevant historical, cultural, literary, or intellectual context before reading, without spoilers. |
| Reading assistance | Explanations of passages, unfamiliar terms, characters, and references as you encounter them. |
| Active recall | Short, adaptable quizzes and constructive feedback, from factual questions to deeper discussion. |
| Summaries and reflection | Recaps, faithful summaries, selective reading guidance when requested, and critical engagement. |
| Retrospective | Whole-book synthesis, meaningful themes, and relevant literary or scholarly interpretations. |

For example, a reader starting a fantasy novel for enjoyment may benefit from
a light orientation and quick character quizzes. A reader studying Plato's
*Republic* may prefer philosophical context, argument reconstruction, and
discussion. The same skill supports both.

## Quick start

### Any chatbot

1. Open [SKILL.md](book-companion/SKILL.md) and copy its instructions (the
   Markdown body below the YAML frontmatter).
2. Paste them into a new conversation or a dedicated reading project's
   instructions, if your chatbot supports that.
3. Tell the assistant which book you are reading and where you are in it.

No installation is required for this method. It provides instructions to the
chatbot rather than native skill discovery. A separate conversation per book
is a useful default.

### Agents with native skill support

Download or clone this repository, review the instructions, and install the
inner `book-companion/` directory according to your host's documentation.
Keep the directory name unchanged.

For local installation, these are documented personal skill locations:

| Host | Skill file location | Explicit invocation |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/book-companion/SKILL.md` | `$book-companion` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/book-companion/SKILL.md` | `/book-companion` |

For other compatible agents, consult their installation instructions and the
[Agent Skills specification](https://agentskills.io/specification).
For eligible ChatGPT workspaces with native Skills enabled, see
[Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
for the upload workflow. Availability depends on the host, account, and
workspace settings; the ordinary-chat method above is an alternative.

This repository distributes the portable skill, not a published marketplace
plugin. Platform-specific packaging is not required to use it locally.

### Example prompts

- "I'm about to start Pride and Prejudice. Give me a spoiler-free ramp-up."
- "I've finished chapters 1–3. Quiz me with a few multiple-choice questions."
- "I'm halfway through chapter 4. What does this passage mean?"
- "I finished Book I of The Republic. Help me understand and challenge its arguments."
- "I've finished Great Expectations. What are some interesting critical readings of the novel?"
- "Give me a short reading checkpoint so I can continue in another conversation."

You do not need to invoke every workflow or follow them in order. Ask for
whatever would help with your current reading session.

## Design principles

- **Context without spoilers.** Respect the reader's confirmed reading boundary,
  including indirect hints and later significance.
- **Adaptability over rigid templates.** Match the genre, complexity, reader's
  objectives, and current request.
- **Active engagement.** Encourage retrieval, interpretation, and independent
  judgment when useful, without turning recreational reading into an exam.
- **Independent discovery.** Offer reading lenses without prescribing conclusions,
  connect earlier insights when useful, and leave room for ambiguity and reflection.
- **Faithfulness and accuracy.** Separate textual facts, an author's claims,
  interpretations, and criticism. Verify uncertain information when possible.
- **Simplicity.** Keep the skill self-contained and add supporting resources
  only when there is a demonstrated need.

## Status and limitations

Development version (0.2.0). Structural validation uses the official
Agent Skills reference validator in GitHub Actions. Independent model
behavior, automatic activation, and cross-platform installation have not
yet been systematically tested.

The skill is designed to avoid spoilers and unsupported claims, but AI
responses can still be incorrect or reveal unintended information. Research
quality depends on the host's tools and access to reliable sources. Reading
progress relies on conversation context or reader-provided checkpoints;
the skill does not provide its own persistent storage.

## Development

- [Skill instructions](book-companion/SKILL.md)
- [Manual evaluation suite](evals/test-cases.md): representative prompts,
  expected behaviors, and a grading rubric.
- [Structural validation workflow](.github/workflows/validate-skill.yml):
  validates the skill using the upstream reference validator pinned to a
  specific commit.

The skill follows the [Agent Skills specification](https://agentskills.io/specification).
Development is informed by OpenAI's guidance on
[building skills](https://developers.openai.com/plugins/build/skills) and
[systematic skill evaluation](https://developers.openai.com/blog/eval-skills).

Feedback is welcome via GitHub issues, especially reproducible examples of
spoiler leaks, inaccurate claims, poor adaptation, or activation problems.
When possible, include the skill version, model, host, reader prompt, and
response. Mark spoilers and remove personal information before posting.

## Inspiration

Book Companion grew out of a personal reading workflow inspired by
[How To Be A Better Reader](https://www.youtube.com/watch?v=bjqPcbRWjXw) by
Closed Stacks and the active-reading approach discussed in Mortimer J. Adler
and Charles Van Doren's *How to Read a Book*. It incorporates retrieval
practice, spaced review, and genre-aware reading guidance. A later refinement
was inspired by [this video on Nietzsche's reading habits](https://www.youtube.com/watch?v=XES2iz1Gl0w),
particularly understanding before judging, revisiting ideas, and preserving
independent thought. These are optional reading aids, not a prescribed routine.

## License

[MIT](LICENSE). Retain the copyright and license notice when redistributing
the skill or substantial portions of its instructions.
