## 動作環境について
  以下のOSではプラグインのインストールのみで動作します。
  * **Windows (Vista以降)**  
  * **Linux (i386, x86_64, arm, armhf, aarch64)**
  * **Mac OS X (v10.6-  intel x86_64)**<br>    
<br>

### 動作報告あり
  * PCサーバー<br>
    Linux i386, FreeBSD<br>
    Windows 10<br>
    Mac OS X (Lion)<br>

  * NAS専用機<br>
    ReadyNAS Pro PE (x86)<br>
    ReadyNAS Duo v2 (ARM)<br>
    Buffalo LS-VL, LS-XHL (ARM, 要SSHログイン化)<br>
    QNAP TS-109ii, TS-119 (ARM)<br>

  * Squeezebox Touch, SqueezePlay, SoftSqueeze<br>
  
<br><br>

### BSD等、上記以外のUnix系OSで動作させる方法
 * ffmpegをインストールします。
 * https接続のために、PerlのLWP::Protocol::httpsモジュールかcurlコマンドをインストールします。 
 
 <br>

  
#### 作者の開発環境、動作確認済み
| OS        | CPU |   LMS |   Perl   |
| --------- | ----- |:-----:| ---------|
|Debian10   | x86_64  | 8.1.1 | 5.28.1 |
|RHEL8      | x86_64  | 8.1.1 | 5.26.3 |
|Windows 10 | 64bit | 7.9.4 | 5.14.1 |

SqueezePlay 7.8.0-r328 <br>
SqueezeBox Touch 7.8.0-r16754<br>
