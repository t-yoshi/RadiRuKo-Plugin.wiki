##動作環境について
  * **Windows**  
  * **Linux (i386, x86_64, ARM)**
  * **Mac OS X (v10.6-  intel x86_64)**<br>
   プラグインのインストールのみで動作します。<br>
  * **FreeBSD (i386)**<br>
   コンパイル済のffmpegが含まれています。<br>
   Linuxエミュレーション(linux.ko)で動作します。
   ```bash
     # /etc/rc.conf に追加
       linux_enable="YES"
     
  ```
   ヒント: 64bitの場合はcurlをインストールし、<br>
   i386-freebsd/ffmpeg_binを/usr/local/binに放り込んで下さい。 

  * **Linux (powerpc, sparc)**<br>
    コンパイル済のffmpegが含まれています。<br>
    ただし、動作確認はしていません。  
  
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

####BSD等、上記以外のUnix系OSで動作させる方法
 当プラグインの動作にはrtmpeに対応したffmpegが必要です。<br>
 上級者向け。<br>
  * v3.0からlibrtmpは使わず、ffmpegネイティブのrtmp、rtmpe実装に変更しました。
 
 インストールの確認:   
 ```bash
  $ ffmpeg -protocols
    # rtmpe の行があること。
 ```

 FreeBSDでソースからビルドした例:
 ```bash
  OpenSSL:
    ./config; make; make install
  
  zlib:
    ./configure; make; make install
        
  ffmpeg-1.1:
    ./configure --extra-cflags="-I/usr/local/include" 
                --extra-ldflags="-L/usr/local/lib -static"
                --extra-libs="-lssl -lcrypto -lz" 
    make; make install    
 ```
   
   
####動作時に作成されるファイル
  * (SBSキャッシュフォルダ)/_cacheAuthKey.png

---
  
####作者の開発環境、動作確認済み
  LMS 7.8 - Squeezebox Touch - WM8741 DAC  
    
  Windows XP  
  Debian linux wheezy (i386)  
  CentOS 6 (i386, x86_64)  
  FreeBSD 8.2 (i386)  
  Buffalo LinkStation ARM-Linux 1.2GHz 256MB  
