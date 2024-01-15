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
* スイッチキャップ　6個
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
こちらからファームウェア（UF2ファイル）をダウンロードします。
[Download](https://github.com/favorscreation/CYBORG-PICO-BUILD/releases/download/v1/cyborg_pico.ino.uf2)  
RP2040のBOOTボタンを押しながらPCとケーブルで接続します。  
RPI-RP2というドライブが接続されますので、そこへUF2ファイルをドラッグアンドドロップします。  
正しく書き込まれるとLEDが点灯しますので、確認後切断します。  

<img src="https://raw.githubusercontent.com/favorscreation/CYBORG-PICO-BUILD/main/Images/IMG_6019_result.jpg" width="500px">  

### ５．スイッチソケットのはんだ付け
