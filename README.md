# VirtDrums
Drum Machine x Real Drums & Drummer. 

## Ideas and Features
- A Drum Machine which can be used as a VST3 or AU plugin (JUCE), but also as a standalone app.
- It is based on multiple samples per drum instrument: drums are sampled at 4 velocities, multiple strokes (for tonal variations), and from multiple mic positions
- It has the classic 16-step sequencer with pattern memory, BPM control, Time Signature, Duplets/Triplets, Swing.
- At each step velocity can be set to one of 4 levels: _p_, _mf_, _f_, _ff_; each triggering one of their respective samples
- At each velocity level there are four samples giving variation in tone; following "round-robin", the same sample must never be played twice (or more) in a row.
- Apart from the sequencer, every drum instrument can also be triggered using MIDI -- C1 > Kick, C#1 > Rimshot, D1 > Snare, etc.; everything assignable.
- Round-robin and velocity switches perform the same as in sequencer mode.
- One mixer lane per instrument with controls for "Volume", "EQ (Hi/Mid/Low)", "Panning" (disabled if using discrete outputs per instrument, see below)
- Additional controls per channel:
  - resonating "High-/Low-Pass Filter" (selectable) with 12 and 24 db/oct, cutoff and resonance control
  - "Pitch"
  - "Decay"
- Mic-Setup: presets and manual mix.
- Separate Mic-mixer where every mic position can be adjusted individually in strength
- the mic-mix controls how each drum instrument sounds and thus influences the final mix as well
- given 3 mics, each mic records the drums from a different fixed position. For every instrument the mix of these 3 mics at fixed relative levels are sent to one discrete output for the respective instrument.   
- The Plugin can either provide each of these discrete outputs or use a mixdown for the stereo outputs


The longer I think about it, the more ideas start crossing my mind.


For example, deliberately shifting programmed notes horizontally away from the grid oh-so-slightly -- think "de-quantizer" or "sloppiness". Or applying subtle variations to velocity, where we haven't even thought about how to seamlessly blend between the mere 4 velocity steps.

## Current thinking
Loose decisions so far; still subject to change.

- **Rimshot / side stick:** share one MIDI note. Use whichever the sample set provides (we don't expect a set to have both).
- **Hi-hat choke:** not for now. Fake it later if needed.
- **Mixer:** 6 lanes: Kick, Snare, Tom (high), Tom (mid), Tom (low), Hi-Hat. Snare and hi-hat articulations share their lane. Velocity layers must be carefully level-matched to playback loudness.
- **Varying number of velocity layers:** split the MIDI velocity range (1–127) into equal chunks, one per available layer: the lowest chunk plays VL1, the next VL2, and so on. With 4 layers that's ~32 values each; with 6 layers, ~21.

## Resources
- Royalty Free Drum Samples: 
[Karoryfer Gogodze Phu Vol II](https://github.com/sfzinstruments/karoryfer.gogodze-phu-vol-ii/tree/master/Samples)
- Sample set overview (instruments, velocity layers, round-robins, mic folders): [Samples/README.md](Samples/README.md)
- Implementation roadmap: [docs/ROADMAP.md](docs/ROADMAP.md)
