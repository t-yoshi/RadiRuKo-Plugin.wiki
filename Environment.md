##動作環境について
  以下のOSではプラグインのインストールのみで動作します。
  * **Windows**  
  * **Linux (i386, x86_64, arm)**
  * **Mac OS X (v10.6-  intel x86_64)**<br>
  
  * **Linux (armhf / LMS7.9-)**<br>
   Raspberry Pi1以降に最適化済み。 (gcc -march=armv6 -mfpu=vfp) <br>
  * **FreeBSD (i386)**<br>
   Linux用のffmpegバイナリにパスを通してあります。<br>
   ```bash
     # /etc/rc.conf に追加
       linux_enable="YES"
     
  ```
    
<br>
###動作報告あり 
  * PCサーバー<br>
    Linux i386, FreeBSD<br>
    Windows XP, Vista, 7(32,64bit)<br>
    Mac OS X (Lion)<br>

  * NAS専用機<br>
    ReadyNAS Pro PE (x86)<br>
    ReadyNAS Duo v2 (ARM)<br>
    Buffalo LS-VL, LS-XHL (ARM, 要SSHログイン化)<br>
    QNAP TS-109ii, TS-119 (ARM)<br>

  * Squeezebox Touch, SqueezePlay, SoftSqueeze<br>
  
<br><br>

###BSD等、上記以外のUnix系OSで動作させる方法
 * 当プラグインの動作にはrtmpeに対応したffmpegが必要です。<br>上級者向け。<br>
 
 インストールの確認:   
 ```bash
  $ ffmpeg -protocols
    # rtmpe の行があること。
    # librtmpではなく、ffmpegネイティブのrtmp、rtmpe実装であること。
  
  $ ln -s /usr/local/bin/ffmpeg /usr/local/bin/ffmpeg_bin 
    # 当プラグインはffmpeg_binを探します。
 ```

 FreeBSDでソースからビルドした例:
 ```bash
  OpenSSL:
    ./config; make; make install
  
  zlib:
    ./configure; make; make install
        
  ffmpeg-3:
    ./configure --extra-cflags="-I/usr/local/include" 
                --extra-ldflags="-L/usr/local/lib -static"
                --extra-libs="-lssl -lcrypto -lz" 
    make; make install    
 ```
   
 * https接続のために、LWP::Protocol::httpsモジュールかcurlコマンドが必要。 
 
 <br>
---
  
####作者の開発環境、動作確認済み
| OS         |   LMS |   Perl   | Kernel |
| ---------  |:-----:| ---------| ------ |
|Scientific5 | 7.6.2 | 5.8.8  | 2.6.18 (i686) |
|Debian8     | 7.9.0 | 5.20.2 | 3.16.0 (amd64) |
|SSODS 4.14  | 7.6.1 | 5.10.0 | 4.8.4 (i686) |
|FreeBSD10   | 7.5.4 | 5.16.3 | (amd64) |
|WindowsXP   | 7.8.0 | ------ | ----- |
|Buffalo LS-XHL | 7.9.0 | 5.14.2 | 2.6.31 |

SqueezePlay 7.8.0-r328 <br>
SqueezeBox Touch 7.8.0-r16754<br>
