# tokage works VPM Listing

tokage works の Unity 用パッケージを、VCC（VRChat Creator Companion）や ALCOM から入れるための一覧。

## 使い方

次の URL を、VCC の「Settings > Packages > Add Repository」に入れます。ALCOM でも同じ URL を使えます。

```
https://tokage-works.github.io/vpm/index.json
```

前の URL（`https://khlizard.github.io/vpm/index.json`）を登録したままでも、同じ一覧が届きます（[khlizard/khlizard.github.io](https://github.com/khlizard/khlizard.github.io) が 1 日 1 回、写しを出し直します）。

[一覧のページ](https://tokage-works.github.io/vpm/) の「VCC に追加する」ボタンからも入れられます。

追加したあと、プロジェクトの管理画面でパッケージを選びます。

## 載っているパッケージ

| パッケージ | 内容 |
|---|---|
| [Procedural Cable Generator](https://github.com/tokage-works/unity-cable-generator) | Collider に沿ったケーブルのメッシュを作る、Unity のエディター拡張 |

## 一覧の作り方

`.github/workflows/build-listing.yml` が、`source.json` の `githubRepos` に並んだリポジトリの Release から zip を集めて `index.json` を作り、GitHub Pages に出します。

一覧は、次のときに作り直されます。

- `source.json`、`Website/`、ワークフローを変えて push したとき
- 毎日 1 回（3:17 JST）
- 手で回したとき：`gh workflow run build-listing.yml -R tokage-works/vpm`

パッケージの新しい版を出したあと、すぐ載せたいときは手で回します。

パッケージを足すときは、`source.json` の `githubRepos` に `所有者/リポジトリ名` を足し、上の表にも足します。Release に、ルートに `package.json` がある zip が付いている必要があります。

## ライセンス

[MIT License](LICENSE)
