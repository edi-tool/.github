# edi-tool

教材づくりや出版・編集の実務に役立つ、オープンソースのWebツール集です。
漢字や表記ゆれの確認、板書写真の補正、図版や書影の作成に使えます。
インストールは不要で、原稿や画像ファイルはブラウザ内で処理します。

**[ツール一覧を開く](https://edi-tool.github.io/)**

---

## 🛠 公開中のツール

### 📚 教育・学習支援
* **[教育漢字さん: edu-kanji-checker](https://edi-tool.github.io/edu-kanji-checker/)**
    * PDF・Word 内の漢字を、小学校での学習学年別に分類して表示します。教材づくりやテキスト選定に。
* **[常用漢字さん: kanji-checker](https://edi-tool.github.io/kanji-checker/)**
    * PDF・Word 内の常用漢字外（表外漢字）を検出し、文脈つきで指摘します。人名用漢字も判別します。
* **[黒板補正さん: kokuban-adjust](https://edi-tool.github.io/kokuban-adjust/)**
    * 斜めから撮った黒板・ホワイトボードの写真を、正面から見た長方形に補正します。
* **[図形作成さん: zukei-drafter](https://edi-tool.github.io/zukei-drafter/)**
    * 数値入力から2D・3D図形を生成し、高解像度PNGやSVGとして保存します。教材・プリントの図版づくりに。
* **[学習指導要領アーカイブ: curriculum-archive](https://edi-tool.github.io/curriculum-archive/)**
    * 学習指導要領の用語の変遷を追うことが出来ます。


### 📖 出版・編集実務
* **[表記統一さん: hyoki-checker](https://edi-tool.github.io/hyoki-checker/)**
    * 文章中の表記ゆれを検出し、統一を提案します。辞書ベースと形態素解析（Beta）に対応。
* **[ページ調整さん: page-count](https://edi-tool.github.io/page-count/)**
    * 暫定ページ数から台割りに合うページ数を提案し、背幅を概算します。入稿前の確認に。
* **[立体書影さん: book-mockup](https://edi-tool.github.io/book_mockup/)**
    * 印刷用の展開カバーPDFから、判型と背幅どおりの立体書影を透過PNGで作ります。EC・販促用の書影づくりに。
* **[配色提案さん: color-palette](https://edi-tool.github.io/color-palette/)**
    * 印象語から方向性の違う配色を見比べ、AIに渡す配色指示文をコピーします。表紙・チラシ・教材の色決めに（試作版）。
* **[文字数集計さん: moji-counter](https://edi-tool.github.io/moji-counter/)**
    * 文章を貼るだけで文字数をすぐ集計します。改行・空白を除く数、上限の残り、原稿用紙換算に対応。
* **[QRコードさん: sku-to-qr](https://edi-tool.github.io/sku-to-qr/)**（社内向け）
    * SKU番号から商品ページの二次元コードを作成します。

---

## 🧪 開発中・検討中のツール

* **[ファイル閲覧さん（仮称）](https://edi-tool.github.io/file-viewer/)**（試験公開）
    * PSD・AI・一太郎などのファイルをブラウザで確認できます。対応形式や表示上の制約は [開発リポジトリ](https://github.com/edi-tool/file-viewer) に記載しています。
* **印税シミュレーター**
    * 著者や版元の情報を含まない、安全な計算機。

---

## 🌟 プロジェクトの指針
1.  **Low Barrier:** 専門的な知識がなくても、ブラウザがあれば誰でも使えること。
2.  **Practicality:** 実際の編集・教育のワークフローに基づいた機能であること。
3.  **Openness:** Apache License 2.0によるオープンソース公開を行い、知見を共有すること。

判定基準・出典の明示、取得失敗を「該当なし」と表示しないこと、外部送信の扱いなどの詳細は
[開発原則（PRINCIPLES.md）](https://github.com/edi-tool/.github/blob/main/PRINCIPLES.md) にまとめています。
誤判定や不具合は、各ツールのリポジトリの Issue からお知らせください（原稿の本文は貼らないでください）。

## 🔗 関連
* [surf90](https://github.com/surf90) — ライフセービング・海辺の安全のためのツール
* [napple02](https://github.com/napple02) — 開発者のプロフィール

## 📄 ライセンス
特に指定がない限り、プログラム・ソースコードは **[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)**、独自のマニュアル・解説記事は **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** の下で提供されています。名称・ロゴは **All Rights Reserved** とし、第三者の著作物には各ライセンスが適用されます。

詳細は [ライセンス運用方針](https://github.com/edi-tool/.github/blob/main/LICENSING.md) を参照してください。
