# 概要
以下の2つの方法を解説します。
- Docker（環境構築はとても簡単。動作重め。）
- miniforge（環境構築は比較的難しめ。動作軽め。Pythonでの解析に繋げたい方にオススメ。）
<br>※個人的にはminiforgeを使っての構築をオススメします。

ただし、どちらもUNIX環境（`Mac OS` もしくは `Linux`）を想定しています。（M1 プロセッサーのMacを含む）<br>
Windowsを使用している方は、`WSL2`をWindows上にインストールすることで、同様のコマンドを使用できます。

<details>
<summary>Windowsを使用している方 ※ `Mac`、`Linux`を使用している方はスキップしてください。</summary>

- WSL2のインストールを行います。Windowsのバージョンに合わせて、以下を参考にインストールしてください。

| Windowsのバージョン | URL |
| :---: | --- |
| Windows10 | [https://www.kagoya.jp/howto/it-glossary/develop/wsl2_linux/](https://www.kagoya.jp/howto/it-glossary/develop/wsl2_linux/) |
| Windows11 | [https://chigusa-web.com/blog/wsl2-win11/](https://chigusa-web.com/blog/wsl2-win11/) |

</details>

# Dockerによる構築

## Dockerのインストール

※ `Docker Desktop`というものもあります。<br>公式からダウンロードするだけで、下と同様の導入ができ、簡単で使いやすいです。<br>
ただし、「従業員250人以上、または年間収益1000万ドル以上の企業」での使用は有料プランへの加入が必要です。<br>
該当しない場合、`Docker Desktop`をインストールしてください（以下の手順は不要です）。<br>（`Docker Desktop`→[https://www.docker.com/ja-jp/products/docker-desktop/](https://www.docker.com/ja-jp/products/docker-desktop/)）<br>該当する場合、以下の手順で、`Docker(Docker-ce)`をダウンロードしてください。

### WSL(Windows) or Linuxの場合
[https://kinsta.com/jp/blog/install-docker-ubuntu/](https://kinsta.com/jp/blog/install-docker-ubuntu/)

### Macの場合

※ 事前にHomebrewを導入する必要があります。<br>
もし未導入でしたら、こちらの手順に従ってください。→[https://brew.sh/ja/](https://brew.sh/ja/)

```bash:bash
brew install docker
```

## Qiime2のDockerイメージをダウンロード
この手順に従う。
[https://docs.qiime2.org/2023.9/install/virtual/docker/](https://docs.qiime2.org/2023.9/install/virtual/docker/)

```bash:bash
# Pull
docker pull quay.io/qiime2/amplicon:2023.9

# Qiimeの動作確認。20行くらいの文字が出てきたらOK。`command not found`などになったら失敗。
docker run -it -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 qiime --help

# 環境に入って作業する場合
docker run -it -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 /bin/bash

# (optional) Jupyerlab環境で行う場合 (必要な場合、--ip 0.0.0.0 )
## http://localhost:8888 にアクセスする。
docker run -it -p 8888:8888 -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 jupyter notebook --allow-root --port 8888 --no-ssl
```
※ M1 macでも同様のコマンドが使えると思います。もし失敗する場合、`docker run --platform=linux/amd64 -it -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 qiime` で行ってみてください。<br>
それでも難しい場合はご相談ください。いくつかの代替案をご提案できるかと思います。


# miniforgeによる構築
- miniforgeのページに行き、自分の環境にあったリンクをコピー。[https://github.com/conda-forge/miniforge](https://github.com/conda-forge/miniforge)

※ WSLの場合、`Windows`ではなく、`Linux`を選択してください。
※ `Architecture`はCPUの種類です。ほとんどのPCは、`x86_64`だと思ってもらって大丈夫です。<br>
　ただし、**M1 mac**は`arm64`ですが、**今回は`OS X - x86_64`を選択してください。**


```bash:bash

# コピーしたリンクを貼り付け。(URLはmacの場合)
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-MacOSX-x86_64.sh -O Miniforge3.sh

# 読みながら進める
bash Miniforge3.sh

conda init

# Qiime2のenvファイルをダウンロード
wget https://data.qiime2.org/distro/amplicon/qiime2-amplicon-2023.9-py38-linux-conda.yml

# env作成
conda env create -n qiime2-amplicon-2023.9 --file qiime2-amplicon-2023.9-py38-linux-conda.yml

# 環境に入る
conda activate qiime2-amplicon-2023.9

# Qiimeの動作確認。20行くらいの文字が出てきたらOK。`command not found`になったら失敗。
qiime --help

# (optional) Jupyerlab環境で行う場合 (必要な場合、--ip 0.0.0.0 )
## JupyterLabのインストール（初回のみ）
conda install -y -c conda-forge jupyterlab notebook

## JupyterLabの起動
jupyter lab --allow-root --port 8888 --no-ssl
```
