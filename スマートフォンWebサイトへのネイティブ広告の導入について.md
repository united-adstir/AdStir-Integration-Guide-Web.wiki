## 実装規定

| 種別 | 規定 |
|:--|:--|
| スポンサー表記 | 「PR」「スポンサー広告」「Sponsored」「広告」「AD」等、**広告である事を示す表示を必ず行ってください。** |
| 全般 | **パラメーターとレスポンスで記述する素材は統一させてください。**各広告素材は、実装した素材は必ず視認可能な形で実装してください。例としてアイコン、タイトル、説明文の3つの素材を要求するコードを記載した場合に、アイコン、タイトルしか表示しない事はNGとなります。アイコン、タイトルしか使わない場合には、実装コード上もアイコン、タイトルのみを要求する様にしてください。 |
| テキスト素材（タイトル・説明文） | **文字数を必ず半角20文字以上で設定してください。**最大文字数を半角20文字未満に設定してしまうと、広告案件が適切に表示できない恐れがあります。|
| 全般 | **クリックエリアに対して他のコンテンツを含まないでください。** |
| バナー素材・アイコン素材 | **アスペクト比の変更、トリミングは禁止**としています。（拡大、縮小については可） |

## HTMLタグ(HTML文字列方式)
このコードは実装の全体をつかむためのサンプルですので、この通りに実装しても動作しません。
実際に広告を実装する際は、パラメータ詳細・レスポンス詳細の項目をよく確認して必要なパラメータの設定及び処理を記述する必要があります。
ただし、表示する広告は、[[ネイティブ広告ガイドライン]]に従っている必要があります。

```html
<script type="text/javascript">
var adstir_vars = {
  ver: "4.0",
  type: "native",
  app_id: "メディアID",
  ad_spot: 枠No,
  async: false,
  // 書き出すHTMLを設定します。各要素はレスポンス詳細をご覧ください。
  native_html: "<a href=\"%%CLICK_URL%%\"><img src=\"%%IMAGE%%\"><br><img src=\"%%ICON%%\"><br>%%TITLE%%<br>%%DESCRIPTION%%<br>%%CTA%%<br>%%RATING%%<br>%%ADVERTISER%%</a><a href=\"%%OPTOUT_URL%%\">オプトアウト</a>"
};
</script>
<script type="text/javascript" src="http://js.ad-stir.com/js/adstir_native.js"></script>
```

## HTMLタグ(コールバック方式)
このコードは実装の全体をつかむためのサンプルですので、この通りに実装しても動作しません。
実際に広告を実装する際は、パラメータ詳細・レスポンス詳細の項目をよく確認して必要なパラメータの設定及び処理を記述する必要があります。
ただし、表示する広告は、[[ネイティブ広告ガイドライン]]に従っている必要があります。

```html
<script type="text/javascript">
var adstir_vars = {
  ver: "4.0",
  type: "native",
  app_id: "メディアID",
  ad_spot: 枠No,
  async: false,
  native_callback: function(response){
    // 広告レスポンスが正常に取得できた時に行う処理を実装
    // レスポンスオブジェクトのついてはレスポンス詳細をご覧ください
    document.write("<a href=\""+response.clickUrl+"\">");
    document.write("<img src=\""+response.image+"\">");
    document.write("<br>");
    document.write("<img src=\""+response.icon+"\">");
    document.write("<br>");
    document.write(response.title);
    document.write("<br>");
    document.write(response.description);
    document.write("<br>");
    document.write(response.cta);
    document.write("<br>");
    document.write(response.rating);
    document.write("<br>");
    document.write(response.advertiser);
    document.write("</a>");
    document.write("<a href=\""+response.optoutUrl+"\">オプトアウト</a>");
  }
};
</script>
<script type="text/javascript" src="http://js.ad-stir.com/js/adstir_native.js"></script>
```

## レスポンス詳細

### response.clickUrl / %%CLICK_URL%%

クリックURLを返却します。
クリックURLはjavascript:から始まるため、必ずaタグのhrefに対して設定してください。

### response.title / %%TITLE%%

タイトルの文字列を返却します

### response.description / %%DESCRIPTION%%

説明文の文字列を返却します

### response.cta / %%CTA%%

CTAボタンテキストの文字列を返却します

### response.image / %%IMAGE%%

バナー画像のURLを返却します

### response.icon / %%ICON%%

アイコン画像のURLを返却します

### response.rating / %%RATING%%

レーティングの数値を返却します

### response.advertiser / %%ADVERTISER%%

広告主名を返却します

### response.optoutUrl / %%OPTOUT_URL%%

オプトアウトのURLを返却します。
オプトアウトリンクは、明確にオプトアウトリンクとわかるように設置してください。

## 組み込みTIPS

### 画像を一定のサイズに収めるには

ネイティブ広告の掲載にあたっては、画像のアスペクト比(縦横比)を変更することを禁止しております。
ですが、既存のレイアウトに馴染ませるため、画像の縦横の最大サイズを定義したいケースもあると思います。
そういった場合には、下記の様にCSSを設定していただくことで、モダンなブラウザではレイアウトを崩すこと無く表示できます。
下記ではHTML文字列方式の変数タグを使用していますが、**実際にnative_htmlに挿入する際は、ダブルクオーテーション(")のエスケープ、改行の削除が必要です。**

```html
<a href="%%CLICK_URL%%">
<div style="display: table-cell; width: 80px; height: 80px; line-height: 0; text-align: center; vertical-align: middle;">
<img src="%%ICON%%" style="max-width: 80px; max-height: 80px;" />
</div>
<div style="display: table-cell; vertical-align: middle;">
[PR]%%TITLE%%<br />%%DESCRIPTION%%
</div>
</a>
```