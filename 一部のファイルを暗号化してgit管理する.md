transcryptというツールを使って実現する

https://github.com/elasticdog/transcrypt

全部 READMEに書いてあるけど参考までに書く。

## Requirements

* Git
* Bash
* Openssl

## インストール

macなら

```
$ brew install transcrypt
```

mac以外は https://github.com/elasticdog/transcrypt/blob/master/INSTALL.md

## Usage

リポジトリにtranscryptを導入(各ローカルリポジトリで実行するのではなく、リモートのリポジトリを含め、プロジェクトで1回だけ実行)

```
$ transcrypt
```

対話式に色々聞かれるけど特に難しいことはない。

リポジトリのルートディレクトリに.gitattributesを作成し、追記

```
暗号化するファイルのパス filter=crypt diff=crypt
```

.gitattributesと暗号化するファイルをコミット

### 暗号化されているファイルのリスト

```
$ git ls-crypt
```

GitHubにpushするとGitHub上では暗号化されていることが確認できる

## cloneしてきた暗号化されているファイルを復号化

当然cloneしてきた直後は復号化できない(復号化のためのキーがわからないし、そもそも復号化するフィルタも実行されていない)。
キーを知っている人から教えてもらい、設定する必要がある。

キーを設定済みのローカルリポジトリで

```
$ transcrypt --display
```

を実行すると、キーを設定していないリポジトリで実行すべきコマンドを親切に教えてくれる。