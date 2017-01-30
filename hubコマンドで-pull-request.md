```
Usage: hub pull-request [-foc] [-b <BASE>] [-h <HEAD>] [-a <USERS>] [-M <MILESTONE>] [-l <LABELS>]
       hub pull-request -m <MESSAGE>
       hub pull-request -F <FILE> [--edit]
       hub pull-request -i <ISSUE>
```

GitHub Pull Requestを生成する。

## -f, --force

プッシュされていないコミットのチェックをスキップ

## -m, --message <MESSAGE>

1行目をPull Requestのタイトルとし、残りをpull requestの説明文とする

## -F, --file <FILE>

Pull Requestのタイトルと説明をファイルから読み取る。

## -e, --edit

Pull Requestをサブミットする前にエディタを使ってファイルの内容を編集する

## -o, --browse

作成したPull Requestをブラウザで開く

## -c, --copy

作成したPull RequestのURLを出力する代わりにクリップボードに貼り付ける。

## -p, --push

Pull Requestを作成する前に現在のブランチを<HEAD>にプッシュする

## -b, --base <BASE>

Pull Requestのベースブランチ。デフォルトはデフォルトブランチ(通常はmaster)。
フォーマットは [OWNER:]BRANCH

## -h, --head <HEAD>

head ブランチ。デフォルトはカレントブランチ。フォーマットは [OWNER:]BRANCH

## -a, --assign <USERS>

作成する Pull RequestにアサインするGitHub handles のカンマつなぎのリスト

## -M, --milestone <ID>

Pull RequestにGitHub milestone を idを指定して追加する

## -l, --labels <LABELS>

Pull Requestに追加するラベルのリスト(カンマつなぎ)

