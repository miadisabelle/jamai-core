# What "stems" means in mcp-suno, compared with JamAI

Read 2026-12-03 from `mcp-suno` 2026.11.30.3 (PyPI, MIT, publisher AceDataCloud, repository AceDataCloud/SunoMCP). The package was installed in an isolated environment and its 48 tools were listed. No tool was called. Everything below is from the tools' own code and descriptions.

## Its tools that touch stems or MIDI

| tool | what its description says | the act | result |
|---|---|---|---|
| `suno_stems_music` | "Separate a song into individual stems (vocals and instruments)". 0.56 credits a request. | separate | 2 audio files: vocals, accompaniment |
| `suno_all_stems_music` | "Separate a song into all individual stems". May return two same-named sets of 12. | separate | up to 12 audio files |
| `suno_extract_stem` | "Extract a selected stem and its complementary remainder". One of 12 named types. | separate | 2 audio files: the part, the rest |
| `suno_extract_vocals` | Extracts vocals from a range shorter than 30 seconds. | separate | audio |
| `suno_add_stem` | "Generate a selected instrument or voice stem for an existing audio". Takes a prompt and a style. | compose with a model | a new audio part nobody wrote |
| `suno_get_midi` | "Get MIDI data extracted from a generated song". | transcribe | MIDI |
| `suno_get_wav`, `suno_get_mp3` | The same song in another audio format. | none: a conversion | audio |

The twelve stem types: vocals, backing_vocals, drums, bass, guitar, keyboard, percussion, strings, synth, fx, brass, woodwinds. The only audio format the stems tools accept is `mp3`.

## Findings

| code | finding |
|---|---|
| S1 | In `mcp-suno`, four tools named with "stem" **separate** and one, `suno_add_stem`, **composes**. The same package uses the word for two acts. |
| S2 | None of its tools **renders**. There is no score on Suno's side to render from. |
| S3 | Its stems are audio. Its MIDI is a separate tool and a separate act. A JamAI rendered stem is audio as well. The file type does not tell the two kinds of stem apart. Only the origin does. |
| S4 | `suno_add_stem` is a case the first version of this specification did not have: a part composed by a model to fit existing audio. Its `origin` is `composed-by-model`, like a whole Suno song. |
| S5 | `mcp-suno` is not Suno's server. It is a third party's paid service that resells access. Using it adds a second subscription, which is the opposite of William's aim. |
| S6 | Whether Suno's own server (`api.suno.com/mcp`, the one `jamai-suno` uses) offers the same tools is not known here. `jamai-suno tools --json` on Jerry's machine answers it. |

## Each Suno stems tool and what JamAI has for the same act, locally

| mcp-suno | JamAI today | missing locally |
|---|---|---|
| `suno_stems_music` (2 parts) | `jamai_separate`, 2 stems | nothing |
| `suno_all_stems_music` (12 parts) | `jamai_separate`, 4 stems (voice, drums, bass, other) | finer parts. Demucs has a 6-part model (adds guitar and piano). Twelve is not available locally. |
| `suno_extract_stem` | `jamai_separate`, then keep one file | nothing |
| `suno_get_midi` | `jamai_melody` for one line, `jamai_chords_audio` for chords | a whole song into several tracks |
| `suno_add_stem` | nothing | this is composing. Locally it is done by writing the voice in the score and rendering it. |
| none | `jamai-render --stems` (proposed) | to build |
