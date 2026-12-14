# AI Voice Quality Assessment
A human-in-the-loop review protocol for synthesized and human-edited narration or dubbing. Original portfolio methodology, not an ElevenLabs internal rubric.

## Review procedure
1. Confirm permission, target audience, language and approved source text.
2. Make randomized take IDs; compare at matched playback levels on headphones and speakers.
3. First listen for overall naturalness, then compare against transcript and glossary.
4. Record every actionable defect with timecode and proposed repair.
5. A language-qualified reviewer signs off pronunciation, meaning and cultural appropriateness. Dubbing additionally requires sync and performance alignment checks.
6. Run technical QC separately; fail missing readings rather than guessing.
7. Recheck all repaired sections in context and compare edited output to original.

| Dimension | 1 — unacceptable | 3 — usable with editing | 5 — ready |
|---|---|---|---|
| Accuracy | Omitted or altered meaning | Minor repair required | Exact authorized meaning |
| Pronunciation | Frequent errors | Occasional ambiguous word | Clear, glossary-consistent |
| Pacing | Disruptive gaps or rush | Local timing edits | Natural thought groups |
| Expression | Inappropriate emotion | Uneven emphasis | Intent and character fit |
| Audio integrity | Severe artifacts | Isolated artifact | Clean and consistent |

Scores 2 and 4 indicate intermediate observations. Proposed gate: all ratings >=4, no unresolved critical defect, editorial and technical approval. Averages never override missing words, meaning changes, consent or confidentiality failures. Use two reviewers where possible; reconcile disagreements with the original material. Do not infer an actual listening score without audio evaluation.

## Included template
Use `review-log.csv` for evidence and repair tracking. The example row is a fictional structural placeholder, not an actual evaluation.
