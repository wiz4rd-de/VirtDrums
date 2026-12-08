# VirtDrums Roadmap

A rough build order with the reasoning behind each step and the alternatives we'd skip. Like the README, this is a gist to argue with, not a fixed plan.

## What the current samples imply

These numbers come from the sample set in `Samples/`, which is not yet decided on.

- All 1,701 files are **mono**, 44.1 kHz, almost all 16-bit. In total they're about 69 minutes of audio, around 2.4 s per file on average.
- Loading everything into RAM takes about **730 MB as 32-bit float**, or about **370 MB if kept as 16-bit**. That's fine to preload, so streaming from disk can wait.
- Each mic is mono, so the mic mixer needs a **pan control per mic**, not just a level, to build a stereo image.
- At 48 kHz or higher host rates the sample engine has to resample anyway. Pitch then comes almost for free from the same code: changing pitch just means changing the playback speed.

## Platforms and formats

- **Development:** Linux (Manjaro locally, Ubuntu in cloud sessions), occasionally a MacBook. Builds run in an Ubuntu 24.04 container.
- **Linux build target:** Ubuntu 24.04 LTS. A binary built there also runs on 26.04 and on Manjaro; one built on 26.04 would not run on 24.04.
- **Formats:** VST3 + Standalone on every platform; AU on macOS. LV2 on Linux as long as it stays cheap to keep. CLAP undecided.
- **macOS and Windows:** not used day to day, but kept compiling from the start so distributing later doesn't mean porting.

### Build environment: one Ubuntu 24.04 setup everywhere

- All Linux builds run in an **Ubuntu 24.04 Docker image** defined in the repo, on the Manjaro machine, on a MacBook and in GitHub Actions.
- A single `install-deps.sh` script lists the build dependencies. The Dockerfile runs it, and so does the cloud session's setup, so there is one list to maintain.
- The repo is mounted into the container and the build output lands on the host. The container runs as the host user, so files aren't owned by root.
- **On Manjaro**, Standalone and the plugins run on the host, not in the container. Builds made on 24.04 run on Manjaro, and this avoids passing audio and display through Docker.
- **On a MacBook**, the container is for compiling and testing only. On Apple Silicon it builds arm64 Linux binaries by default, and nothing built there can be heard on the Mac. Listening on macOS needs a native build with Xcode.

### CI plan (GitHub Actions)

| When | Linux (Ubuntu 24.04) | macOS + Windows |
|---|---|---|
| Every push | build, unit tests, pluginval (in the Docker image) | — |
| Weekly, on demand, release tags | build, unit tests, pluginval | build, unit tests, pluginval (+ `auval` for AU) |

- The build doesn't need `Samples/`, so CI checks out without it to skip ~465 MB per run.

### Keeping the code portable

- CMake only, no IDE project files committed.
- File and audio access only through JUCE (`juce::File`, audio device classes); no Linux-only APIs.
- Warnings on and treated as errors on both GCC and Clang; MSVC and Apple Clang catch the rest in the weekly run.
- Paths in the kit manifest are case-exact, since Linux is case-sensitive and macOS/Windows are not.

## Build order

### 0. Skeleton and CI
- A JUCE 8 project built with CMake and C++20, producing VST3 and Standalone (plus AU on macOS, LV2 on Linux).
- Fixed from the first build, because hosts remember them:
  - **Plugin identity:** manufacturer code and plugin code (proposed `Wzrd` / `Vdrm`, still to be confirmed). Changing them later breaks saved projects.
  - **Output layout:** main stereo out + 6 stereo lane outputs, no audio input. The lane outputs stay silent until phase 5.
- Parameter IDs and saved state carry a version number from the start.
- CI as described above, running **pluginval**, a free tool that stress-tests plugins and catches host crashes.
- *Why first:* setting up builds for multiple formats and platforms is where projects stall, so it's better to hit those problems while there's no code yet.

### 1. One instrument, one mic, MIDI in, sound out
- Our own small voice engine: load the WAVs, take a note, play it back. Details: [VOICE_ENGINE.md](VOICE_ENGINE.md).
- The velocity-chunk mapping and the no-repeat round-robin are plain logic, so they can get unit tests.
- *Why not `juce::Synthesiser`/`SamplerSound`:* they don't handle round-robins, mic sets or per-voice behaviour well. We'd fight them more than they help.
- *Why so early:* this is the core of the product. Everything else depends on it sounding right.

### 2. A kit definition read from data
- A small manifest file describes the kit: instrument → articulations → velocity layers → round-robins → mics → MIDI note → mixer lane.
- The current set comes from sfzinstruments, so reading a simple subset of its SFZ format is an option.
- *Why now:* the sample set isn't chosen yet. If the kit is defined by data, swapping the set means writing a new file, not changing code.

### 3. Multiple mics
- Each hit starts every mic's sample at once, sample-aligned, with a level and pan per mic.
- Per mic also a **polarity flip** and a small **delay trim**, to handle comb filtering when mics are summed.
- The recordings already contain each mic's level and arrival-time differences per instrument (measured: up to ~7 ms between mics). The stereo image comes from panning the mics apart, like a spaced pair. The mic files of a hit must therefore never be trimmed or aligned separately.
- *Why after 2:* the number of mics should come from the manifest, not be hard-coded.

### 4. Mixer with 6 lanes
- Each voice is routed to its lane (Kick, Snare, Tom high, Tom mid, Tom low, Hi-Hat), and each lane has volume, pan, 3-band EQ and a 12/24 dB filter.
- **Design point:** pitch and decay belong to each **voice** (playback speed and envelope), not to the lane. The filter and EQ act on the lane. That split decides where each control lives.

### 5. Multiple outputs
- JUCE bus layouts with stereo mixdown or one output per lane.
- **Lane outputs are stereo:** each carries its instrument's panned mic mix, the same signal it contributes to the main mix.
- Open: a per-mic output mode (one output per mic, like tracks from a real session) would need 7 more outputs. Decide before phase 0 fixes the layout, or accept adding outputs later.
- *Why after the mixer:* the routing choice changes the mixer, for example pan being disabled when using separate outputs. Host support for multiple outputs also varies, especially AU in Logic, so test it in real hosts.

### 6. Sequencer
- It generates MIDI events and feeds them into the **same event path** as incoming MIDI. That keeps the README's promise that round-robins and velocity switching behave the same in both modes.
- It syncs to the host's tempo and position and places each hit at the exact sample.
- Swing and triplets are just functions that compute step times.
- *Why not earlier:* playing by MIDI already tests the engine, and the sequencer is only another source of notes.

### 7. Humanising ("sloppiness")
- Shifting notes *later* is easy. Shifting them *earlier* needs lookahead, which means reporting latency to the host, or keeping the whole grid slightly late. That's a design decision for later.
- Blending between velocity layers means two voices per hit, so CPU use doubles.

### 8. Real UI, presets, state
- Use JUCE's generic parameter editor until then.
- Parameters live in an `AudioProcessorValueTreeState` from phase 1 on, so the host can automate them and save their state.
- *Why last:* the UI is easy to restyle, while changing the engine later is not.

## A shortcut worth weighing: sfizz

**sfizz** is an open-source SFZ engine that can be embedded as a library. It already handles round-robins, velocity layers and streaming from disk, so we could go straight to sequencer and mixer work. The downside is less control over the mic mixing for each instrument and the routing to multiple outputs, and those are what make this product different. Current leaning: write our own engine, since phases 1–3 aren't that much code, and use sfizz as a reference.

## Rules for the audio thread, from day one

The audio thread must not allocate memory, take locks or read from disk. Samples load on a background thread, and parameters are passed with atomics or lock-free queues. Adding this later is painful, so it's worth doing from the start.
