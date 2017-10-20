## PR

```
$ git help pull-request
usage: git pull-request [-f] [-m <MESSAGE>|-F <FILE>|-i <ISSUE>|<ISSUE-URL>] [-o] [-b <BASE>] [-h <HEAD>]
```

```
$ git pull-request -b master -h develop
```

## Merge

Later

## Deploy

* https://developer.github.com/v3/repos/deployments/#create-a-deployment

```
POST /repos/:owner/:repo/deployments
ref: タグ
environment: 環境を表す文字列(default: production)
description:
```

### deployment APIを使ってCLIでデプロイするイメージ

```
$ npm run deploy [-i] [-d description] <env> <TAG>
```

-i オプションでエディタが起動し、descriptionを記述できる