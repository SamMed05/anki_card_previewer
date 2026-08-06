# Anki Card Previewer & Deck Navigator

A lightweight, single-file web application to inspect, preview, and test Anki flashcard decks **exported in .txt format** directly in your web browser. 100% client-side with zero backend dependencies, only using HTML5, JavaScript, Tailwind CSS (via CDN) and MathJax v3 (the same one Anki uses).

This is only intended for previewing cards quickly online, so many advanced Anki features are missing and won't be implemented.

## Key Features

* Import with drag-and-drop `.txt` deck exports or pasted tab-separated text.
* Deck hierarchy and tags with automatic parsing of nested decks (`Parent::Child`).
* Multiple views
  * Card view for interactive flashcard review.
  * Split view with Front and Back side by side.
  * Table view with a searchable list of cards.
* LaTeX support with MathJax rendering for formulas (`\( ... \)` and `\[ ... \]`).
* Dark and light themes with automatic detection and manual switching.
* Auto back toggle for faster deck review.

## How to Export Decks from Anki

To export your cards for compatibility with this previewer:

1. Open **Anki**.
2. Go to **File** → **Export...**
3. Select **Notes in Plain Text (*.txt)** as the export format.
4. Check **Include deck name** leaving the rest as default.
5. Save the `.txt` file and open it in the previewer.

## License

[MIT](LICENSE.txt)
