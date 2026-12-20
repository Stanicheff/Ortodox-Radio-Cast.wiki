Welcome to the Ortodox-Radio-Cast wiki!

Orthodox Radio Cast is a Windows radio studio for playing music, mixing two decks, and broadcasting a live MP3 stream. This wiki explains how to set up the app, use its DJ controls, run AI DJ mode, and share your station with listeners.

## Contents

- [[Quick Start]]
- [[Using the Two Decks]]
- [[AI DJ and Ad Breaks]]
- [[Broadcasting and Listener Access]]
- [[Audio Devices and Microphone]]
- [[Build and Licenses]]
- [[Troubleshooting]]

## What’s included

- Two music decks with independent **ON AIR** and **APP / HEADPHONES** controls
- Equal-power A/B crossfader and individual deck levels
- AI DJ mode with local tempo and loudness estimates, track matching, and adaptive 8–16 second blends
- An ad library with a configurable interval and optional randomized timing
- Microphone input and audio effects
- A selectable Windows playback device for local sound
- Built-in MP3 streaming server and listener page with player, current-track display, listener count, M3U playlist, and visualizer

AI DJ analyzes audio locally to guide its track choices and transitions. It does not need an online AI service.

## Quick Start

1. Extract the complete Windows package. Keep `OrthodoxRadioCast.exe`, `NAudio.dll`, and the `tools` folder together.
2. Run `OrthodoxRadioCast.exe` or `Start-Orthodox-Radio-Cast.cmd`.
3. Add music in **YOUR MUSIC**.
4. Load a track into Deck A or B.
5. Click **ON AIR** to send that deck to the station. Click **APP / HEADPHONES** independently to hear or mute it locally.
6. Click **START AI DJ** to automate two-deck mixing.
7. Open the listener page at `http://localhost:8000/`.

## Using the Two Decks

Each deck has its own track, timeline, transport controls, hot cues, and level control.

- **LOAD SELECTED** loads the highlighted music file into that deck.
- **ON AIR** adds or removes the deck from the listener stream.
- **APP / HEADPHONES** controls that deck’s local audio independently. Turning local audio off does not stop its broadcast.
- **CROSSFADER A / B** balances Deck A and Deck B. At the center, both decks play; moving the control favors one side.
- **LOCAL MIX** changes the combined sound on this computer.
- **ON-AIR STREAM** changes the level sent to listeners.
- **SET CUE / RETURN** saves and returns to a single cue position.
- **HOT CUES** provide four additional positions per deck. The first click stores a position; later clicks jump to it. Loading