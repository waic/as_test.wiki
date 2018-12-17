

# AS情報を作成するためのテストへご協力のお願い

2018-11-26 (2018-12-14 修正)

ウェブアクセシビリティ基盤委員会作業部会2 (実装) では、アクセシビリティ・サポーテッド (AS) 情報を作成するためのテストの見直しを行ってきました。

このテストは、JIS X 8341-3:2016 に基づくウェブコンテンツ作成の際に必要となる「アクセシビリティ・サポーテッド (AS) 情報」を作成するためのものです。このテストによって、ブラウザやスクリーンリーダーがウェブ技術 (HTML や CSS など) にどの程度対応しているか確認し、その結果をもとに AS 情報を作成します。

このたび、以下の要領でテストを実施する運びとなりました。WAIC 会員だけでなく、ウェブアクセシビリティに関心のある方へ広くテストへのご協力をお願いいたします。

## テスト実施要領

### テスト対象
[GitHub](https://github.com/waic/as_test) に公開されている以下のテスト

| テストタイトル | テストケース | テストコード |
| ---- | ---- | ---- |
| 同じリンクの中に入れた画像 (代替テキストなし) とテキスト (1. 画像 2. テキスト) | [WAIC-TEST-0001-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0001-01.txt) | [WAIC-CODE-0001-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0001-01) |
| 同じリンクの中に入れた画像 (代替テキストなし) とテキスト (1. テキスト 2. 画像) | [WAIC-TEST-0001-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0001-02.txt) | [WAIC-CODE-0001-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0001-02) |
| 同じ段落の中に入れた画像 (代替テキストなし) とテキスト | [WAIC-TEST-0001-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0001-03.txt) | [WAIC-CODE-0001-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0001-03) |
| 同じリンクの中に入れた画像 (代替テキストあり) とテキスト (1. 画像 2. テキスト) | [WAIC-TEST-0002-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0002-01.txt) | [WAIC-CODE-0002-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0002-01) |
| 同じリンクの中に入れた画像 (代替テキストあり) とテキスト (1. テキスト 2. 画像) | [WAIC-TEST-0002-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0002-02.txt) | [WAIC-CODE-0002-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0002-02) |
| フォーカス移動順序を指定した複数のフォームコントロール (マークアップ順) | [WAIC-TEST-0003-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0003-01.txt) | [WAIC-CODE-0003-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0003-01) |
| フォーカス移動順序を指定した複数のフォームコントロール (非マークアップ順) | [WAIC-TEST-0003-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0003-02.txt) | [WAIC-CODE-0003-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0003-02) |
| フォーカス移動順序を指定した複数のリンク (マークアップ順) | [WAIC-TEST-0003-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0003-03.txt) | [WAIC-CODE-0003-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0003-03) |
| フォーカス移動順序を指定した複数のリンク (順序に重複あり) | [WAIC-TEST-0003-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0003-04.txt) | [WAIC-CODE-0003-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0003-04) |
| イメージマップ (マップの判別) | [WAIC-TEST-0004-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0004-01.txt) | [WAIC-CODE-0004-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0004-01) |
| イメージマップ (代替テキストあり) | [WAIC-TEST-0004-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0004-02.txt) | [WAIC-CODE-0004-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0004-02) |
| イメージマップ内の area 要素 (代替テキストあり) | [WAIC-TEST-0004-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0004-03.txt) | [WAIC-CODE-0004-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0004-03) |
| イメージマップ内の area 要素 (リンク機能) | [WAIC-TEST-0004-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0004-04.txt) | [WAIC-CODE-0004-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0004-04) |
| イメージマップ内の area 要素 (リンクの判別) | [WAIC-TEST-0004-05](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0004-05.txt) | [WAIC-CODE-0004-05](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0004-05) |
| ページタイトルを指定した title 要素 | [WAIC-TEST-0005-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0005-01.txt) | [WAIC-CODE-0005-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0005-01) |
| a 要素に指定したテキスト | [WAIC-TEST-0006-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0006-01.txt) | [WAIC-CODE-0006-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0006-01) |
| a 要素に指定した画像 (代替テキストあり)
 | [WAIC-TEST-0006-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0006-02.txt) | [WAIC-CODE-0006-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0006-02) |
| a 要素に指定したテキスト (title 属性あり) | [WAIC-TEST-0006-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0006-03.txt) | [WAIC-CODE-0006-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0006-03) |
| テキスト入力フィールドと送信ボタン | [WAIC-TEST-0007-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0007-01.txt) | [WAIC-CODE-0007-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0007-01) |
| セレクトメニューと送信ボタン | [WAIC-TEST-0007-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0007-02.txt) | [WAIC-CODE-0007-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0007-02) |
| 送信ボタンに指定した画像 (代替テキストあり) | [WAIC-TEST-0008-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0008-01.txt) | [WAIC-CODE-0008-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0008-01) |
| 代替テキストを指定した画像 | [WAIC-TEST-0009-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0009-01.txt) | [WAIC-CODE-0009-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0009-01) |
| 表題を指定した caption 要素 | [WAIC-TEST-0010-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-01.txt) | [WAIC-CODE-0010-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-01) |
| テーブルの開始位置及び終了位置 | [WAIC-TEST-0010-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-02.txt) | [WAIC-CODE-0010-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-02) |
| テーブルの行数及び列数 | [WAIC-TEST-0010-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-03.txt) | [WAIC-CODE-0010-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-03) |
| データセルと見出しセル (行見出し) | [WAIC-TEST-0010-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-04.txt) | [WAIC-CODE-0010-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-04) |
| データセルと見出しセル (列見出し) | [WAIC-TEST-0010-05](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-05.txt) | [WAIC-CODE-0010-05](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-05) |
| データセルと見出しセル (scope 属性あり : 行見出し) | [WAIC-TEST-0010-06](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-06.txt) | [WAIC-CODE-0010-06](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-06) |
| データセルと見出しセル (scope 属性あり : 列見出し) | [WAIC-TEST-0010-07](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-07.txt) | [WAIC-CODE-0010-07](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-07) |
| データセルと見出しセル (id 属性及び headers 属性) | [WAIC-TEST-0010-08](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0010-08.txt) | [WAIC-CODE-0010-08](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0010-08) |
| h1 要素〜 h6 要素 | [WAIC-TEST-0011-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0011-01.txt) | [WAIC-CODE-0011-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0011-01) |
| section 要素内の h1 要素 | [WAIC-TEST-0011-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0011-02.txt) | [WAIC-CODE-0011-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0011-02) |
| h1 要素〜 h6 要素へ直接移動して読み上げられるかの確認 | [WAIC-TEST-0011-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0011-03.txt) | [WAIC-CODE-0011-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0011-03) |
| テキスト入力フィールドとラベル (label 要素) | [WAIC-TEST-0012-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0012-01.txt) | [WAIC-CODE-0012-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0012-01) |
| チェックボックスとラベル (label 要素)
 | [WAIC-TEST-0012-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0012-02.txt) | [WAIC-CODE-0012-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0012-02) |
| ラジオボタンとラベル (label 要素)
 | [WAIC-TEST-0012-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0012-03.txt) | [WAIC-CODE-0012-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0012-03) |
| セレクトメニューとラベル (title 属性)
 | [WAIC-TEST-0012-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0012-04.txt) | [WAIC-CODE-0012-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0012-04) |
| テキスト入力フィールドとラベル (title 属性)
 | [WAIC-TEST-0012-05](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0012-05.txt) | [WAIC-CODE-0012-05](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0012-05) |
| longdesc 属性 | [WAIC-TEST-0013-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0013-01.txt) | [WAIC-CODE-0013-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0013-01) |
| 順序付きリスト (ol 要素) | [WAIC-TEST-0014-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0014-01.txt) | [WAIC-CODE-0014-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0014-01) |
| ul 要素に指定した順序なしリストが表示・読み上げされるかの確認 | [WAIC-TEST-0014-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0014-02.txt) | [WAIC-CODE-0014-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0014-02) |
| dl 要素に指定した説明リストが表示・読み上げされるかの確認 | [WAIC-TEST-0014-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0014-03.txt) | [WAIC-CODE-0014-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0014-03) |
| 強調 (em 要素) | [WAIC-TEST-0015-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-01.txt) | [WAIC-CODE-0015-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-01) |
| 重要 (strong 要素) | [WAIC-TEST-0015-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-02.txt) | [WAIC-CODE-0015-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-02) |
| 引用 (blockquote 要素) | [WAIC-TEST-0015-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-03.txt) | [WAIC-CODE-0015-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-03) |
| 引用 (q 要素) | [WAIC-TEST-0015-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-04.txt) | [WAIC-CODE-0015-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-04) |
| 上付き文字 (sup 要素) | [WAIC-TEST-0015-05](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-05.txt) | [WAIC-CODE-0015-05](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-05) |
| 下付き文字 (sub 要素) | [WAIC-TEST-0015-06](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0015-06.txt) | [WAIC-CODE-0015-06](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0015-06) |
| ページの言語 | [WAIC-TEST-0016-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0016-01.txt) | [WAIC-CODE-0016-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0016-01) |
| インラインフレームの説明 (title 属性) | [WAIC-TEST-0017-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0017-01.txt) | [WAIC-CODE-0017-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0017-01) |
| インラインフレームによるブロックスキップ | [WAIC-TEST-0017-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0017-02.txt) | [WAIC-CODE-0017-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0017-02) |
| fieldset 要素及び legend 要素によるグループ化 (ラジオボタン) | [WAIC-TEST-0018-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0018-01.txt) | [WAIC-CODE-0018-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0018-01) |
| fieldset 要素及び legend 要素によるグループ化 (チェックボックス)
 | [WAIC-TEST-0018-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0018-02.txt) | [WAIC-CODE-0018-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0018-02) |
| fieldset 要素及び legend 要素によるグループ化 (テキスト入力フィールド) | [WAIC-TEST-0018-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0018-03.txt) | [WAIC-CODE-0018-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0018-03) |
| リンクの目的の特定 (リスト項目) | [WAIC-TEST-0019-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0019-01.txt) | [WAIC-CODE-0019-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0019-01) |
| リンクの目的の特定 (段落) | [WAIC-TEST-0019-02](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0019-02.txt) | [WAIC-CODE-0019-02](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0019-02) |
| リンクの目的の特定 (テーブル) | [WAIC-TEST-0019-03](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0019-03.txt) | [WAIC-CODE-0019-03](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0019-03) |
| リンクの目的の特定 (見出し) | [WAIC-TEST-0019-04](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0019-04.txt) | [WAIC-CODE-0019-04](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0019-04) |
| 入れ子になったリストのリンクテキストと親のリスト項目を組み合わせて、リンクの目的を特定することができるかの確認 | [WAIC-TEST-0019-05](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0019-05.txt) | [WAIC-CODE-0019-05](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0019-05) |
| select 要素内の option 要素をグループ化するために optgroup 要素を使用した場合、各グループが表示・読み上げされるかの確認 | [WAIC-TEST-0022-01](https://github.com/waic/as_test/blob/master/WAIC-TEST/HTML/WAIC-TEST-0022-01.txt) | [WAIC-CODE-0022-01](https://waic.github.io/as_test/WAIC-CODE/WAIC-CODE-0022-01) |


### 2018 年度のテスト実施期間
2018年12月25日 (火) から 2019年1月31日（木）まで

### テスト実施方法
テストの実施方法については、[AS情報を作成するためのテスト実施方法](https://github.com/waic/as_test/wiki/AS%E6%83%85%E5%A0%B1%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88%E5%AE%9F%E6%96%BD%E6%96%B9%E6%B3%95) をご参照ください。

### テスト結果の送信方法
テスト結果は以下の2つの方法でお送りいただけます。

 - [ASテスト結果入力フォーム](https://goo.gl/forms/I00P6qvzW1Ny2JV63) から送信
 - メールによる送信

## テスト結果をメールでお送りいただく場合について

AS テストの結果をメールでお送りいただく場合には、以下の記載項目及び記載方法をご確認いただき、[]()までお送りください。

### 1. テストケースの番号
テストケース番号のうち、"WAIC-TEST-" 以降を入力してください。
例：WAIC-TEST-0001-01 の場合、0001-01 を入力します。

### 2. テスト実施日
テストを実施した日を YYYY/MM/DD の形式で入力します。

### 3. テスト実施者
 - 氏名
 - メールアドレスを入力します。
   ここに入力いただいたメールアドレスは、テスト結果の内容についてテスト実施者へ確認する必要がある場合にのみ使用します。それ以外の目的で使用することはありません。

### 4. テスト実施環境
 - OS
 - ブラウザ
 - 支援技術
 - 支援技術に対する追加の設定
   「[支援技術の一般的な設定](#支援技術の一般的な設定)」をご確認いただき、その内容と異なる設定または追加の設定を行っている場合には、その設定内容を入力してください。

OS、ブラウザ、支援技術のバージョンを確認する方法については、「[テスト実施環境の確認方法](#テスト実施環境の確認方法)」をご確認ください。

### 5. テスト結果
ビジュアルブラウザのテストを行う場合はテストケースの「期待される結果 (視覚閲覧環境)」について、以下を入力してください。
スクリーンリーダーのテストを行う場合はテストケースの「期待される結果 (音声閲覧環境)」について、以下を入力してください。
なお、期待される結果が複数の項目からなる場合には、項目ごとに入力します。

 - 期待される結果
「期待される結果 (視覚閲覧環境)」又は「期待される結果 (音声閲覧環境)」の内容をコピーします。  
例（WAIC-TEST-0001-01 の場合）：  
（視覚閲覧環境）代替テキストやコンテンツと誤解されるようなファイル名や URL などが表示されない  
（音声閲覧環境）アイコン画像の代替テキストは何も読み上げられず、リンクテキスト “ウェブアクセシビリティ基盤委員会公開サイト” のみが読み上げられる
 - 操作内容
マウスやキーボードなどで操作した内容を入力してください。  
例（WAIC-TEST-0001-01 の場合）：   
（視覚閲覧環境）ブラウザを画像非表示に設定変更し、表示内容を確認した  
（音声閲覧環境）リンク「ウェブアクセシビリティ基盤委員会公開サイト」に Tab キーで移動した。
 - 得られた結果
上記「操作内容」に入力した操作の結果、得られた内容を入力してください。  
例（WAIC-TEST-0001-01 の場合）：  
（視覚閲覧環境）リンクテキスト「ウェブアクセシビリティ基盤委員会公開サイト」のみが表示され、画像のファイル名や URL 等は表示されなかった。  
（音声閲覧環境）リンクテキスト「ウェブアクセシビリティ基盤委員会公開サイト」のみ読み上げられた。
 - 期待される結果を満たしているか ?
上記の得られた結果が「期待される結果」を満たしているかどうか、ラジオボタンを選択します。

### 6. 備考
テスト結果入力の際、フォームに記載しきれなかった事項や補足事項などありましたら入力してください。
