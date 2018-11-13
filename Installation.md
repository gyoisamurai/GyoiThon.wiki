## Installation
### 実行環境の整備
Python3の実行環境がインストールされている事を前提にする。  

#### Step.0 git clone GyoiThon's repository.
GyoiThonリポジトリの取得。  

```
root@kali:~# git clone https://github.com/gyoisamurai/GyoiThon.git
```

#### Step.1 Get python3-pip
Python3のpipパッケージの取得。  

```
root@kali:~# apt-get install python3-pip
```

#### Step.2 install required packages.
GyoiThonの動作に必要となるPython標準外パッケージのインストール。  

```
root@kali:~# cd GyoiThon
root@kali:~/GyoiThon# pip3 install -r requirements.txt
```

### 設定ファイルの編集
[Usage](https://github.com/gyoisamurai/GyoiThon/wiki/Usage)を参照のこと。  