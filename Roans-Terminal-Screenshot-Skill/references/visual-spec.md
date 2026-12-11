# Visual spec

These are the defaults in `scripts/render_transcript.py`. They come from screenshots
of a macOS Terminal window, so everything sits together nicely.

## Colours

| Part | Value | Hex |
| --- | --- | --- |
| Background | rgb(34, 38, 50) | `#222632` |
| Text | rgb(231, 231, 231) | `#e7e7e7` |
| Cursor | rgb(200, 205, 215) | `#c8cdd7` |

One colour for all text. The script output carries no ANSI, so adding colour
would lie about what the program does.

## Typography

- Font: Menlo 19 points, DejaVu Sans Mono on Linux
- Line height: 1.2 times the font size, so 23 pixels at 19. That is the tight
  spacing a Terminal window uses. Anything around 29 pixels looks airy and gives
  the image away as something other than a screen.
- No bold, no italic, no stroke width variation

## Margins

| Side | Range |
| --- | --- |
| Left | 11 to 21 pixels |
| Right | 62 to 158 pixels |
| Top | 9 to 17 pixels |
| Bottom | 24 to 50 pixels |

The margins are deliberately uneven and drawn per image from the seed. A
screenshot is a crop from a window, so text is never centred. Equal margins on
all sides look like a generator instead of a screen.

The right side is the widest. The window is wider than the longest line, and the
width follows the text: no forced minimum, otherwise short transcripts get a
wide empty band on the right.

## Prompt and cursor

The bottom line is a `$ ` prompt with a cursor block of 9 pixels wide and as tall
as the font. A real terminal gives the prompt back after a command, so an image
that stops after the output looks cut off.

The prompt is `$ ` and nothing more, unless the transcript itself came from a
captured session that already contains the shell prompt. Do not type a
`user@host` prompt into the transcript to make it look more real: then the one
part of the image that is not real output is the prompt itself.

Use `--no-prompt` only to show a command that is still running, like a live
monitor.

## Width

The image is as wide as the longest line plus the margins. Lines over about 110
characters give a wide image; for log output that is fine, because cutting the
log to fit would change the evidence. If the rest of a long line does not
matter, filter it in the transcript with something like `cut -c1-120` and say so.
