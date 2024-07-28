CoCシナリオHTMLテンプレート_シンプル
配布元  
https://jxsn-wk.booth.pm/items/4385648
　  
　  
　  
　  
# 既存のHTMLシナリオに機能パーツを追加する
## (1)文字カウント
0.　必要ファイルは「parts.css」「parts.js」。  
シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」「parts.js」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
<script src="parts.js"></script>
```
※上記hrefはHTMLファイルと同階層に置いた場合のファイルパス。適宜書き換え。  
　  
　  　  
2.　HTMLファイルのbody要素内で任意の場所に以下を記述する。
```
<span id="countResult"></span>
```
　  
　  
3.　HTMLファイルのbodyタグ内に「onload="countText()"」を追記する。
```
<body onload="countText()">
```
　  
　  
4.　HTMLファイルの文字数カウントしたいタグ内に「id="countTextarea"」を追記する。
```
<div id="countTextarea">
ここの文字数がカウントされます。
</div>
```
　  
　  
　  
　  
## (2)コピペ時ふりがなON/OFF
0.　必要ファイルは「parts.css」「parts.js」。  
シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」「parts.js」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
<script src="parts.js"></script>
```
※上記hrefはHTMLファイルと同階層に置いた場合のファイルパス。適宜書き換え。  
　  
　  　  
2.　HTMLファイルのbody要素内で任意の場所に以下を記述する。
```
<!-- コピペ時ふりがなON/OFFパーツ：ここから -->
<div class="toggle_button">
  <input id="toggle" class="toggle_input" type='checkbox'>
  <label for="toggle" class="toggle_label">
    <span></span>
  </label>
</div>
<!-- コピペ時ふりがなON/OFFパーツ：ここまで -->
```
　  
　  
3.　HTMLファイルのbodyタグ内に「oncopy="rubyToggle()"」を追記する。
```
<body oncopy="rubyToggle()">
```
　  
　  
　  
　  
## (3)ライセンス表示
0.　必要ファイルは「parts.css」。  
シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
```
※下記hrefはHTMLファイルと同階層に置いた場合のファイルパス。適宜書き換え。  
　  
　  　  
2.　HTMLファイルのbody要素内で任意の場所に以下を記述する。
```
<!-- ライセンス表示パーツ：ここから -->
<div class="licence"></div>
<!-- ライセンス表示パーツ：ここまで -->
```
　  
　  
　  
　  
## (4)単語置換
0.　必要ファイルは「parts.css」「parts.js」。  
シナリオHTMLファイルを含むフォルダに配置する。※CSSは省略しても挙動に影響がない。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」「parts.js」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
<script src="parts.js"></script>
```
※上記hrefはHTMLファイルと同階層に置いた場合のファイルパス。適宜書き換え。  
　  
　  　  
2.　HTMLファイルのbody要素内で任意の場所に以下を記述する。
```
<!-- 単語置換パーツ：ここから -->
<form name="change">
単語1<input name="name0" type="text" value="" placeholder="{PC苗字}"><br> 
単語2<input name="name1" type="text" value="" placeholder="{PC名前}"><br> 
<br> 
単語3<input name="name2" type="text" value="" placeholder="{NPC苗字}"><br> 
単語4<input name="name3" type="text" value="" placeholder="{NPC名前}"><br> 
<br>
<input type="button" value="置換" onclick="changeWord()"> 
<input type="button" value="リセット" onclick="pageReload()">
</form>
<!-- 単語置換パーツ：ここまで -->
```
　  
　  
　  
　  
# 機能パーツのカスタマイズ
## (2)コピペ時ふりがなON/OFF
### 「ふりがなON」時の、ふりがな前後「()」
0.　「parts.js」の31行目付近　  
　  
　  
1.　括弧を外す場合「const kakkoFlg = false;」
```
// 変更前
function rubyOn(){
	const kakkoFlg = true; // 括弧を外したい場合「false」に
	const kakkoBefore = "("; // 前括弧
	const kakkoAfter  = ")"; // 後括弧
```
　▽　  
```
// 変更後
function rubyOn(){
	const kakkoFlg = false; // 括弧を外したい場合「false」に
	const kakkoBefore = "("; // 前括弧
	const kakkoAfter  = ")"; // 後括弧
```
　  
　  
2.　括弧の種類を変える場合「const kakkoBefore = "(";」「const kakkoAfter  = ")";」の括弧部分を書き換え　  
　  
変更例）ふりがな前後の括弧を「【】」にする
```
// 変更前
function rubyOn(){
	const kakkoFlg = true; // 括弧を外したい場合「false」に
	const kakkoBefore = "("; // 前括弧
	const kakkoAfter  = ")"; // 後括弧
```
　▽　  
```
// 変更後
function rubyOn(){
	const kakkoFlg = true; // 括弧を外したい場合「false」に
	const kakkoBefore = "【"; // 前括弧
	const kakkoAfter  = "】"; // 後括弧
```
　  