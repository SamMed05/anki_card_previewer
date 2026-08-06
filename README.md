# Anki Card Online Previewer & Deck Navigator

A lightweight, single-file web application to inspect, preview, and test Anki flashcard decks **exported in `.txt` or `.apkg` format** directly in your web browser. 100% client-side with zero backend dependencies, only using HTML5, JavaScript, Tailwind CSS (via CDN) and MathJax v3 (the same one Anki uses).

SVGs, iframes, codeblocks & MathJax blocks are supported. Images are currently NOT supported.

This is only intended for previewing cards quickly on the web, so many advanced Anki features are missing and won't be implemented. Tags might also not work properly in some cases.

![screenshot](screenshot.png)

## Key Features

* Import with drag-and-drop `.txt` or `.apkg` deck exports or pasted tab-separated text.
* Deck hierarchy and tags with automatic parsing of nested decks (`Parent::Child`).
* Multiple views
  * Card view for interactive flashcard review.
  * Split view with Front and Back side by side.
  * Table view with a searchable list of cards.
* LaTeX support with MathJax rendering for formulas (`\( ... \)` and `\[ ... \]`).
* Dark and light themes with automatic detection and manual switching.
* Auto back toggle for faster deck review.

## License

[MIT](LICENSE.txt)
