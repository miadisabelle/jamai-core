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

**One new command, `jamai-stems`, that renders a score voice by voice.** It is Jerry's recipe of F5, finished and given a name.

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
| Q4 | Does this specification move upstream to gmusic1007/jamai-core, or stay in the fork? | Jerry and William |
