# なぜ`Numeric mode unsupported in the posix collation implementation`なる警告が出るのか

結論から言うと，ロケール設定が

```sh
$ locale -a
C
C.utf8
POSIX
```

のみだったからです。

警告を直訳すると

> POSIX 照合順序の実装では数値モードがサポートされていません

です。つまり、Qtが（辞書順に並べるのではなく）自然順に並べようとしたのですが、その自然というのはロケール依存なのでどう並べていいかわかりませんよ、と言っています。

# どこから出ているのか

すずかぜでは、映像表示に

```python
cv2.imshow(...)
cv2.waitKey(...)
```

を使っています。こいつらがQtを呼び出しています。

https://github.com/Desert-sabaku/suzukaze/blob/694a6e2eb01c503ab79d30fa3ba53be1c3f44652/gesture_detection/modules/app.py#L127-L132

そんで、Linux向けのopencv-python wheelは、ウィンドウ表示をQt 5で実装しています。そのため、アプリ自身がQtを直接使っていなくても、内部的にはQtの次の機能が動きます。

```
アプリ
  └─ OpenCV HighGUI
       └─ Qt 5
            └─ ロケール／文字列照合
```

# どうするのか

真っ先に思いつくのは、ロケールを設定してしまうことです。

```sh
sudo locale-gen ja_JP.UTF-8
```

で、ロケールの生成。

```sh
sudo update-locale
```

でシステムにロケールを設定。

```sh
locale -a
```

で確認。

これで起動できます。また、あえてグローバルに設定する必要もないな、という場合には環境変数`LC_ALL`を使って

```sh
LC_ALL=ja_JP.UTF-8 uv run main.py
```

でいいです。

# 参考：ロケールとは何ぞや

詳しくは`man 5 locale`や`man 7 locale`を読みましょう。

> ロケール (Locale) は [glibc](https://www.archlinux.org/packages/?name=glibc) などのロケールに対応しているプログラムやライブラリによって使われ、テキストのレンダリング、時刻や日付、地域通貨の正しい表示、アルファベットなどの決まり事が設定されます。（[ロケール - ArchWiki](https://wiki.archlinux.jp/index.php/%E3%83%AD%E3%82%B1%E3%83%BC%E3%83%AB)）

例えば日本向けの ja_JP.UTF-8 には、次の情報が含まれます。

- 言語：日本語
- 地域：日本
- 文字コード：UTF-8
- 日付の表記：2026年9月18日 など
- 時刻の表記
- 通貨記号：¥
- 小数点や桁区切り
- 文字列の並べ替え規則
- 大文字・小文字の扱い

名前は次のような構造です。

```
  ja_JP.UTF-8
  │  │     └─ 文字コード
  │  └────── 地域
  └───────── 言語
```

代表例は以下です。


|ロケール|意味|
|---|---|
|ja_JP.UTF-8|日本語・日本|
|en_US.UTF-8|英語・アメリカ|
|en_GB.UTF-8|英語・イギリス|
|C / POSIX|最小限の標準環境|
|C.UTF-8|CロケールをUTF-8対応にしたもの|

Linuxでは以下のような環境変数を用いて、ロケールを指定します。

| 変数|           用途|
|---|--|
|   LANG|      指定がない項目の既定値|
|   LC_CTYPE   |    文字種、文字コード、大文字・小文字|
|   LC_COLLATE |    文字列の比較と並べ替え|
 |  LC_TIME     |   日付と時刻の書式|
  | LC_NUMERIC   |  小数点や桁区切り|
   |LC_MONETARY   | 通貨表記|
|   LC_MESSAGES    |メッセージの言語|
 |  LC_ALL        | 上記すべてを一時的に上書き|


