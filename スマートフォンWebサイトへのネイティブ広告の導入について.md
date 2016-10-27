## 実装規定

- **クリックエリアに対して他のコンテンツを含まないでください。**
- 「PR」「スポンサー広告」「Sponsored」「広告」「AD」等、**広告である事を示す表示を必ず行ってください。**
- **パラメーターとレスポンスで記述する素材は統一させてください。**各広告素材は、実装した素材は必ず視認可能な形で実装してください。
  - 例えばアイコン、タイトル、説明文の3つの素材を要求するコードを記載した場合に、アイコン、タイトルしか表示しない事はNGとなります。アイコン、タイトルしか使わない場合には、実装コード上もアイコン、タイトルのみを要求するようにしてください。
- テキスト素材（タイトル・説明文）は、**文字数を必ず半角20文字以上で設定してください。**最大文字数を半角20文字未満に設定してしまうと、広告案件が適切に表示できない恐れがあります。
- バナー素材・アイコン素材の**アスペクト比の変更、トリミングは禁止**としています（拡大、縮小については可）。

## HTMLタグ(HTML文字列方式)
このコードは実装の全体をつかむためのサンプルですので、この通りに実装しても動作しません。
実際に広告を実装する際は、パラメータ詳細・レスポンス詳細の項目をよく確認して必要なパラメータの設定及び処理を記述する必要があります。
ただし、表示する広告は、[ネイティブ広告ガイドライン](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3)に従っている必要があります。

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
ただし、表示する広告は、[ネイティブ広告ガイドライン](https://github.com/united-adstir/AdStir-Integration-Guide-Web/wiki/%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96%E5%BA%83%E5%91%8A%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3)に従っている必要があります。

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

### `response.clickUrl` / `%%CLICK_URL%%`

クリックURLを返却します。
クリックURLは`javascript:`から始まるため、必ずaタグのhrefに対して設定してください。

### `response.title` / `%%TITLE%%`

タイトルの文字列を返却します

### `response.description` / `%%DESCRIPTION%%`

説明文の文字列を返却します

### `response.cta` / `%%CTA%%`

CTAボタンテキストの文字列を返却します

### `response.image` / `%%IMAGE%%`

バナー画像のURLを返却します

### `response.icon` / `%%ICON%%`

アイコン画像のURLを返却します

### `response.rating` / `%%RATING%%`

レーティングの数値を返却します

### `response.advertiser` / `%%ADVERTISER%%`

広告主名を返却します

### `response.optoutUrl` / `%%OPTOUT_URL%%`

オプトアウトのURLを返却します。
オプトアウトリンクは、明確にオプトアウトリンクとわかるように設置してください。

### `response.inviewDetectionIdentifier` / `%%INVIEW_DETECTION_IDENTIFIER%%`

ネイティブ広告が実際に閲覧される位置に表示されたかを判定(Viewable判定と呼びます)するために必要なクラス名を返却します。
詳しくは後述いたします。

## Viewable判定について

ネイティブ広告が実際に閲覧される位置に表示されたかを判定します。本ページではこの判定を**Viewable判定**と呼びます。
例えばページ読み込み初期状態では見えず、スクロールしないと見えない位置にある広告の場合、ページ読み込み初期状態では、閲覧される位置に表示されたとは扱わず、実際に見える位置までスクロールされて画面に表示されていれば、閲覧される位置に表示されたものとします。

### HTML文字列方式の場合

**`%%INVIEW_DETECTION_IDENTIFIER%%`**をclassとして指定する事で、ネイティブ広告領域のうち、どのHTML要素をViewable判定に使用するか指定する事ができます。

ただし、表示面積が0となる要素を指定した場合、Viewable判定が動作いたしません。
例えば、以下のような指定の場合、a要素の面積は幅0x高さ0=0となり、Viewable判定が動作いたしません。

```html
native_html: "<a href=\"%%CLICK_URL%%\" class=\"%%INVIEW_DETECTION_IDENTIFIER%%\"><div style=\"float:left;\"><div style=\"width:300px;height:300px;background: url(\'%%ICON%%\');\"></div><span>%%TITLE%%</span><br><span>%%DESCRIPTION%%</span><br><span onclick=\"window.open(\'%%OPTOUT_URL%%\');return false;\">PR</span></div></a>"
```

なお、HTML文字列方式では、`%%INVIEW_DETECTION_IDENTIFIER%%`によるclass指定がない場合、特定時点で取得されたネイティブ広告の要素を全て走査し、最も表示面積が大きい要素に対してViewable判定を行います。そのため、どの要素についてViewable判定を行えば良いか判断が難しい場合は、`%%INVIEW_DETECTION_IDENTIFIER%%`によるclass指定を行わなくても結構です。

ただし、特定時点で取得された要素でのみViewable判定を行う要素の決定を行いますので、広告描画のタイミングによっては、Viewable判定に使われる要素が、広告要素のうちの最大面積を占める要素でない可能性がございます。

そのような事態を回避し、常に特定要素でのViewable判定を行いたい場合に、`%%INVIEW_DETECTION_IDENTIFIER%%`によるclass指定を行ってください。要素にclass指定がされている場合、class指定されていない他の要素がViewable判定に使用される事はございません。この挙動は描画タイミングに影響されません。

`%%INVIEW_DETECTION_IDENTIFIER%%`によるclass指定は、複数の要素に対して行う事が可能です。複数の要素に対してclass指定をした場合、特定時点で取得できたclass指定された要素のうち、最も面積の大きい要素をViewable判定に使用します。要素にclass指定がされている場合、class指定がされていない要素がViewable判定に使用される事はございません。

### コールバック方式の場合

**`response.inviewDetectionIdentifier`**を用いて広告要素にclass指定をすることで、指定された広告要素に対してViewable判定が行われます。
HTML文字列方式とは異なり、**class指定がない場合はViewable判定が行われません**のでご注意ください。
また、class指定された広告要素の面積が全て0の場合もViewable判定が行われませんのでご注意ください。

`response.inviewDetectionIdentifier`によるclass指定は、複数の要素に対して行う事が可能です。複数の要素に対してclass指定をした場合、特定時点で取得できたclass指定された要素のうち、最も面積の大きい要素をViewable判定に使用します。class指定がされていない要素がViewable判定に使用される事はございません。

```html
  native_callback: function(response){
    // バナー画像に対してViewable判定を行います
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
```

なお、コールバック方式では、**`response.record_viewable()`**を用いる事で、ネイティブ広告が実際に閲覧される位置に表示されたものとしてAdStirに伝えることが可能です。`response.record_viewable()`は、AdStirのViewable判定機構を使用せず、代わりにご自身でViewable判定ロジックを実装する場合に使用してください。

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