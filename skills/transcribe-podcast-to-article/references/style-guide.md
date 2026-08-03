# Article-Style Podcast Transcript Guide

## Goal

Turn spoken podcast audio into a readable article transcript. Preserve what the speaker said, but remove delivery artifacts that only exist because speech is improvised.

## Keep

- The speaker's original wording and order of ideas.
- Rhetorical questions, first-person phrasing, emphasis, and repeated keywords when they carry meaning.
- English terms, book titles, acronyms, app names, and proper nouns.
- Casual tone when it is part of the podcast voice.

## Clean

- Add punctuation: `，。？！：；、（）《》“”`.
- Rebuild paragraphs by logical theme, not length or ASR segment boundaries.
- Add Markdown headings for topic changes.
- Review heading boundaries after drafting: headings should not split a sentence, detach transition/setup sentences from the section they introduce, or leave orphaned fragments before or after the heading.
- Collapse verbal spelling and word explanations:
  - `PARA, P, A, R, A` -> `PARA`
  - `他姓吴，口天吴` -> `吴`
- Remove non-semantic filler:
  - `嗯`, `呃`, `uh`, `um`, `well`
  - repeated `那个那个`, `这个这个`
  - false starts that do not add meaning
- Remove repeated oral scaffolding when it is purely mechanical, but keep wording around it.

## Paragraphs

Treat paragraphing as a semantic editing pass. First map the sequence of ideas in a section, then place breaks where the speaker changes the subject or the function of the discussion.

- Keep one logical theme and its supporting explanation, evidence, examples, and conclusion together. A coherent paragraph may be long.
- Start a new paragraph when the speaker introduces a new factor, list item, argument, mechanism, recommendation group, or clearly signaled topic.
- Put transition language such as `然后呢再说到……`, `接下来一个因素……`, or `讲完了……` at the start of the new paragraph. Never leave the first sentence of a new theme at the end of the previous paragraph.
- Keep a question with its answer and a setup sentence with the explanation it introduces unless either begins a genuinely separate subtopic.
- After drafting, assign each paragraph a short label. Split it if it needs two unrelated labels; merge adjacent fragments if they share one label.

For example, a summary that announces `光、酒精和温度` should have a short overview paragraph, followed by separate logical blocks for blue light, alcohol, and temperature. Blue light may then divide into mechanism, recommendations, and consequences. The sentence that introduces alcohol belongs to the alcohol paragraph, not the end of the blue-light paragraph.

## Metadata and Glossary

Before the article pass, read available episode metadata: title, description, RSS notes, official chapters, and source URL. Extract a short glossary for names, book titles, app names, acronyms, and repeated technical terms.

Use the glossary to fix safe ASR errors, but do not invent terms that are not supported by metadata or transcript context.

## Do Not

- Do not summarize or paraphrase.
- Do not translate unless the user asks.
- Do not include timestamps unless requested.
- Do not transcribe background music, intro song lyrics, outro humming, applause-only moments, or non-speech ambience.
- Do not "improve" the argument by adding ideas the speaker did not say.
- Do not overcorrect into formal essay prose. It should still sound like the speaker.

## Headings

Prefer meaningful headings over timestamp headings. Sources for headings, in order:

1. Official chapter list or RSS show notes.
2. Clear spoken signposts such as "第一个误解", "第二步", "总结来说".
3. Topic shifts inferred from the transcript.

Use `##` for major sections and `###` only for genuine subsections.

After placing headings, read the paragraph before and after each heading. Move lead-in sentences into the new section when they introduce that section's topic, and keep the previous section ending as a complete thought.

When official chapters exist, use them as the default article-pass units. Polish each chapter as a coherent section, then do a final boundary pass across adjacent chapters to catch misplaced setup sentences.

## Punctuation Heuristics for Mandarin ASR

- Reconstruct sentences from syntax and meaning; do not treat Whisper segment boundaries or pauses as sentence endings.
- Join fragments that form one grammatical sentence, especially dependent clauses beginning or ending with `因为`, `所以`, `如果`, `但是`, `而且`, or `就是`.
- Use `。` when a complete thought ends.
- Use `？` for rhetorical and explicit questions.
- Use `：` before examples, lists, and quoted internal thoughts.
- Use `；` to separate long parallel clauses.
- Use commas to restore breathing points, not after every phrase.
- Use quotes for remembered or imagined speech:
  - `大家就会想：“我明明记得它在这里，怎么找不到？”`

## Final Review

Before delivery, scan the opening, tail, every heading boundary, and glossary-sensitive terms. Confirm the transcript has no timestamps, no background music lyrics, useful headings, complete paragraphs, and wording that is preserved rather than summarized.
