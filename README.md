# Qiita
https://qiita.com/sori883

# 執筆するには
ファイルを作成する
```
bun run new
```

ファイルの以下を変更する
- title
- tags

必要に応じて変更
- private
- organization_url_name
- slide
- ignorePublish

```
---
title: newArticle001 # 記事のタイトル
tags:
  - "" # タグ（ブロックスタイルで複数タグを追加できます）
private: false # true: 限定共有記事 / false: 公開記事
updated_at: "" # 記事を投稿した際に自動的に記事の更新日時に変わります
id: null # 記事を投稿した際に自動的に記事のUUIDに変わります
organization_url_name: null # 関連付けるOrganizationのURL名
slide: false # true: スライドモードON / false: スライドモードOFF
ignorePublish: false # true: `publish`コマンドにおいて無視されます（Qiitaに投稿されません） / false: `publish`コマンドで処理されます（Qiitaに投稿されます）
---
# new article body

```


# エラー
https://qiita.com/soranjiro/items/ff4ad837bdfb9e921593