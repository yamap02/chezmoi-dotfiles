# pptx の読み取り

- `python-pptx` を前提にしない（未導入で失敗が繰り返されたため）。
- pptx の中身は `python3 -I` と `zipfile`、XML の解析で読む。
- 展開は `unzip` ではなく `zipfile.ZipFile(path).extractall(dir)` を使う（日本語ファイル名のクォート事故を避ける）。
