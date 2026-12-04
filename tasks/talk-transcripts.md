# Talk transcripts

Completed on December 4, 2026, on `codex/talk-transcripts`.

The 12 recordings linked from 11 talk pages now have edited transcripts, summaries, 136 topical chapters, video timestamp links, speaker labels where needed, primary resource links, and text/SRT downloads. Both versions of the topic-modeling talk are included. The downloadable text totals approximately 58,000 words.

## Transcription and editing

- Downloaded and duration-checked all source audio with ffprobe: 8.1 hours.
- Transcribed with AssemblyAI `assemblyai-stt-3-7`, English, speaker labels, punctuation, and a technical vocabulary prompt. All 12 jobs completed.
- Read every source segment and edited fillers, false starts, repeated phrasing, and punctuation. Preserved examples, caveats, demonstrations, and Q&A; checked technical names against primary references where possible.
- Merged sentence fragments split by the API when the same speaker continued, while retaining timestamp links at paragraph starts.
- Kept summaries and headings distinct from speech. Marked uncertain passages rather than guessing, and retained historical claims with a note that the advice reflects the time of the talk.
- Captions are explicitly labeled automatic, rather than represented as the edited transcript. Only trailing whitespace was normalized in SRT files.
- Preserved URLs, aliases, slides, embeds, and the linear-algebra talk’s existing written adaptation. Fixed two small introductory typos.

## Coverage

| Source under `content/talks/` | YouTube ID | Length | Chapters |
| --- | --- | --- | --- |
| streaming-machine-learning.md | `Y1-Ls5zt1h0` | 51:11 | 13 |
| linear-algebra-python-dependencies.md | `6flt_3yMNb0` | 21:23 | 9 |
| right-code-right-place-right-time.md | `BvqLgeNVg0Y` | 39:10 | 10 |
| devops-data-science-ansible.md | `LKVtmGtT6qg` | 28:48 | 12 |
| ml-cybersecurity-challenges.md | `OS6j1Y2tJLY` | 51:22 | 12 |
| data-scientist-math-major.md | `Q_UrZ4pmKmI` | 23:39 | 10 |
| real-time-ml-system.md | `inB33qWugMw` | 28:02 | 10 |
| probabilistic-topic-models.md | `Wy-XhT2sHgM` | 70:09 | 14 |
| probabilistic-topic-models.md | `_R66X_udxZQ` | 39:13 | 12 |
| sharing-side-projects.md | `uRul8QdYvqQ` | 39:25 | 16 |
| intro-scikit-learn.md | `2kx19t8bNMU` | 83:05 | 12 |
| informs-2011.md | `0gfBH4mC_iU` | 10:54 | 6 |

Downloads live in `static/transcripts/`, named by YouTube ID: 12 edited `.txt` files and 12 automatic `.srt` files.

## Pages without a recording

- Introduction to PySpark explicitly says it was not recorded; its notebook remains available.
- The Duke Ph.D. talk has slides and excerpts but no linked recording; it now says so explicitly.
- The talks index explains both cases. Its small section-specific layout renders the index introduction, which the theme’s default list template omitted.

## Verification

- `hugo --gc --minify --destination /private/tmp/talk-transcripts/site` passed. Existing Hugo/theme deprecation warnings match the baseline build.
- Verified all 12 recordings across 11 pages, original frontmatter/body preservation, chapter headings and table-of-contents anchors, unique HTML IDs, ordered timestamps within recording lengths, and all 24 generated download files.
- Verified all 10,707 caption cue start/end times and compared caption content with original AssemblyAI output, allowing only the final-newline normalization.
- Reviewed transcript typography and table-of-contents navigation in the browser. Confirmed the corrected index introduction in generated HTML.
- `git diff --check` passed, including staged download files.

## Editorial limitations

Review used AssemblyAI output and primary references; this was not a full listen-through of every recording. Remaining uncertain speech is bracketed. Some historical technical claims remain debatable, including the old scikit-learn API discussion. The streaming talk retains an apparent online/offline label reversal with an editorial note; the topic-modeling simulations retain the spoken probability discrepancies with notes. The INFORMS page’s 2012 metadata may differ from the recording’s apparent 2011 context; existing dates were preserved.

## Working data and delivery

Source audio, original API responses and job IDs, word/paragraph timings, editorial specifications, the resumable transcription helper, renderer, and verification results are under `/private/tmp/talk-transcripts/`. They are temporary working data and are not published. The API credential was loaded from `~/repos/.envrc` without printing or copying it into artifacts.

Changes are committed locally. No deployment was performed. Unrelated working changes were left intact.
