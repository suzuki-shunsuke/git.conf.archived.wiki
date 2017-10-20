以下は gitをhubのエイリアスとする。

```
$ git compare <引数>
```

引数 | base | head
--- | --- | ---
なし | origin/master | origin/<current branch>
A | origin/master | origin/A
A..B | origin/B | origin/A
A B | |
A B..C | |