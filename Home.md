# CoCシナリオHTMLテンプレート_シンプル
配布元
https://jxsn-wk.booth.pm/items/4385648
　  
　  

## 既存のHTMLシナリオに機能パーツを追加する
### 文字カウント
0.必要ファイルは「parts.css」。シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
　  
　  
### コピペ時ふりがなON/OFF
0.必要ファイルは「parts.css」「parts.js」。シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
　  
　  
### ライセンス表示
0.必要ファイルは「parts.css」「parts.js」。シナリオHTMLファイルを含むフォルダに配置する。  
　  
　  
1.HTMLファイルのhead要素内でparts.cssファイルを読み込む。  
例）
```
<link rel="stylesheet" href="parts.css">
```
※上記hrefはHTMLファイルと同階層に置いた場合のファイルパス。適宜書き換え。  
　  
　  　  
2.HTMLファイルのbody要素内で任意の場所に以下を記述する。
```
<!-- ライセンス表示パーツ：ここから -->
<div class="licence"></div>
<!-- ライセンス表示パーツ：ここまで -->
```