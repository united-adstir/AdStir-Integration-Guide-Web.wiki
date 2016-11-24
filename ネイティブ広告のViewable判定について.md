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
