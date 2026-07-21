# michinoeki-data

michinoeki_app (道の駅来訪記録アプリ) の制覇チャレンジ定義配信用リポジトリ。

このリポジトリは **Public** です。個人情報・アプリのソースコードは一切含みません。
`challenges.json` のみを配置し、アプリ本体(Private リポジトリ `michinoeki-app`)から
起動時に以下の URL 経由で取得されます。

```
https://raw.githubusercontent.com/fonfei5klavier-spec/michinoeki-data/main/challenges.json
```

更新方法の詳細はアプリ本体リポジトリの `docs/data_management.md` を参照してください。
