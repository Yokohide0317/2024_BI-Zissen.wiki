# 概要
2つの方法を解説します。
- Docker
- miniforge


# Docker
[https://docs.qiime2.org/2023.9/install/virtual/docker/](https://docs.qiime2.org/2023.9/install/virtual/docker/)

```bash:bash
# Pull
docker pull quay.io/qiime2/amplicon:2023.9

# 環境へ入る
docker run -it -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 qiime

# (optional) Jupyerlab環境で行う場合 (必要な場合、--ip 0.0.0.0 )
## http://localhost:8888 にアクセスする。
docker run -it -p 8888:8888 -v $(pwd):/data quay.io/qiime2/amplicon:2023.9 jupyter notebook --allow-root --port 8888 --no-ssl
```

# miniforge
- miniforgeのページに行き、自分の環境にあったリンクをコピー。[https://github.com/conda-forge/miniforge](https://github.com/conda-forge/miniforge)

```bash:bash

# コピーしたリンクを貼り付け。(macの場合)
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
```