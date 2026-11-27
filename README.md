# Riemann Blues: visualizer

A single web page that plays `riemann-blues.mp3` and draws every number as it sounds. One integer is one sixteenth note.

- **Number line.** The number crossing the centre line is the one you are hearing.
- **Primes.** A prime rings blue and flies left (1 mod 4, the bell on C or E), or rings orange and flies right (3 mod 4, the mallet on F# or A#).
- **Sieve.** A composite is struck through, with one chip for each sieve voice that hits it: 2 shaker, 3 rim, 5 high woodblock, 7 low woodblock, 11 tom, 13 kick.
- **Zeros.** The green waves at the top are the eight zeta zeros, shown while each one sounds.
- **Chart.** The violet curve is Li(x), the sub. The white staircase is the real prime count.
- **Spectrum.** The strip at bottom right shows the actual audio between 120 and 460 Hz, with a tick at each zero's frequency. If the tuning landed, the peaks sit on the ticks.

The animation is computed from the same numbers as the Ableton set: the zeros, tempo map, meters, sieve windows and prime rules. It reads the audio's own clock, so pausing, scrubbing and the arrow keys all stay in sync.

## 1. Export the MP3 from Ableton

1. Open `Riemann Blues.als`.
2. Set the loop brace from the very start (1.1.1) to the end of the last bar (bar 109, the 11/16 bar). That span is exactly 4:00.000.
3. **File → Export Audio/Video**. Rendered track: **Main**. Turn **Encode MP3** on (320 kbps) and turn **Encode PCM** off.
4. Name the file `riemann-blues.mp3`, all lower case.

If the music starts late in the file, use the **Lead-in ms** box on the page to line it up. The value is remembered in that browser.

## 2. Put it on GitHub Pages

1. On github.com, create a new public repository, for example `riemann-blues`.
2. **Add file → Upload files**. Upload `index.html` and `riemann-blues.mp3` together, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder to **/ (root)**, then **Save**.
4. After a minute or two the page is live at `https://<your-username>.github.io/riemann-blues/`.

The web uploader takes files up to 25 MB each; a 4-minute 320 kbps MP3 is about 9.6 MB.

## Using it

- **Play** starts the music and the animation.
- **Space** play/pause · **← / →** jump 5 seconds · **F** full screen.
- The control bar hides while playing; move the mouse to bring it back.
- **Choose an MP3** plays a file from your own computer instead, without uploading it anywhere.
- Add `#t=153.5` to the address to open on a given moment (here, the twin primes 1019 and 1021).

## Opening it straight from your computer

Double-clicking `index.html` works, with `riemann-blues.mp3` in the same folder. The live spectrum strip stays empty that way, because browsers block audio analysis for local files. Use **Choose an MP3** to get the spectrum locally; on GitHub Pages it works on its own.
