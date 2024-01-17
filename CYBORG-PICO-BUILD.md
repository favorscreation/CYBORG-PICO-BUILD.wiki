# CYBORG PICO ビルドガイドへようこそ！
完成までガイドさせていただきますので、よろしくお願いします！  
  
### # ０．必要な道具
* PC
* type-Cケーブル
* ハンダゴテ
* ハンダ
* 2mm六角レンチ　又は　ペンチ　


### １．部品を確認する
まず、お手元にあるキットの内容物を確認してください。欠品がある場合は販売サイトからお問い合わせください。  
※部品の仕入れ状況によっては、部品の色や形状が異なる場合がございます。
* RP2040 ZERO　1個
* 基板　3枚
* M3 18mm ネジ　4個
* M3 ナット　4個
* 3.5mm スペーサー　4個
* 5mm スペーサー　4個
* ロータリエンコーダ　1個
* ノブ　1個
* LEDテープ　1個
* メカニカルスイッチ　6個
* キーキャップ　6個
* スイッチソケット　6個
* ゴム足　4個

### ２．RP2040 ZEROをはんだ付けする
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6014_result.jpg" width="500px">  

画像のように、ICが表になるよう基板上に置き、全てのIO端子をはんだ付けします。  
基板の表裏、ICの表裏に注意してください。一度はんだ付けをすると取り外すことが難しくなります。  
510Ω抵抗（RGBLEDのプルアップ抵抗）のプリントがありますが、今回は使用しません。

### ３．LEDテープをはんだ付けする
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6018_result.jpg" width="500px">  

画像のようにLEDテープを貼り付けはんだ付けします。  
LEDテープには向きがありますので注意してください。  
５V同士、GND同士が接する向きで貼り付けてください。


### ４．ファームウェアの書き込み
右のリンクからファームウェア（UF2ファイル）をダウンロードします。
[Download](https://github.com/favorscreation/CYBORG-PICO-BUILD/raw/main/uf2/cyborg_pico_B.uf2)  
> エンコーダの型番によって動作が反転する場合がありますので、その場合は[こちら](https://github.com/favorscreation/CYBORG-PICO-BUILD/raw/main/uf2/cyborg_pico_A.uf2)のUF2ファイルを使用してください。

RP2040のBOOTボタンを押しながらPCとケーブルで接続します。  
RPI-RP2というドライブが接続されますので、そこへUF2ファイルをドラッグアンドドロップします。  
正しく書き込まれるとLEDが点灯しますので、確認後切断します。  

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6019_result.jpg" width="500px">  

### ５．スイッチソケットのはんだ付け
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6020_result.jpg" width="500px">  

スイッチソケットをはんだ付けします。  
ハンダゴテを2秒当て温め、はんだを流し込むようにはんだ付けするとキレイにはんだ付けすることができます。

### ６．ロータリエンコーダの取り付け
トッププレート（穴の空いた基板）、3.5mmスペーサー、メイン基板（ICをはんだ付けした基板）、ネジ、ナット、で仮組みをします。
トッププレートにエンコーダを取り付け、ネジ締めします。（エンコーダのピンを水辺に曲げておくとはんだ付けしやすいです）  
基板のパターンとエンコーダの足を合わせてはんだ付けします。

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6120.jpg" width="500px">  
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6121.jpg" width="500px">  

### ７．ボトムプレートの取り付け  
６で仮組みしたネジ、ナットを取り外し、本組みをします。  
下から順にネジ、ボトムプレート、5mmスペーサー、メイン基板、3mmスペーサー、トッププレート、ナットとなるように組み立てます。  
この段階では緩くネジを締めてください。  

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6122.jpg" width="500px">  

### ８．スイッチの取り付け 
全てのスイッチがソケットにハマったら４隅のネジをしっかり締めてください。

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6123.jpeg" width="500px"> 

### ９．完成
キーキャップ、ノブ、ゴム足を取り付けて完成です。  

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6124.jpeg" width="500px"> 
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6126.jpeg" width="500px">   

キーのアサインは
[CyborgRemapper](https://favorscreation.github.io/kb-setup/)
から変更することができます。

以上で完成です！

操作方法や設定方法は以下の画像をご参照ください。
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/Manual1.png" width="1000px"> 
<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/Manual2.png" width="1000px"> 