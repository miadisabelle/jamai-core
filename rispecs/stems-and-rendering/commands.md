# Commands, with the words `strand` and `cutout`

Written 2026-12-03 at William's request, **as if pair P1 of `SPEC.md` were chosen**. The pair is not decided (Q8). Nothing here is built. Each synopsis says what the command takes, what it writes and which act it is.

| word | meaning |
|---|---|
| **strand** | audio of one voice, rendered from the score. Exact. |
| **cutout** | audio of one part, separated from a recording by a model. Estimated. |

## C1 · `jamai-render --strands` (new option on the existing command)

```
jamai-render --strands [--banks <table>] [--out <dir>] <file.abc>
```

Act: **render**. Plays each voice of the score alone. Writes `strands/<voice>.wav` for every voice, the mix of them as `<name>.wav` and `<name>.mp3`, and `strands/strands.json`. Without `--banks`, every voice uses the current sound bank. MCP tool: `jamai_render_strands`.

## C2 · `--banks <table>` (the sound of each strand)

```
jamai-render --strands --banks banks.toml <file.abc>
```

A table from a voice, or a MIDI program, to an instrument file (SFZ, played by sfizz). This is the step that changes how the music sounds. It is the "table de correspondance" of Jerry's report on Virtual Playing Orchestra. A voice missing from the table falls back to the current bank and the command says so.

## C3 · `jamai-separe` (exists, output renamed)

```
jamai-separe [--parts 2|4] [--out <dir>] <recording>
```

Act: **separate**. Unchanged in what it does (Demucs). It now writes `cutouts/<part>.wav` and `cutouts/cutouts.json`. A song from Suno, a take, or any finished audio goes through here. MCP tool: `jamai_separate`, whose description says "returns cutouts".

## C4 · `jamai-transcribe` (new name over what exists)

```
jamai-transcribe [--out <dir>] <recording | cutout>
```

Act: **transcribe**. Estimates the notes of one line and writes `<name>.mid` and `<name>.abc`, marked as transcribed. First version wraps today's `jamai-melodie.py` (one sung or played line). A cutout is the best input, because one part is easier to transcribe than a whole mix. Whole song into several tracks: not in the first version.

## C5 · `jamai-mix` (new)

```
jamai-mix [--gain <voice>=<dB> ...] [--reverb] [--out <file>] <strands and cutouts ...>
```

Puts strands and cutouts together into one audio file. Reads their `.json` and prints the origin of every input. It refuses to describe the result as exact when at least one input is a cutout. This is the mix step Jerry's report marked "à écrire".

## The file beside the audio

`strands.json` and `cutouts.json` have one shape:

```json
{ "items": [ { "name": "bass", "file": "bass.wav", "origin": "rendered",
               "source": "song.abc", "tool": "jamai-render 0.6.0", "bank": "FluidR3_GM.sf2" } ] }
```

`origin` is `rendered` for a strand and `separated` for a cutout.

## How the commands chain

| way of working (see `SPEC.md`) | chain |
|---|---|
| W1 score first | C1 (with C2), then C5 |
| W2 prompt first | Suno, then C3, C4, edit the score, C1, C5 |
| W3 recording first | C3 or C4, edit the score, C1, C5 |
| W4 mixed | C1 and C3, then C5 |

## Suggested order of building

1. C1 with the current bank. Strands exist, with today's sound.
2. C3's renamed output and the `.json` file.
3. C5.
4. C2.
5. C4.
