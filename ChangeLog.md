### バージョン履歴
<br>

#### v7.0-19/10/05  
  * ffmpegの更新(v4.2.1)
  * プレミアムへのログイン
  * radiko新認証の対応
  * 聞き逃し: 語学講座
  * v7.0.1 タイムアウト時間の修正
  * v7.0.2 LMSv8への対応
  * v7.0.3 FMPP 修正: サンプルレートが正しくない
  * v7.0.3 らじるオンデマンド: api更新に対応
<br> 

---
#### v6.1-18/09/18  
  * ffmpegの更新(v4.0.2)
  * 実験用プラグインの追加

#### v6.0-17/11/11  
  * macOSでの互換性改善
  * 実験用プラグインの追加

#### v5.2-17/09/05 (基本) 
  * らじるの仕様変更
  * Rakuten.FMの削除

#### v5.1-16/11/01 (基本、プレミアム、楽天) 
  * arm(hard-float)向けffmpegバイナリの追加。
  * powerpc、sparc向けffmpegバイナリの削除。
  * SqueezeboxServer v7.5での動作改善。
  * らじる番組情報の仕様変更 (v5.1.2)

#### v5.0-16/09/15 (基本、プレミアム、楽天) 
  * らじる各地域の対応、hls/rtmpe切り替え。  
  * ffmpegの更新 (v2.8 -> v3.1.3)
  * Rakuten.FM (実験版)
  
#### v4.2.0-15/12/24 (基本) 
  * ffmpegの更新 (v1.1 -> v2.8)
 
#### v4.1.0-15/09/01 (基本) 
  * らじるWMA廃止につき、RTMPE/AACに再変更。
 
#### v4.0.2-15/04/01 (基本/プレミアム) 
  * 放送局リストURL変更 
 
#### v4.0.1-14/09/15 (基本)
  * w-radiko -> f-radiko
  * 配布元変更: ~~ttp://radiruko.coresv.net~~ &nbsp;  http://t-yoshi.github.io/RadiRuKo-Plugin

#### v4.0-14/05/01 (基本/プレミアム)
  * radikoプレミアム対応
  * らじる各地域対応

#### v3.0-13/07/14
  * JCBAサイマルの安定化
  * librtmpを使わず、ffmpegのrtmp、rtmpe実装へ変更
 
#### v2.2-12/10/25 
  * ラジコのURL変更に対応。
  * flash配信の「らじる」が不安定なのでWMAに変更。

#### v2.1-12/09/02 
  * 修正: 番組情報が更新されない問題。
  * RTSP(ラヂオつくば、エフエムさがみ)対応。
  * コミュニティFM全局の動作確認。

#### v2.0-12/07/15 
  * Pythonのインストールが不要になった。
  * Mac OS X (v10.6-, Intel x86_64) のサポート。
  * fukkou.radiko.jp対応の削除。

#### v1.3-12/02/26 
  * プラグインに含まれるffmpegをffmpeg_binにリネームし、優先して使うようにした。 
    　→ Linuxでlibrtmpをサポートしないffmpegがシステムにインストールされ、うまく動作しないことが多いため。
  * FreeBSD(i386)で動作確認。Linuxエミュレートで同封のffmpegが動作。
  * Linux(PowerPC,Sparc)用ffmpegバイナリ同封。要kernel-2.6。ただし動作未確認。

 
#### v1.2-12/01/15 
  * メニュー定義ファイル、"OPML_Cache/JP[エリア番号].opml"を初回起動時に作成するようにした。
  * rtmp実装が他のプラグインとダブった為、librtmp://に変更した。  
   
 
#### v1.1-11/11/06 
  * HTTP Live Streaming(FM世田谷)対応。
  * 64bit-Linuxで動作確認。  
  * swfextractをpythonスクリプト化。
  * Linux版に含まれるffmpegを軽量化。              
 
 
#### v1.0-11/10/19 
  * メニュー表示、simulradio統合。
  * Windowsの追加インストールを不要に。
  * Linux版に含まれるffmpegを軽量化。
  * fukkou.radiko.jp対応。  
  * 修正: 一部Linuxでらじるが聴けない問題。WHSでffmpegが異常終了する問題。
 
 
#### v0.2-11/10/11 
  * 番組情報を表示。
  * インストールの簡略化。
 
#### v0.1-11/09/26 
  * 人柱版リリース 