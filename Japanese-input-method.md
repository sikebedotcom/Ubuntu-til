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

```

Settingsを開き、SystemにあるRegion & Language
System
Manage Installed Languages
読み込みのウインドウがあるがすぐに消える。
Language Supportのウインドウが出てくる。
Install / Remove Languages...をクリック
Installed Languagesのウインドウで、Japaneseにチェックを入れるApply


Fcitx Configuration
Only Show Current Languageのチェックを外す
Japaneseのセクションにあるを選択

画面右上のAと書いてあるところ
日本語にする

## Reference
https://notekunst.hatenablog.com/entry/fcitx-mozc
https://touch-sp.hatenablog.com/entry/2024/01/18/210425
