# CoCシナリオHTMLテンプレート_シンプル
配布元  
https://jxsn-wk.booth.pm/items/4385648
　  
　  

## 既存のHTMLシナリオに機能パーツを追加する
### 文字カウント
0.　必要ファイルは「parts.css」「parts.js」。  
シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」「parts.js」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
<script src="./assets/js/parts.js"></script>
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
　  
　  
　  
　  
### コピペ時ふりがなON/OFF
0.　必要ファイルは「parts.css」「parts.js」。  
シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.　HTMLファイルのhead要素内で「parts.css」「parts.js」ファイルを読み込む。  
```
<link rel="stylesheet" href="parts.css">
<script src="./assets/js/parts.js"></script>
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
　  
　  
　  
　  
### ライセンス表示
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