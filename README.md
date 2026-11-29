# quote

`quote` は, 標準入力またはファイルからのテキストをメール返信スタイルで引用（`>` を各行の先頭に付与）するシンプルな CUI ツールです.

## 特長

- 各行の先頭に `>` を付けて引用形式に変換
- パイプとの併用が可能

## Usage

```sh
echo "Hello,\nThis is a test." | quote
```

出力:

```text
> Hello,
> This is a test.
```

またはファイルから:

```sh
quote input.txt
```

## License

This project is licensed under the MIT License.

Third-party dependency licenses are listed in
[LICENSE-THIRD-PARTY.md](LICENSE-THIRD-PARTY.md).

## Author

TAKAHASHI Satoshi <hikobae@gmail.com>
