# tokyo-fukui-map
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

福井県に関連する東京の場所の地図。

## デモ
https://code4fukui.github.io/tokyo-fukui-map/

## 機能
- 福井県の有名人の出生地や墓所など、東京にある福井県関連の場所を表示します
- それぞれの場所についてより詳しい情報へのリンクを提供します
- 各場所の座標のGeo3x3コードを表示します

## 使用法
このプロジェクトはDenoを使ってビルドプロセスを行います。実行方法は以下の通りです:

1. Denoをインストールする: https://deno.land/
2. リポジトリをクローンする: `git clone https://github.com/code4fukui/tokyo-fukui-map.git`
3. プロジェクトディレクトリに移動する: `cd tokyo-fukui-map`
4. 変換スクリプトを実行する: `deno run --allow-read --allow-write deno/cnv2.js` と `deno run --allow-read --allow-write deno/toml2html.js`
5. 生成された`index.html`ファイルをWebブラウザで開く。

## データ / API
このプロジェクトでは、福井県のウェブサイトのデータを使用しています: https://www.pref.fukui.lg.jp/doc/tokyo/fukuinoasiato/fukuinoasiato.html

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
