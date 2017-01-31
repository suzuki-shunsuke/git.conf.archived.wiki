## Git LFS

### リンク

* [仕様](https://github.com/git-lfs/git-lfs/blob/master/docs/spec.md)

---

* Git LFS では大きなファイルblobの代わりにpointer fileだけを管理


### pointer file

* utf-8文字のみを含むテキストファイル
* 各行は `{key} {value}` というフォーマット
* {key}と{value}の間は半角スペース1個
* keyで使える文字は `[a-z] [0-9] . -`
* 最初のキーは常に`version`
* key/valueの行はアルファベット昇順にソートされている(versionを除く)
* valueには改行文字は含まれない
* Pointer files MUST be stored in Git with their executable bit matching that of the replaced file.

## 必須のキー

* version: pointer ファイルを指し示す URL。

version is a URL that identifies the pointer file spec. Parsers MUST use simple string comparison on the version, without any URL parsing or normalization. It is case sensitive, and %-encoding is discouraged.
oid tracks the unique object id for the file, prefixed by its hashing method: {hash-method}:{hash}. Currently, only sha256 is supported.
size is in bytes.