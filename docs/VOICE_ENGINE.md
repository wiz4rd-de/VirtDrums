# Voice Engine

How a MIDI note (from a keyboard, the host or the sequencer) becomes sound. Like the rest of the docs, this is a gist to argue with, not a fixed spec.

## Decisions so far

| Topic | Decision |
|---|---|
| Round-robin order | Random, never the same sample twice in a row |
| Volume within a velocity chunk | Small gain change inside each chunk, plus a per-layer gain trim in the manifest |
| Voice pool | 64 voices in total, 4–6 per instrument |
| Pitch range | ±12 semitones |
| Lane outputs | Stereo: each lane carries its instrument's panned mic mix |
| Per mic | Level, pan, polarity flip, delay trim |

## Data: the kit, loaded once and then read-only

```
Kit
 └─ Instrument        (e.g. "Snare (center)"; MIDI note, lane = Snare)
     └─ VelocityLayer[]   (1..n, n varies per instrument; each with a gain trim)
         └─ RoundRobin[]  (1..m, m varies per layer)
             └─ Hit: one sample buffer per mic, each with its own length
```

- The kit is built on a background thread from the manifest. It is then swapped in all at once, and the old kit is freed off the audio thread.
- Samples stay in memory as 16-bit and are converted to float on read (about 370 MB for the current set). A set with 24-bit files could be stored as float instead.

## Note-on: from a MIDI note to a voice

1. **Instrument:** look up the note number.
2. **Layer:** `layer = (velocity − 1) × n / 127`, so velocity 1–127 is split into n equal chunks.
3. **Gain:** the layer's gain trim, times a small gain change based on where the velocity falls inside its chunk. Velocities 1 and 21 then play the same sample at slightly different levels. The size of that range is set per kit and tuned by ear.
4. **Round-robin:** keep a "last played" index for each instrument *and layer*, because layers can have different round-robin counts. Pick randomly among the others. With only one round-robin, it simply repeats.
5. **Voice:** take a free voice from the pool allocated up front (64). If the instrument already has its maximum of 4–6 voices, or no voice is free, take the oldest voice of the same instrument, or failing that the oldest overall. A stolen voice fades out over about 5 ms so it doesn't click.

## Rendering a voice

For each output sample:

```
out[lane] += Σ over mics ( read(mic, pos − micDelay) × micPolarity × micGain × micPan ) × velocityGain × envelope
pos += step
```

- `step = (file rate / host rate) × pitch ratio`, with the pitch ratio limited to ±12 semitones. One resampling step covers both a different host sample rate and the pitch control. Pitching also changes the sample's length, which is natural for drums.
- **Interpolation:** cubic (Hermite) rather than linear. Linear is cheaper but sounds dull and adds aliasing when pitched up.
- **Decay:** an envelope that multiplies the voice's level. At 100% the sample plays untouched; lower values fade it out exponentially after a short hold.
- All mics read from the same `pos`, so they stay sample-aligned. This matters: the recordings already hold each mic's level and arrival-time differences, which create the stereo image once the mics are panned apart. A mic's delay trim is applied as a fixed offset to its read position. A voice ends when every mic's sample has run out, or when the envelope falls below about −90 dB.
- Each voice writes a stereo signal into its **lane's buffer**. The lanes then apply EQ and filter and go to the stereo mixdown or their own outputs.

## Timing

Each audio block is split at the MIDI event timestamps, so every note starts on its exact sample. The sequencer feeds events into this same path.

## Same note while still ringing

Drums ring over each other: a second snare hit doesn't cut off the first. The per-instrument cap of 4–6 voices keeps fast rolls from eating every voice.

## Audio thread rules

No memory allocation, no locks and no disk reads on the audio thread. The random number generator for round-robins is a small one (e.g. xorshift) that lives in the engine and never allocates.
