# Vocal Chess

A chess game you play by speaking your moves out loud. It combines a
custom bitboard-based chess engine with speech recognition and
text-to-speech so you can call out moves in algebraic-style coordinates
(e.g. "e2 e4") instead of clicking or dragging pieces.

## How it works

- `chess.py` — a from-scratch chess engine using 64-bit bitboards for
  each piece type/color, legal move generation, check detection, and an
  alpha-beta search AI opponent (a plain minimax search is also included
  but unused by default).
- `gui.ipynb` — the pygame-based board UI and the voice loop: it listens
  for a spoken move with `speech_recognition`, converts it to board
  coordinates, validates/plays it against the engine, and speaks
  feedback back using `gTTS` + `playsound`. AI search depth is
  configurable via the `AI_SEARCH_DEPTH` constant near the top of the
  notebook.
- `book.txt` — a small opening book of known move sequences (in
  long-algebraic form, e.g. `e2e4 e7e5 g1f3 b8c6`) used to vary early
  game play.
- `images/` — piece sprites and board assets used by the pygame UI.

## Setup

Requires Python 3 with:

```bash
pip install pygame python-chess pyaudio SpeechRecognition playsound==1.2.2 gTTS
```

A working microphone and speakers/audio output are required for the
voice features. `pyaudio` may need PortAudio installed at the OS level
(e.g. `apt install portaudio19-dev` on Debian/Ubuntu, or
`brew install portaudio` on macOS) before it will build.

## Usage

Open and run `gui.ipynb` (e.g. with Jupyter or VS Code's notebook
support). It will:

1. Open a pygame window with the board.
2. Prompt you to choose a color (or pick one at random).
3. Listen for your spoken move, play it if legal, then have the AI
   respond.

Speak moves as a "from" square followed by a "to" square, e.g. saying
"e two e four" to move a pawn from e2 to e4.

## Known issues

See `bug_report.txt` for a log of past crashes encountered during
development (mostly audio-playback errors on Windows and a few move-
parsing edge cases), kept as a reference while debugging.
