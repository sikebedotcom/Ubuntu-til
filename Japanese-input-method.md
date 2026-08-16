# Ubuntu Desktopで日本語を入力できるようにするには（WIP）

UbuntuをGUI付きで英語でインストールしたら日本語の入力ができなくてハマったのでメモ。
Just a quick note, as I got stuck trying to type in Japanese after installing Ubuntu in English with the GUI.

## 環境

Ubuntu 26.04 LTS
日本語JIS配列のキーボード（ThinkPadに最初から付いてるまま）

## 手順

1. 日本語入力に必要なパッケージをインストールする
Install the required packages

```
sudo apt install fcitx5 fcitx5-mozc fcitx5-configtool
```

Settingsを開き、SystemにあるRegion & Language
System
Manage Installed Languages
読み込みのウインドウがあるがすぐに消える。
Language Supportのウインドウが出てくる。
Install / Remove Languages...をクリック
Installed Languagesのウインドウで、Japaneseにチェックを入れるApply

表示言語まで日本語にする必要はありません。
no need to set the display language to Japanese
Ubuntuの言語は英語のまま日本語入力をできるようにできます。
You can configure the Japanese input method without changing the display language in Ubuntu to Japanese.
言語設定を日本語にするとホームディレクトリも日本語になるなどの問題が発生することがあります。
Setting the language to Japanese may cause issues such as the home directory also being changed to Japanese.

https://www.offset.co.jp/column/lp-0001/
https://www.kkaneko.jp/tools/server/ubuntu_langsupport.html

Fcitx Configuration
Only Show Current Languageのチェックを外す
Japaneseのセクションにあるを選択

画面右上のAと書いてあるところ
日本語にする

## Reference
https://notekunst.hatenablog.com/entry/fcitx-mozc
https://touch-sp.hatenablog.com/entry/2024/01/18/210425
https://www.offset.co.jp/column/lp-0001/
https://www.kkaneko.jp/tools/server/ubuntu_langsupport.html
