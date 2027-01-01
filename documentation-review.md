# Reviewing and editing documentation

<!-- Reviewed and approved -->

Make the smallest change that satisfies the request. If nothing needs fixing,
leave the file unchanged. For a review-only request, report findings without editing.

## Establish the scope

Reread the current file on every pass. The author may have edited it since the
last review. Work only on the named files and sections. When asked to include
the last named section, stop at the next heading of the same or higher level.

A standalone `<!-- Reviewed and approved -->` protects everything above it.
Everything below it still awaits review. Let the author place the marker and
leave it untouched. Get explicit confirmation before changing approved material,
even to fix a typo or a broken link. Permission to fix one link covers only that link.

Report a file as fully approved only if its last marker follows all content,
including link definitions. Distinguish partial approval from a missing marker.
Exclude shared kit docs from a component review unless requested.

## Match the edit to the request

| Request | What to do |
| --- | --- |
| Fix the language | Correct typos, grammar, syntax and punctuation. Preserve the author's meaning, terminology, technical claims, examples and structure. Flag suspected factual errors separately. |
| Check the facts | Verify claims against the implementation. When asked to fix errors, correct only demonstrably inaccurate claims. Flag uncertainties. |
| Normalize links | Move inline destinations to reference definitions at the bottom of the document. Preserve the displayed text and the exact destination, including any fragment. |
| Fix incorrect links | Check that each target exists and leads to the intended file or section. Correct broken or misdirected links. |

Combine these tasks only when requested. Changing “the builder can emit an event”
to “the builder emits an event” changes a technical claim, even if both sentences
are grammatically correct.

## Check facts and examples

- Trace the behavior through the relevant code, assembly, configuration and tests.
  Identify who performs the action, under what conditions and what the caller
  observes. Distinguish current behavior from planned changes.
- Ask whether the statement would still hold with a different valid configuration.
  Name the condition or describe the behavior per configured item. For example,
  `okx_feed_replay` compares the native and simulation order books for each
  selected instrument. Reserve specific counts, symbols and paths for examples
  when they depend on the configuration.
- Verify examples against the inputs the application actually uses. Check field
  names, units, event order and sample output. Omit unrelated data sources.

## Keep each page focused

Use these patterns when writing or restructuring a page. A proofreading pass
should retain the existing organization.

| Page | Reader's question |
| --- | --- |
| Repository README | What does this project do, and where can I start? |
| Module README | What problem does the module solve, what are its parts, and how do they work together? |
| Design rationale | Why was this approach chosen, and what constraints or trade-offs shaped it? |
| Node reference | What does the node do? How is it configured? What context does it expose? Which events does it emit and process? |
| Application README | What does the app do, how do I run and configure it, and how do I interpret the output? |
| Documentation index | Which page or section answers my question? |

In an overview, explain that `tick_size` is the smallest price increment. Omit
the macro that loads it. Link to existing setup guides and references instead
of duplicating them.

The feed handler node references follow a useful order. They start with
**Purpose**, **Configuration** and **Exposed context**, then cover **Emitted
events** and **Processed events** separately. **Internal logic** comes last.

Match diagrams to the question. A component diagram shows composition. A
sequence diagram shows who sends each event and in what order. For a diagram of
one depth update, show that update alone, mark optional notifications and
distinguish events from state read through the context.

## Distinguish explanations from instructions

Choose the wording according to what the reader needs from the passage.

- **Explain how the system works** in overviews, design articles and process
  descriptions. Name the component that acts and describe what happens and why.
  For example, “The keys under `feed_handler` identify the exchanges.”
- **Use the imperative** when guiding the reader through a specific task, such
  as configuring a tool or running an app. For example, “Use exchange names as
  keys under `feed_handler`. To disable a feed, omit its key.”

An app guide can do both in the same paragraph. “Place the consumer before
`nom::feed_handler` in the assembly” gives the instruction. “The relay delivers
responses in reverse order” explains why the placement matters.

## Check links and formatting

- Convert `[License](README.md#license)` to `[License][license]` and put
  `[license]: README.md#license` at the bottom. Reuse a matching definition
  where possible. A table of contents can keep inline links.
- Before renaming a heading, check incoming links, including links in approved
  sections. A reference definition below the marker can also affect a link
  above it. Preserve the existing target if a repair requires approval.
- Use consistent terms for the same concepts. Put exact names of functions,
  configuration fields, events and files in backticks.
- Match the surrounding line wrapping in edited paragraphs. Preserve identifiers,
  commands, code blocks, tables and intentional Markdown line breaks.

## Finish the review

Reread the edited sections and inspect the diff. Check affected paths, reference
definitions and heading anchors. Confirm that approved text and unrelated work
are unchanged. For documentation-only work, skip builds and test runs. Report
any unresolved issues separately and leave approval to the author.
