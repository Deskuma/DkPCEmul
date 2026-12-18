# Handheld Pocket Computer

## PC-E500 Series Emulator (CPU SC62015 ESR-L Emulator)

![screenshot](imgs/screenshot-main.png)

### Web ブラウザ上で動作するポケコンエミュレータです

※現在、日本語版の確認済み ROM

- PC-E500 ver.**2.2, 3.2**
- PC-E650 ver.**8.5**

のみ 正規 S3.ROM として受け入れ動作します。  
それ以外の、吸い出し S3.ROM は、カスタム ROM として受け入れ動作できると思われます。

---

### 関数電卓機能

![screenshot](imgs/screenshot-DkMath_calc.png)

PC-E500 搭載の関数電卓 CAL と同等互換な計算機を標準で組み込んであります。

実機の ROM を持っていなくとも使えます。  
※これは SC62015 CPU をエミュレートして動かしていません (Rust で実装してます)


### カスタム ROM 実行環境

![screenshot](imgs/screenshot-PCE500_megademo_BadApple-zoom.png)

🎨画像: 20-bit アドレス空間 1M-byte の容量を目一杯使ってのメガデモ！サウンドも 1-bit BEEP 音で再現の徹底ぶり！

実機 ROM を所有していなくとも ROM 自体を自作できる方は、リセットベクタに実行開始アドレスを書き、そのアドレスから SC62015 機械語を書けば PC-E500 ハードウェア・エミュレータ 部分は使えます。

LCD ドライバ 部は PC-E500 ハードウェア仕様通りのアドレスに対して制御を行えば仕様通りに動作します。

BEEP 音の発声も CI/CO が使えます。

実機では困難・不可能な ROM 差し替えをこのエミュレータ上で試せます。  
（解る人には、刺さる機能だと思います）

デバッガの表示ありません（エミュレーター・トレース・ログ出力機能はありますけど）

📺️動画: [YouTube: BadApple Custom ROM Test](https://www.youtube.com/watch?v=o97aB-4Xz2s)

---

### License

[Apache License Version 2.0](LICENSE)

---

Presented by D. and WiseWolf (deskuma)
