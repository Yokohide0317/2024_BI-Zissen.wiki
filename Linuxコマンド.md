# はじめに

### `Enter`でその行を実行。
- コマンドを入力後、`Enter`を押すと実行。
- つまり、改行ができない。見栄えのために改行したい場合は、`\`(バックスラッシュ)を入力する。(日本語環境では、`¥`を使用する。)

### 基本文型
- `MainCommand`_`SubCommand`_`--OptionFlag`_`引数`<br>
（`_`は半角スペース。`SubCommand`や`--OptionFlag`などは、ツールによって無い場合や、複数ある場合もある。）

# よく使うコマンド/概念

### コマンド

| コマンド | 説明 | 例1 | 例2 |
| :---: | :---: | :---: | :---: |
| ls | ファイル/ディレクトリのリストを表示 | ls | ls ./data/ |
| cd | ディレクトリを移動 | cd ./data/ | cd ../ |
| pwd | 現在の場所を表示 | pwd | - |
| mkdir | ディレクトリを作成 | mkdir dir01 | mkdir dir01/dir02 |
| mv | ファイルを移動(rename) | mv file.txt ./data/ | mv fire.txt file.txt |
| cp | ファイルをコピー | cp file.txt ./data/ | cp file1.txt file2.txt |
| rm | ファイル/ディレクトリを削除 | rm ./file1.txt | rm -r ./data |
| nano | (テキストエディタ) | nano ./file3.txt | (使い方については検索してください) |
| cat | ファイルの中身を結合/表示 | cat ./file1.txt | cat ./file1.txt ./file2.txt > ./file3.txt |
| less | ファイルの中身を少しずつ表示 | less ./file1.txt | (`q`を押して終了) |
| wget | web上からファイルをダウンロード | wget http://..... | - |

### ディレクトリ階層の指定

Linuxでは、`/`(スラッシュ)を区切りにフォルダ階層ができています。

```
mydir/
├── dir01/
│   ├── text1.txt
│   ├── dir02/
│   │   └── text2.txt
...
```

`mydir`にいる時を考えます。
| ファイル |　相対的に指定 |
| --- | --- |
| (現在いる場所) | `./` |
| dir01 | `./dir01` |
| text1.txt | `./dir01/text1.txt` |
| text2.txt | `./dir01/dir02/text2.txt` |

`dir02`に移動したい場合、
- `cd ./dir01/dir02/`
- `cd ./dir01`, `cd ./dir02`<br>
のいずれかで移動できます。(1回の実行で移動するか、2回に分けて移動するかの違い)

一つ上の階層を指定したい時は`../`。<br>
`dir02`にいる時、
| ファイル |　相対的に指定 |
| --- | --- |
| text2.txt | `./text2.txt` |
| text1.txt | `../text1.txt` |
| dir01 | `../../dir01` |


### ホームディレクトリについて
Linuxのファイルシステム上、`user01`さんに割り当てられるホームディレクトリは、`/home/user01`です。<br>
`/`はいわゆる`Cドライブ`の一番上で、PCの設定ファイルなどが含まれるので、基本的に`/home/<user名>`以下で作業します。<br><br>

`~`(チルダ)を使うと便利です。また、`cd`にて、引数を指定しなかった場合は自動的に`/home/<user名>`へ移動します。

`/home/user01/dir01/dir02/dir03`にて、`dir03`にいる場合、以下は同じ結果になります。
- `cd ../../../`
- `cd /home/user01/`
- `cd ~/`

# 注意点
### エラーについて

料理のレシピにて、
```
1. 醤油、みりん、オイスターソースを混ぜ、ソースを作ります。
2. 鍋でエビを炒めます。
3. ソースを鍋に入れます。
```
- `ERROR: 醤油がありません。`が発生した場合、ソースが作れないので3番で止まってしまいます。(早めに気づくのでOK)<br>
- `ERROR: エビがありません。`が発生した場合、3番は実行できますが、結果がおかしくなります。(最悪のパターン)

どちらにせよエラーはつきものなので、慌てず、出力される表示をよく読んで対応する必要があります。<br>
※正常→(基本的に)出力なし<br>

# 演習問題

### 1. `cd`、`pwd`、`ls`、`mkdir`を使い、以下のファイル構造を作成してください。
```
workspace/ (/home/<user名>/workspace/)
├── kokugo/
│   ├── kanji/
│   └── waka/
│
├── suugaku/
│   ├── bibun/
│   └── sekibun/
│
└── rika/
    ├── seibutu/
    │   └── seikagaku/
    └── buturi/
```

### 2. `seikagaku/`へ移動し、`pwd`で`/home/<user名>/workspace/rika/seibutu/seikagaku`が表示されることを確認してください。

### 3. `seikagaku/`から、`waka`へ一回で移動してください。(失敗した場合は`cd ~/workspace/rika/seibutu/seikagaku`で戻れます。)

### 4. `bibun`と`sekibun`を削除し、`bisekibun`を作成してください。

