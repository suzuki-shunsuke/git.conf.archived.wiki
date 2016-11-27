* [リビジョン間にマージされたプルリクの一覧を取得する](list-merge-pr)
* [デプロイ時に指定したブランチ・リビジョン・タグに切り替える](switch-rev)

## 差分のファイル名の一覧を取得する

```
$ git diff --name-only HEAD..HEAD^2
```

## 不要になったブランチを削除する

https://git-scm.com/book/ja/v2/Git-%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E6%A9%9F%E8%83%BD-%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%AE%E7%AE%A1%E7%90%86

現在作業中のブランチにマージ済みのブランチを調べるには git branch --merged を実行します。

```
$ git checkout master
$ git branch --merged | xargs git branch -d
```

## リモートのブランチを削除する

HEADにマージされているリモートブランチを削除する

```
$ git branch -r --merged | grep "^ *origin/" | sed -e "s/origin\/\(.*\)/\1/" | xargs -I{} -n 1 -P 8 git push origin :{}
```


## 特定のリモートリポジトリのブランチ名の一覧が見たい

```
$ git branch -r | grep "^ *origin/"
```

## 特定のブランチのログを見る(ブランチを切り替えないで)

```
$ git log ブランチ名
```

