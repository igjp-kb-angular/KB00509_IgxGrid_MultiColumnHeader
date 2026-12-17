# IgxGrid 複数列ヘッダーの使い方

IgxGrid で、複数の列をまとめた「複数列ヘッダー」を表示するサンプルです。
`igx-column-group` を定義し、その配下に `igx-column` を定義すると、グループの見出しの下に各列の見出しが並びます。
このサンプルでは「Contact Information」というグループの下に、Country、Address、Phone、Fax の 4 列を置いています。

詳しい解説は、KB 記事「[IgxGrid 複数列ヘッダーの使い方](https://kb.jp.infragistics.com/?p=509)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-column-group` に見出し (`header`) を指定し、その中に 4 つの `igx-column` を配置しています。グリッドには、小さい表示サイズ (CSS 変数 `--ig-size`) を指定しています。
- [src/app/home/home.ts](src/app/home/home.ts): 表示するデータ (顧客情報) を定義しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
