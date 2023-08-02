## Pythonのインストール
[Pythonダウンロードリンク](https://pythonlinks.python.jp/ja/index.html)からインストールする。  
手順は、[ここ](https://www.python.jp/install/windows/install.html)を参照。
[下の方に](https://www.python.jp/install/windows/install.html#3qQRhq)記述してあるPowerShellの環境設定も忘れずに行ってください。  
今回は環境をそろえるために3.10.9をインストールしてください。  

以下のコマンドで、Pythonが入ったか確認。  
※インストール時にPowerShellを開いていたら開きなおしてください
```
> py --version
Python 3.10.9
```
## Poetryのインストール
以下のコマンドでPoetryをインストールする。
```
> (Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```
以下を実行して環境変数の更新を行う。  
※先頭の`$`も必要です。
**※パスは、上記のpoetryのインストール完了時に表示されるので、そちらを信用してください**
```
> $env:Path += ";$HOME\.poetry\bin"
```
以下で入っているかの確認。
```
> poetry --version
Poetry (version 1.5.1)
```
## Gitのインストール
[ここ](https://git-scm.com/download/win)からGitをインストールする。

Setupでのオプションは、以下以外はdefaultでOK。詳しくは[ここ](https://sukkiri.jp/technologies/devtools/git/git_win.html)を参照。  
以下では、多人数で使用する場合の設定ができるので、`Checkout as-is, commit Unix line endings`を選択。  
![image](https://github.com/KatLab-MiyazakiUniv/etrobocon2023-camera-system/assets/96767490/9d57bbe8-3eb1-4bdf-85be-a6824042eac1)
以下では、PowerShellを使うので`use Windows' default console window`を選択。  
※画像と違うので注意  
![image](https://github.com/KatLab-MiyazakiUniv/etrobocon2023-camera-system/assets/96767490/7df77a3b-d371-439b-8acb-26ad34318624)

以下で環境変数の更新を行う。 
※先頭の`$`も必要です。   
```
> $env:Path += ";C:\Program Files\Git\bin"
```
## etrobocon2023-camera-systemをクローンする
以下を実行。
```
> git clone https://github.com/KatLab-MiyazakiUniv/etrobocon2023-camera-system.git
```

## Poetryで環境を構築する
以下のコマンドで、設定されている環境にそろえる。
```
> cd .\etrobocon2023-camera-system\
> poetry install
```