# v4.5.5-nikque.40 (2027-01-01)

## 日本語

棋譜の読み込みに失敗しても、今の対局を残します。棋譜の置き換えに失敗したときは、選手表の復元を試みます。

- ログの保存先が book や評価ファイルと重なると、警告を表示してそのログの書き込みを中止します。
- 手順と同じ行に `40-24` などの結果がある `.txt` は、`open`・`load` で警告を表示して開けます。手がない場合や `f5d6 z9` のような誤った手がある場合は開きません。
- AVX2 の Linux 版で、`importscore` などが異常終了したり、終わらなかったりすることがありました。
- `book extract` の `all` と `draw` は、大文字と小文字を区別しません。
- 探索・評価・book の形式と既定値は変わりません。以前の book をそのまま使えます。

[修正一覧](https://github.com/Nikque/edax-reversi-AVX/blob/v4.5.5-nikque.40/RELEASE-NOTES.ja.md#v455-nikque40)

## English

Failed loads preserve the current game. If saving a game fails, the engine attempts to restore the player list.

- If a log would overwrite a book or the evaluation file, the engine warns you and skips that log.
- `open` and `load` accept a score such as `40-24` after the moves on a line in a `.txt` file and issue a warning. They reject empty move lists and invalid moves such as `z9` in `f5d6 z9`.
- In AVX2 builds for Linux, commands that compare symmetric positions, such as `importscore`, could crash or never end.
- `book extract` accepts `all` and `draw` in any letter case.
- Search, evaluation, book formats and defaults are unchanged. Existing books remain compatible.

[Release notes](https://github.com/Nikque/edax-reversi-AVX/blob/v4.5.5-nikque.40/RELEASE-NOTES.md#v455-nikque40)
