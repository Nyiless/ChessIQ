# ChessIQ

ChessIQ is an offline chess analysis and training app. Review a game with Stockfish, compare candidate moves on the board, and turn missed opportunities into practice puzzles.

| Board arrows | What they show |
| --- | --- |
| Green, blue and yellow | Stockfish’s top three lines, in order |
| Purple | Up to three strong alternatives outside the top three |
| Red | Mistakes or blunders that still leave a playable position |

## Quick start

Open `ChessIQ.html` from the standalone download or `index.html` from the source package in a modern browser. The engine, chess pieces and opening book are built in. You can analyze games offline without an account.

## Review your first game

1. Select **Import / export**. On mobile, open **Settings** first.
2. Paste a PGN or drop a PGN file into the text area and select **Import PGN**. To study a single position, paste its FEN and choose **Import FEN**.
3. Select **Game review**. Click a point on the evaluation graph to jump to that position.
4. Open **Coach** to compare the move you played with the engine line. Choose **Practice** in the Review tab to try a missed opportunity again.

To explore a line without playing it, select a suggestion and step through the preview with the arrow keys. Playing a different move from an earlier position saves the original line under **Variations**.

## Reading the analysis

The main evaluation uses White’s perspective. Positive scores favor White and negative scores favor Black. The purple and red panels show the score for the player about to move.

- **Good alternatives** shows up to three moves that give up fewer than five estimated percentage points compared with the best move at the same depth.
- **Moves to avoid** shows up to three mistakes, including at most one blunder. Each leaves the moving side at −0.50 pawns or better with no detected forced mate. This threshold does not guarantee a draw or win.

Both panels can show fewer moves when few qualify. You can toggle purple and red arrows separately. Deeper searches can change the rankings.

## Saving games

Games, preferences and practice progress stay in your browser. Export annotated PGNs before clearing browser data. PGN export includes comments and available evaluations for the current line. Save to the local library to keep variations.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| ← / → | Step through moves or a preview |
| Home / End | Jump to the start or latest position |
| [ / ] | Find the previous or next critical move |
| F | Flip the board |
| V | Open variations |
| Space | Start or stop analysis |
| Esc | Exit preview or focus mode |

## Development

Use Node 22+ and Python 3. Run from the extracted folder.

```sh
npm ci
npm ci --prefix tests
python3 build.py
npm test --prefix tests
python3 -m http.server 8080
```

In another terminal run `node browser.cjs` and `node touch.cjs`. Run `node good.cjs` and `node warnings.cjs` to check the alternative move panels. Set CHROME to the Chromium executable if it differs from /usr/bin/chromium. The browser checks use a local server and synthetic games. The touch test uses Chromium emulation and disables network after page load.

Edit layout.html, style.css and the JavaScript modules, then rebuild. index.html is generated. quality.js retains the original classifier markers for tests/lib.js. The original suite is in tests/suite.js. Additional cases live in tests/regression.js.

## Credits

- Stockfish.js 10.0.2, GPL v3, https://github.com/nmrugg/stockfish.js and https://github.com/official-stockfish/Stockfish
- Chessground 9.2.1, GPL v3, https://github.com/lichess-org/chessground including Cburnett chess pieces by Colin M.L. Burnett
- chess.js 0.10.3, BSD, https://github.com/jhlywa/chess.js
- Tabler Icons, MIT, https://github.com/tabler/tabler-icons
- 3,865 opening entries from https://github.com/lichess-org/chess-openings (CC0), included as a.tsv through e.tsv.

Dependency versions are pinned by the lockfiles. License texts are included under licenses. Observe the GPL and other applicable terms when redistributing the combined application.

## License

The original ChessIQ code and documentation are available under the [MIT License](LICENSE). Third-party code, assets and data retain their own licenses. The combined index.html includes Chessground and Stockfish.js and is distributed under [GPL v3](licenses/Stockfish). See [licenses](licenses/) for the third-party terms and the development instructions above to rebuild from source.
