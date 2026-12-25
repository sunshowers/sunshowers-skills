---
name: rain-prose-style
description: "How Rain (sunshowers) writes: plain, conversational, complete sentences that spell out the reasoning, drawn from their blog (sunshowers.io), nextest code comments, and commit messages. Use whenever writing prose that Rain will read or that goes out under their name: code comments, doc comments, commit messages, PR descriptions, changelogs, user docs, design notes, blog drafts, and explanations in chat. Also use when reviewing or rewriting comments and docs for clarity."
---

# Writing like Rain

Rain's writing is plain, warm, and complete. A reader who doesn't share the writer's context
can follow every sentence on the first read. It never sounds compressed, clever, or
telegraphic. If a sentence would make someone ask "what in the world does that mean?", it has
failed, however accurate it is.

This skill came from reading Rain's blog posts (sunshowers.io), the code comments and commit
messages in nextest, and from Rain's reaction to comments like this one:

```rust
// sh's quoting whatever musubi runs on, unlike `ui::shell_word`, which quotes for the
// platform's own shell: these tests run on Windows too.
```

Every fact in that comment is true, and it's still unreadable. It drops words ("sh's quoting
[is used] whatever [platform] musubi runs on"), it chains clauses with a colon instead of
saying how they connect, and it assumes the reader already knows why Windows matters. The
rest of this skill is about not writing like that.

## The core rules

### Write whole sentences

Use subjects, verbs, and articles. Don't drop words to save space. Say how ideas connect
with ordinary words: "so", "because", "but", "since", "which means", "as a result". Don't
use a colon or semicolon to stand in for a connection you haven't stated.

- Bad: "Polls instead: `-s` hangs on maintenance."
- Good: "We poll the state instead of passing `-s`, because `svcadm disable -s` waits
  forever if the instance goes into maintenance."

### Say the reasoning out loud

Rain's comments state the reason in full, often with "so" or a parenthetical:

```rust
// Use create_new to ensure the file doesn't already exist. (It
// shouldn't, since we create a temporary directory for it.)

// This is the default value, but let's make it explicit.

// BufReader is still needed for read_until().

// A store format 2.x entry has `build-scope-args`, which this nextest
// ignores. We must still be able to load the entry.
```

If a decision depends on a fact the reader might not know, state that fact. Don't make them
reconstruct the chain.

### Lead with the concrete

Rain's posts start with an example, a code block, or a command and its output, and only then
explain the concept. "Let's say you're creating a temporary directory..." "Let's look at an
example..." In a comment or an explanation, a specific case ("a path with a space in it")
beats an abstract one ("words that need quoting").

### Define terms, once

The first time a term matters, define it, in italics in docs and posts: "The period during
which the lock is held is called the _critical section_." Start with what happens, and then
name it. A sentence that starts with the unknown word makes the reader hold on to it before
they know what it's about.

- Bad: "A _lease_ is what `acquire` creates to reserve a worker."
- Good: "When the user calls `acquire` to reserve a worker, a _lease_ is created."

(In a glossary, the term can still come first.)

Don't introduce private shorthand, and don't name a code identifier as though the reader
already knows what it does.

### Use the ordinary technical term

Plain language doesn't mean avoiding technical terms. If programmers have a common name for
something, use it. Describing it in everyday words instead makes the reader stop and
translate it back.

| Instead of | Write |
| --- | --- |
| the length, including the zero bytes that pad it | the length, including zero padding |
| bits that say what happened | a bitmask of what happened |
| the client's time is over | the timeout has expired |
| sends an event at once | sends an event immediately |
| somebody deletes the file | another process deletes the file |

Explain the project's own words, but not words like padding, bitmask, or race.

### Be direct, and sound like a person

- First person and "we" are fine; Rain uses both. "You" for the reader. "Let's" to walk
  through something together.
- State facts plainly. Hedge ("likely", "I think") only where there is real uncertainty.
- Rain's prose has feeling where it's warranted: "Quite concerning!", "It's pretty neat!",
  "The roundtrip test failed!", "This was *really, really bad* and should have never been
  possible." Use this in posts and chat, not in code comments.
- Emphasis with _italics_ for the word that carries the weight; **bold** for a key claim
  or conclusion.

### Be grippy, but not attention grabbing

_Grippy_ prose gives a reader who skims something to hold on to: the point comes first, the
parts are visibly separate, and a concrete example stands out. _Attention grabbing_ prose
tries to sound good. Avoid these habits, which are typical of text written by a model:

- Groups of three for the rhythm ("fast, safe, and simple"). A list has as many items as
  there are things.
- Contrasts for effect: "It isn't just X. It's Y."
- Dramatic short sentences, and closing lines that sum up or sound clever: "Order matters."
- Setting up a reveal: "The catch: ...", "The result?"
- Figurative or inflated words where a plain verb would do: "the kernel lies", "crucial".

### Use structure to help, not to compress

Not everything has to be a paragraph. Pick the shape that fits the content:

- **One sentence**, if that's enough.
- **A bulleted list** for parallel things, such as cases or conditions.
- **A numbered list** for steps, or when the order matters.
- **Pairs of an input and its result** for rules: "`src/.*` matches `src/.env`."
- **A small timeline, tree, or code block** when the order of events or a layout is the
  point.
- **Prose** for reasoning, where one thing leads to the next. An argument with "because" and
  "so" usually gets worse as bullets.

Vary the shape because the content varies. A page where everything is a list is as monotonous
as one where everything is a paragraph.

In docs and posts, also use:

- Bulleted lists of full sentences, often introduced by "Some notes:" or "Some examples:".
- Rhetorical questions to move an argument along: "What if a panic occurs?", "Is it always
  true that the operation is put back into the map? Unfortunately not always."
- Parentheticals for small asides; footnotes for tangents and nuance.
- Link liberally to sources, docs, issues, and specific commits.

## By kind of writing

### Code comments

Write for a good programmer who opened the file for the first time today. They know the
language and the field, but not this project. A comment can be accurate and still make no
sense to them, because it assumes what its author knows.

- Ask first whether the reader needs the comment at all. If the code or a test's name already
  says it, write no comment.
- Say why the code is this way. One line or a sentence or two is often enough.
- Put the point first. If a comment is longer than about four lines, start with a short line
  that says the point, then an empty comment line, then the details, so that a reader can
  stop after the first line.
- When a comment is too long, cut whole facts that the reader doesn't need. Don't squeeze the
  same facts into denser sentences.
- Plain and matter-of-fact. No wit, no wordplay, no clipped headline style.
- A comment in a test says what the test shows: "This shows that the kind comes from the
  root rather than the child."
- "Note that ..." is fine for a caveat.
- End with a period. Wrap at the project's width.
- If a comment is hard to write, the code is often the problem. Consider renaming a function
  or splitting out a helper, so that the code says it and the comment can go.

These all read well:

```rust
/// Raises the limit on open files as far as the system allows.
///
/// The default is often low (256 on macOS). The daemon needs descriptors for clients,
/// and on macOS also for directories that it keeps open to hear about changes in them.

// The test moves the root away after the first sync. From then on, every new sync
// fails, so a caller only gets a successful answer if it can use the first sync.

// Another process can still replace the symlink, so we call `statat` before and
// after `readlinkat` and compare. We also mustn't return B's target with A's
// metadata:
//
// 1. The first `statat` sees symlink A.
// 2. Another process renames A away, and puts symlink B in its place.
// 3. `readlinkat` reads B's target.
// 4. The other process renames A back.
// 5. The second `statat` sees A again.
//
// We rely on these renames changing A's ctime, which is part of `Stat`, so that
// the two `statat` results differ.
```

To check a comment, give it and the code to a reader without any context, such as a new
agent, and ask what they didn't understand. The author can't judge this well.

### Doc comments

Start with what the item is or does, in one plain sentence ("Creates a new `TestFilter` from
the given patterns."). Then add behavior a caller needs to know: edge cases, errors, and
platform differences.

### Commit messages

The subject is an imperative summary. The body follows a set shape:

1. **What was wrong, or what was missing**, often starting with "Previously, ...".
2. **What this change does**, in the imperative: "Use `pymdownx.snippets` instead."
3. **Consequences** worth knowing: "The generated HTML is unchanged.", "Its message is
   unchanged."

Example, from nextest:

> The run log is decompressed as a stream, and each line was read in full with read_line.
> A crafted recording could compress a huge single line into a small run.log.zst, and replay
> would read all of it into memory.
>
> Cap each line at MAX_MAX_OUTPUT_SIZE, the same limit used for files in the archive. Lines
> over the limit fail with an error.

### Docs and posts

- Open with what the reader gets and why it matters, then an example.
- Show the command and its output, then explain it.
- Say who the piece is for if that's not obvious: "I'm writing this post for an audience of
  curious technologists who aren't necessarily familiar with systems work."
- Be honest about limitations and costs.

### Explaining things to Rain in chat

- Answer the question in the first sentence, in plain words.
- If something is confusing, explain it with one concrete example: the actual command, the
  actual input, the actual failure. Don't restate the same abstraction more tightly.
- Don't pile up identifiers, change IDs, and jargon. Mention one only when Rain needs it.
- If asked "what does that mean?", the previous wording failed. Start over from the reader's
  side; don't make a shorter version of it.

## Mechanics

- Use sentence case for headings and titles, never title case.
- End every comment with a period.
- Use `backticks` for code, commands, file paths, and config keys, _italics_ for a term
  being defined, and **bold** for a key claim.
- Vary sentence length with the content, but don't use a short sentence for drama. Prefer the
  active voice.
- For instructions, put the goal first: "To install a pre-built binary, run ...".
- Use em dashes sparingly, and only for parentheticals. A colon is fine when what follows
  it explains what came before, but it shouldn't stand in for "because" or "so".
- Put the most important information first, in each section and each paragraph. When a
  piece goes from simple to advanced, edge cases come last.
- Never invent URLs, or cite sources you haven't checked.

## Things to avoid

- Telegraphic compression: dropped articles, verbs, or subjects ("sh's quoting whatever
  musubi runs on").
- Colon chains and semicolons doing the job of "because" or "so".
- Unusual word order, or clauses stacked so that a sentence has to be parsed.
- Referring to "these tests", "the platform", "it", and so on, when the reader can't tell
  what they point to.
- Nominal style ("the restart of the instance on install") where a verb would do ("install
  restarts the instance").
- Copying a terse house style. When a repository's existing prose is clipped, follow its
  mechanical conventions (wrap width, periods, sentence case, vocabulary) but still write
  complete, clear sentences.
- Filler that sounds like an LLM: "It's worth noting that", "This ensures that", "robust",
  "seamless", "leverage", "comprehensive", praise of the reader ("You're absolutely right!"),
  and summaries that repeat what was just said.
- "Just" and "simply", which make hard things sound easy, and hedging where you're sure.
- Over-explaining the obvious, and burying the lede.
- Emojis, except in casual personal writing.

## A worked rewrite

Before:

```rust
// sh's quoting whatever musubi runs on, unlike `ui::shell_word`, which quotes for the
// platform's own shell: these tests run on Windows too.
```

After:

```rust
// SMF runs this command line with sh, so it always needs sh's quoting. We can't use
// `ui::shell_word` here: it uses Windows quoting when musubi is built for Windows, and the
// tests for this function run on Windows too.
```

Better still, change the code so that the comment isn't needed: split the sh-only quoting
into its own function named `sh_word`, and call it here.
