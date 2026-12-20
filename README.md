# Teleprompter

A keyboard-driven teleprompter that sits right under your webcam during video calls (Zoom, Meet, Teams).

- No speech recognition, no microphone, no permission prompts. You move the text with the keyboard.
- One HTML file, no dependencies, no build step. Your text never leaves your computer (it is only kept in your browser's local storage so it is still there next time).
- A narrow column of small, calm text keeps your eyes from wandering sideways. The current line stays at the very top of the window, close to the camera.

## Quick start

Clone or download this repository, then open `teleprompter.html` in a browser.

| OS | Command |
| --- | --- |
| Any | Double-click `teleprompter.html` |
| macOS | `open teleprompter.html` or `open -a "Google Chrome" teleprompter.html` |
| Windows (PowerShell) | `start teleprompter.html` or `start chrome teleprompter.html` |
| Linux | `xdg-open teleprompter.html` |

Prefer a local server? From the folder that contains the file:

```sh
# macOS / Linux
python3 -m http.server 8765

# Windows
python -m http.server 8765
# or: py -m http.server 8765
```

Then open <http://localhost:8765/teleprompter.html>.

## Usage

1. Paste your script into the text box.
2. Optionally type your name, set the reading speed and the font size (see the script format below).
3. Press **Start reading**. Settings disappear; only the text remains.
4. Move through the text with the keys below.
5. Press **Keep on top** to move the reading area into a small always-on-top window, or **Full screen** (or `F`) to hide the browser bars. Place the window directly under your camera.

## Keys

| Key | Action |
| --- | --- |
| `→` / `←` | Next / previous word |
| `↓` / `↑` | Next / previous line (jumps to the first word of the line) |
| `Space` or `PageDown` | Next line |
| `Shift+Space` or `PageUp` | Previous line |
| `Home` | Back to the start (also resets the timer) |
| `+` / `-` | Larger / smaller text |
| `T` | Show / hide the timer |
| `F` | Full screen on / off |
| `Esc` | Back to settings (pauses the timer) |

You can also click a word to jump to it. Holding a key repeats it smoothly.

## Scripts with sections and several speakers

Paste a multi-person presentation script, type your own name in the **Your name** box, and the tool shows only your parts and times them from the time ranges written in the script. An empty name (or `all`) shows the whole text. Plain text without any section header also works: the budget is the word count divided by the reading speed (adjustable, an estimate), or the optional target time in minutes.

Format (this example is made up):

```text
1. Welcome · 0:00–0:20 · Anna
Hello everyone, we are the sample team.
Geçiş: Ben takes over for the demo.

2. Demo · 0:20–1:10 · Ben, Cem
Açılış: Ben starts, Cem joins in the second half.
0:20 Ben, /home: "This is the home page. Everything you see is sample data."
0:40 Cem, /report: "And this is the report, with one clear number."
(Click the export button)

3. Wrap-up · 1:10–1:40 · everyone
Anna: Thank you for watching.
Ben: You can find the code in the repository.
Cem: We are happy to take your questions.
```

- **Section header**: `N. Title · M:SS–M:SS · Speakers` (separator `·` or `|`, range with `–` or `-`, `H:MM:SS` also works). A section is shown if your name is among the speakers as a whole word (case and accent insensitive) or if the speakers contain `herkes`, `everyone`, `everybody` or `all`. Other sections are hidden completely, and the arrow keys skip them.
- **`Name: text`** lines belong only to that person. In a section that has such lines or timestamped lines, lines without a label are hidden unless the section has a single speaker.
- **Timestamped lines** `M:SS Name, /path: "spoken text"`: only the quoted text is read; the path and click notes are shown as a small hint above the line. Each line gets its own budget, up to the next timestamp (or the end of the section).
- **Hints are never read and never counted**: lines starting with `Geçiş:`, `Açılış:`, `Başta bir kez:`, `Transition:`, `Opening:`, `Note:` and similar, `[bracketed]` or `(parenthesised)` notes, and everything after a `Olası sorular` / `Possible questions` line in that section. They appear small and faint.
- **Budget** of a section = end - start; the summary on the settings screen shows how many parts you have, the total time and the time ranges. The **Load sample** button inserts the example above.

## Timer

A small, faint `mm:ss` readout sits in the bottom-right corner, outside the text column, with the schedule range, the section title, an estimated reading time and `2/8` style progress. It counts the budget of the current section (or line) **down**, starts with your first forward key press, and resets to the new budget whenever you move into another section or line, forwards or backwards. When the budget is used up the colour turns slightly warmer and it keeps counting as `+mm:ss`. `T` shows or hides it, `Esc` pauses it, `Home` resets it. The estimate turns warm when your text is probably too long for its slot. The time is computed from the clock, so switching tabs does not make it drift.

## Browser support

- Chrome and Edge: everything works. **Keep on top** uses the Document Picture-in-Picture API (Chrome/Edge 116 or newer).
- Safari and Firefox: reading, keyboard control, the timer and full screen work in browsers that support the Fullscreen API. The **Keep on top** button is hidden when the browser does not provide Document Picture-in-Picture.

## Tips

- Put the window right below the camera and keep the call window on another screen if you can.
- On macOS, `F` toggles full screen in the page; the browser's own full-screen shortcut also works.

## License

MIT, see `LICENSE`.

---

## Kısaca (Türkçe)

Toplantılarda (Zoom, Meet, Teams) kameranın hemen altına oturan, tamamen klavyeyle ilerleyen teleprompter. Konuşma tanıma ve mikrofon yok, hiçbir izin istemez; tek HTML dosyası, bağımlılık yok, metnin bilgisayarından dışarı çıkmaz.

- Başlatmak için `teleprompter.html` dosyasını Chrome ya da Edge'de aç (çift tıkla, macOS'ta `open teleprompter.html`, Windows'ta `start teleprompter.html`).
- Metni yapıştır, isteğe bağlı yazı boyutu ve hedef süre (dakika) ayarla, **Okumaya başla**'ya bas.
- Tuşlar: `→ ←` kelime, `↓ ↑` satır, `Boşluk`/`PageDown` sonraki satır, `Shift+Boşluk`/`PageUp` önceki satır, `Home` baştan, `+ -` boyut, `T` sayaç, `F` tam ekran, `Esc` ayarlar.
- Çok kişilik metinde adını yaz: yalnız senin bölümlerin görünür, süreler metindeki zaman aralıklarından (`N. Başlık · 0:15–1:15 · Ad`) okunur. Biçim için README'nin İngilizce bölümündeki örneğe bak veya **Örnek metni yükle**'ye bas.
- Sayaç sağ alt köşede soluk durur; bölüm/satır bütçesini geriye sayar, ilk ileri tuşla başlar, bölüm değişince sıfırlanır, süre dolunca `+mm:ss` diye saymaya devam eder; `T` gizler/gösterir.
- "Üstte tut" düğmesi okuma alanını her zaman üstte duran küçük bir pencereye taşır (Chrome/Edge 116+).
