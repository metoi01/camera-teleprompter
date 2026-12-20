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
SAMPLE TEAM · TALK PLAN (3 min)
★ = Ben

1. Welcome · 00:00–00:20 · Anna
Hello everyone, we are the sample team.
Ben will show the demo.

2. Demo · 00:20–01:10 · Ben, Cem
00:20–00:40 · Ben · Home page
This is the home page. Everything you see is sample data.
★ 00:40–01:10 · Cem · Report
And this is the report, with one clear number.
Open the export menu here.

3. Wrap-up · 01:10–01:40 · everyone
Anna: Thank you for watching.
Ben: You can find the code in the repository.
Cem: We are happy to take your questions.

4. Q&A · 01:40–03:00 · everyone
Q: Is it free? A: Yes, it is open source.
```

- **Everything before the first numbered section header is ignored** (titles, legends).
- **Section header**: `N. Title · M:SS–M:SS · Speakers` (separator `·` or `|`; `0:15` and `00:15` both work; `H:MM:SS` too; the end time is optional). A section is shown if your name is among the speakers as a whole word (case and accent insensitive), if a sub-heading names you, or if the speakers contain `herkes`, `everyone`, `everybody` or `all`. Other sections are hidden completely, and the arrow keys skip them.
- **Sub-sections**: a line `M:SS(–M:SS) · Speaker( · Topic)` starts a part that belongs to that speaker until the next sub-heading. Its budget is end - start, or the time to the next sub-heading (or the end of the section); if that is zero or negative, the budget is estimated from the word count and marked "estimated". The topic appears as a small hint.
- **Leading symbols** such as `★ ● ▶ • ✦` are stripped and change nothing.
- **`Name: text`** lines belong only to that person. In an `everyone` section, lines without a label are read by everybody. In another multi-speaker section that has labelled lines, unlabelled lines are hidden.
- **`Q: question A: answer`** lines: the question is a faint hint, only the answer is read.
- **Plain text lines are always read**, including hand-over sentences. Lines starting with `Transition:`, `Opening:`, `Note:` and similar, `[bracketed]` or `(parenthesised)` notes, and everything after a `Possible questions` line are hints: small, faint, never read and never counted. Old-style timestamped lines `M:SS Name, /path: "spoken text"` still work.
- **Speaker strip**: above every part the reading screen shows `Speaker · N. Title (· Topic)`, `Everyone` for shared sections, and `You · Name` for your own parts.
- **Sections list** on the settings screen shows every section and sub-section with time range, budget and speakers, with your parts highlighted. The summary line shows how many parts you have and the total time. **Load sample** inserts a small example.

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
