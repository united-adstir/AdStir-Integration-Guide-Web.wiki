## 実装規定

[ネイティブ広告ガイドライン](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3)に従って掲載をお願いいたします。

## HTMLタグ(HTML文字列方式)

以下はサンプルコードとなります。
実際にはメディアID、枠Noを管理画面から取得し、任意のレイアウトで掲載してください。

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

以下はサンプルコードとなります。
実際にはメディアID、枠Noを管理画面から取得し、任意のレイアウトで掲載してください。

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
    document.write("<img src=\""+response.image+"\" class=\""+response.inviewDetectionIdentifier+"\">");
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

**`response.clickUrl` / `%%CLICK_URL%%`**

クリックURLを返却します。
クリックURLは`javascript:`から始まるため、必ずaタグのhrefに対して設定してください。

例 `<a href="%%CLICK_URL%%">`

**`response.title` / `%%TITLE%%`**

タイトルの文字列を返却します。

**`response.description` / `%%DESCRIPTION%%`**

説明文の文字列を返却します。

**`response.cta` / `%%CTA%%`**

CTAボタンテキストの文字列を返却します

**`response.image` / `%%IMAGE%%`**

バナー画像のURLを返却します。

**`response.icon` / `%%ICON%%`**

アイコン画像のURLを返却します

**`response.rating` / `%%RATING%%`**

レーティングの数値を返却します。

**`response.advertiser` / `%%ADVERTISER%%`**

広告主名を返却します。

**`response.optoutUrl` / `%%OPTOUT_URL%%`**

オプトアウトのURLを返却します。
オプトアウトリンクは、明確にオプトアウトリンクとわかるように設置してください。

**`response.inviewDetectionIdentifier` / `%%INVIEW_DETECTION_IDENTIFIER%%`**

ネイティブ広告が実際に閲覧される位置に表示されたかを判定(Viewable判定と呼びます)するために必要なクラス名を返却します。

[ネイティブ広告のViewable判定について](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%81%AEViewable%E5%88%A4%E5%AE%9A%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

## 組み込みTIPS

### 画像を一定のサイズに収めるには

モダンなブラウザでは以下のようにすることで画像の最大サイズを定義することができます。（縦横比の変更はできません。）

※実際にnative_htmlに挿入する際は、ダブルクオーテーション(")のエスケープ、改行の削除が必要です。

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

