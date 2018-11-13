## Installation
### 実行環境の整備
Python3の実行環境がインストールされている事を前提にする。  

#### 1. GyoiThonのGitHubリポジトリの取得
```
root@kali:~# git clone https://github.com/gyoisamurai/GyoiThon.git
```

#### 2. Python3のパッケージ管理ライブラリ「`pip3`」の取得
```
root@kali:~# apt-get install python3-pip
```

必要に応じて`apt-get update`を実行すること。  

#### 3. Python3標準外パッケージのインストール
```
root@kali:~# cd GyoiThon
root@kali:~/GyoiThon# pip3 install -r requirements.txt
```

### 設定ファイルの編集
GyoiThonの動作モードに応じて設定ファイルを編集する。  
詳細は[Usage](https://github.com/gyoisamurai/GyoiThon/wiki/Usage)を参照のこと。  