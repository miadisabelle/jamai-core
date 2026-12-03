# Two commands: `jamai-strands` and `jamai-cutouts`

Revised 2026-12-03 at William's request: two commands, one per word. Written **as if pair P1 of `SPEC.md` were chosen**. The pair is not decided (Q8). Nothing here is built.

| word | meaning |
|---|---|
| **strand** | audio of one voice, rendered from the score. Exact. |
| **cutout** | audio of one part, separated from a recording by a model. Estimated. |

## `jamai-strands`

```
jamai-strands <file.abc> [--out <dir>]
```

Takes a score. Plays each voice alone. Writes one audio file per voice in `strands/`, and the mix of them. MCP tool: `jamai_strands`.

## `jamai-cutouts`

```
jamai-cutouts <recording> [--parts 2|4] [--out <dir>]
```

Takes finished audio: a take, a song, a Suno creation. Separates it with a model. Writes one audio file per part in `cutouts/`. It is today's `jamai-separe` under the new word. MCP tool: `jamai_cutouts`, replacing `jamai_separate`.

### Sub-command: only one part

Added 2026-12-03, William's example: "just extract the guitar and nothing else".

```
jamai-cutouts only guitar <recording>
```

Writes two files: `guitar.wav` and `rest.wav`, which is everything else. The same sub-command exists on the other side, `jamai-strands only <voice> <file.abc>`, and writes that one voice.

To check before building: the model used today gives voice, drums, bass and other, with no guitar. Demucs publishes a six-part model that adds guitar and piano (`htdemucs_6s`). This session did not run it, so its quality on guitar is not measured.

## Both

Each writes a small `.json` beside the audio that lists the files and where they came from.

## Not in this proposal

Choosing an instrument per voice, mixing strands with cutouts, and transcribing audio to notes. They are described in `SPEC.md` and can come later.
