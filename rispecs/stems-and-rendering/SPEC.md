# Stems and rendering — where jamai-core stands, and a proposal

Status: **proposal**, 2026-12-03, written in the fork miadisabelle/jamai-core for Jerry (Gerico1007, the package's author) and William. The person's words are in [`00-input-verbatim.md`](./00-input-verbatim.md). The drawing is [`musical-representation.erd.mmd`](./musical-representation.erd.mmd) (Mermaid; a stateloom `.erdf.json` is not made yet).

Every finding below was read in this repository at 0.5.0 (`cdd4ee7`) or in Gerico1007/assembly-jamai on 2026-12-03.

## The question

> Does jamai-core actually generate stems?

**It separates stems. It does not generate them.** These are two different acts.

| act | what goes in | what comes out | in jamai-core 0.5.0 |
|---|---|---|---|
| **Separate** | one finished recording (audio) | 2 or 4 audio files, estimated by a model | yes: `listen/jamai-separe.py` and the MCP tool `jamai_separate`, with Demucs |
| **Generate (render)** | a score with several voices | one audio file per voice, exact | no: `render/jamai-render` plays all voices in one pass into one WAV |

## One word, two acts

Added 2026-12-03 after William and Jerry noticed it while talking: **"stem" names two different things, and so does "generate".** A library and an agent that do not tell them apart will do the wrong act and report success.

| the word | meaning 1 | meaning 2 |
|---|---|---|
| **stem** | The audio of one voice, played alone from a score. Exact. Nothing else is in the file. | The audio of one part, estimated by a model from a finished mix. Approximate. Other parts leak in. |
| **generate** | A model writes a new song from a prompt (Suno). | Produce files from something that exists ("generate the stems"). |
| **MIDI track** | A track written from the score by `abc2midi`. Exact. | A track a model transcribed from audio. An estimate of the notes. |

The cause is the same each time: the word names the **result** (a file of one part) and hides the **act** that made it. Two acts that end in the same kind of file get one name. The remedy is to name the act and to record it on the file.

### What Suno's subscriptions do, in these terms

As Jerry reported on 2026-12-03 (not verified by this session, which has no Suno account):

| what Jerry said | the act | what jamai-core has for it, on the person's own machine |
|---|---|---|
| Pro "subdivides a Suno creation into stems" | **separate**: split finished audio into parts | `jamai_separate` (Demucs), since 0.5.0 |
| Premier "subdivides a Suno creation into MIDI tracks" | **transcribe**: estimate notes from audio | `jamai_melody` (`listen/jamai-melodie.py`, basic-pitch) for one sung or played line; `jamai_chords_audio` for chords. No transcription of a whole song into several tracks yet. |

William's aim, in his words: "we want to become independent of what that subscription offers us", and "create that and even better than this". Both subscription features are acts on finished audio. jamai-core already does the first locally and part of the second. What a subscription cannot offer is the third act, **render**, because Suno has no score: only a score gives exact stems and exact MIDI.

### Four acts, four verbs

These verbs are reserved. Each means one act.

| verb | from | to | exact? |
|---|---|---|---|
| **render** | a score (ABC, MIDI) | audio | yes |
| **separate** | finished audio | audio of each part | no, estimated |
| **transcribe** | audio | notes (MIDI, ABC) | no, estimated |
| **compose with a model** | a prompt | finished audio | not applicable: nobody chose the notes |

"Generate" is not in the list. It is the word that caused the confusion, so the libraries do not use it for any of the four.

### Three ways to name the two kinds of stem

| option | score side | audio side | notes from audio | strength | weakness |
|---|---|---|---|---|---|
| **O1 · keep the noun, state the origin** | rendered stem | separated stem | transcribed track | Matches how studios and tools already say "stems". One field, `origin`, carries it in data. | A person may drop the adjective when speaking. |
| **O2 · two nouns** | part | stem | transcription | The shorter word cannot be confused. "Part" is the musician's word for one line of a score. | Changes the meaning of "stem" against common use: a studio's stems are exported, not separated. "Part" is also used for sections of a song. |
| **O3 · studio verbs as nouns** | bounce | split | lift | Each is one syllable and already studio speech ("bounce a track", "split a mix", "lift a line by ear"). | Slang. Translates badly into French, and an agent trained on general text reads "bounce" and "lift" in other senses. |

**Recommendation: O1.** Keep "stem" as the noun, and never write or say it without its origin: **rendered stem**, **separated stem**. For notes: **written track** (from the score) and **transcribed track** (from audio). Reasons:

1. It does not ask anyone to unlearn a word. It asks for one more word.
2. It is checkable. Every file the package writes carries `origin: rendered | separated | transcribed | composed-by-model`, and a tool refuses to mix origins without saying so.
3. It survives translation: *stem rendu*, *stem séparé*, *piste écrite*, *piste transcrite*.

### Rules for the libraries and the agents

1. A command or MCP tool is named by its verb: `jamai_render`, `jamai_separate`, and for transcription a name with `transcribe`. A tool that returns stems says in its first sentence which act it performs.
2. No tool, option or document uses "generate" for render, separate or transcribe.
3. Every stem and every MIDI track written by the package records its `origin` beside it.
4. When a person says "stems" with no origin, the agent asks one question before acting: "From the score, or from a recording?"
5. A report never calls an estimated result exact. A separated stem and a transcribed track are named as estimates.

## Vocabulary

Words to use with the agent, in the order the work flows.

| word | what it is | it is not |
|---|---|---|
| **ABC** | Text notation of a score. What JamAI writes. | Sound. |
| **Voice** (`V:`) | One line of the score: the melody, the bass, the drum. | A singer's recorded voice (say "vocal take"). |
| **MIDI** | A list of instructions: which note, when, how long, how hard. `abc2midi` writes it from ABC. | Sound. A MIDI file is silent until something plays it. |
| **Program** | The instrument number a voice asks for (0 to 127). Drums sit on channel 10. | The instrument's sound. |
| **Sound bank** | Recordings of real instruments, note by note. Two formats here: **SF2** (General MIDI, 128 instruments in one file) and **SFZ** (one folder per instrument, far more recordings). | A synthesizer. |
| **Sample** | One recording in a sound bank: one instrument, one note, one loudness. | A short excerpt of a song. |
| **Synth** | The program that reads MIDI and plays the samples: FluidSynth for SF2, sfizz for SFZ. | The sound bank. |
| **Render** | MIDI + sound bank, through a synth, written to an audio file. | Publishing. `jamai-render` publishes nothing. |
| **Stem** | The audio of one voice or one instrument group, alone, the same length as the song. | A MIDI track (that is instructions, before sound). |
| **Mix** | The stems summed into one audio file, usually with reverb. | A stem. |
| **Separation** | Estimating stems from a finished mix with a model (Demucs). The result is approximate. | Rendering. |
| **Generation** (Suno) | A model writes new audio from a prompt. Nobody chose the notes. | Rendering a score you wrote. |

## Current reality

| code | finding | where |
|---|---|---|
| F1 | The render chain is `.abc → abc2midi → one .mid → one FluidSynth pass → one .wav → lame → .mp3`. | `render/jamai-render` (header), `publish/jamai-publish-melody` |
| F2 | The sound bank is `JAMAI_SOUNDFONT`, default `FluidR3_GM.sf2`, a General MIDI bank. | `settings` |
| F3 | Jerry is right that the sound is decided at the MIDI-to-audio step. MIDI carries no sound. The sound bank does. | F1, F2 |
| F4 | Jerry already measured the banks: FluidR3 and MuseScore General have the same hardness (18.2 % and 18.3 % of energy in 2 to 5 kHz). His conclusion: "il faut sortir du General MIDI, pas en changer." | Gerico1007/assembly-jamai `RAPPORT-banques-de-sons.md` (2026-08-20) |
| F5 | He already wrote the replacement recipe: split the MIDI per track and program, render each with `sfizz_render` through a Virtual Playing Orchestra SFZ patch, sum with `sox`, add reverb. Three parts are marked "à écrire": the splitter, the table from program to `.sfz` file, and the mix step. | Gerico1007/assembly-jamai `RAPPORT-integration-vpo.md` §1.3, §2.4 |
| F6 | That recipe produces stems as a by-product: each `sfizz_render` call writes the audio of one voice. | F5 |
| F7 | Separation exists since 0.5.0: `jamai_separate` writes `voix.wav` and `accompagnement.wav`, or four files (voix, batterie, basse, autre). On 8 CPU cores it took 6 min 47 s for a 140 s song. | `listen/jamai-separe.py`, `mcp/jamai-mcp`, `CHANGELOG.md` |
| F8 | `jamai-suno` is already a client of Suno's MCP server (`https://api.suno.com/mcp`). It asks the server for its tool list at run time and names no tool in code. Whether that server offers stems cannot be read from this repository. | `suno/jamai_suno.py`, `suno/README.md` |
| F9 | The fork miadisabelle/jamai-core was at 0.4.4, eight commits behind upstream. This branch brings it to 0.5.0 by fast-forward. | `git rev-list --count` on 2026-12-03 |

## Proposal

**One new command, `jamai-stems`, that renders a score voice by voice.** It is Jerry's recipe of F5, finished and given a name. By the naming rules above it writes **rendered stems**, and its MCP tool is better named `jamai_render_stems` than `jamai_stems`.

1. `jamai-stems <file.abc>` writes one WAV per voice, plus the mix made from them.
2. The first version keeps FluidSynth and the current sound bank. It only changes one pass into N passes. Stems exist the day it lands, with today's sound.
3. The sound bank becomes a choice per voice: a table from MIDI program to an SFZ patch, played by sfizz. This is the step that changes how it sounds, and it is F5's "table de correspondance".
4. The MCP server gains `jamai_stems`, beside `jamai_render` and `jamai_separate`. Its description says which act it is, in the vocabulary above.
5. Every stem carries where it came from: `rendered` (exact, from the score) or `separated` (estimated, from a recording). An agent never mixes the two without saying so.

Why render before separate: a rendered stem is exact and takes seconds. A separated stem of the same piece is an estimate and takes minutes. Separation stays the tool for what was never a score: a take, a recording, a Suno song.

## About Suno

To learn what Suno's MCP server offers, Jerry runs this on his machine, signed in to his account:

```
jamai-suno tools --json
```

The answer is the list of tools with their schemas. If one of them returns stems, it belongs in the table of acts above as a third row, **generate with a model**, and its files are marked `generated`. This session has no Suno account and did not call the server.

## Relation to the Orpheus episode companion

The companion's music pane shows takes, scores and stems (jgwill/miadi-orchestration-kit `rispecs/orpheus-episode-companion/`, branch `claude/orpheus-companion-specs-g7tg4b`). A stem with a stated origin is what lets it keep a person's vocal register empty and prove it: `@miadi/ava8-atelier` reads the rendered MIDI today, and could read rendered stems.

## Held

| code | question | who settles it |
|---|---|---|
| Q1 | Does `jamai-stems` start with FluidSynth (step 2) or go straight to sfizz and SFZ (step 3)? | Jerry |
| Q2 | Which sound banks: Virtual Playing Orchestra as in his report, or others for the instruments it lacks? | Jerry |
| Q3 | What does `jamai-suno tools --json` list today? | Jerry, on his machine |
| Q5 | Which naming option: O1 (recommended), O2 or O3? | Jerry and William |
| Q6 | Is a local transcription of a whole song into several tracks wanted, to stand in for what Jerry reports of Suno Premier? | Jerry and William |
| Q4 | Does this specification move upstream to gmusic1007/jamai-core, or stay in the fork? | Jerry and William |
