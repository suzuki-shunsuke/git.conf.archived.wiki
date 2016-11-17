タグ 0.1.0と0.1.1間にマージされたプルリクの一覧を取得する

```
git log 0.1.0..0.1.1 --grep="Merge pull request" --merges --reverse --pretty=format:"%b %cd" --date=format:"%m/%d %H:%M:%S"
```

プルリクした人の名前は簡単に取得できなさそうなので諦めた。
