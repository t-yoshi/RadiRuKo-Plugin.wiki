## らじるこプラグイン説明書 ##
   <br>
 
### 基本プラグインの概要
 * Squeezebox Server v7.5以降で動作します。
 * 番組情報を表示します。SqueezeBox Touchでは日本語フォント化が必須です。
 
### インストール方法
 * Webセッティング画面 -> Plugins の一番下のAdditional Repositoriesに、<br><br>  [http://t-yoshi.github.io/RadiRuKo-Plugin/repo.xml](http://t-yoshi.github.io/RadiRuKo-Plugin/repo.xml) を追加します。<br> <br>
 * 3rd Partyプラグインの欄に『らじる＆ラジコ基本プラグイン』が表示されます。
 * 必要に応じて『プレミアム用プラグイン』も同様にインストールします。<br>
    (プラグインのインストール/削除ごとにリブートが必要な場合あり)
 

### 聴き方  
  「Internet Radio」メニューから 「Radiru and radiko」。
   * ラジコ<br> プレミアム用プラグインの動作には後述する設定が必要です。<br><br>
   * らじる<br> デフォルトはNHK東京です。設定で各地域局に変更できます。<br><br>
   * コミュニティFM <br>flash配信、スマホ向けを含む全国のコミュニティ局が聴けます。<br>リモコン番号ボタンで各地域にジャンプします。<br><br>
 
### プレミアム用プラグインの設定
  * まず、以下の方法でクッキーを取得します。
    - radiko.jpにプレミアム会員としてログインします。
    - **radiko_session** というCookieの内容を探します。これは40桁の16進数です。
      * Google Chrome の場合<br>アドレスバー内の左のアイコンをクリックし「Cookieとサイトデータ」からradiko.jp→Cookie。
      * FireFox の場合<br>アドレスバー左の地球アイコンから詳細を表示、「Cookieの表示」。

  * 当プラグインの設定ページでradiko_sessionを入力します。

 | (例) |
 |------|
 | ![](http://t-yoshi.github.io/RadiRuKo-Plugin/img/ss2.png)  |

### FAQ
  * PCのradiko.jpで聴ける局があるのにメニュー表示されない。 <BR>
    → 設定でキャッシュを一度削除する。 <BR>
     <BR><BR> 
  * メニューで「エリア外」と表示される。<BR>
    → エリア判定のため、LMS起動直後はネットに接続されている必要がある。<BR> 
     <BR><BR>
  * FM++で再生がおかしい (Touch)<BR> 
    → Ogg Vorbisをサーバーデコードにする。<BR> 
      Advanced/ファイルタイプでPCMのみsox。その他を無効にする。<BR> 
<br>

### ライセンス
  GPL version 2
  
  (注) このソフトウェアは個人作成によるものです。 <br>
  記載の会社名、サービス名は、一般に各社の商標または登録商標です。
  