前提条件
OSがWindowso10又は、Windows11である
PowerShellを利用できる
[このリポジトリ](https://github.com/KatLab-MiyazakiUniv/etrobocon2022-camera-system)をCloneしている
Python3.8のインストール
Python3.8の存在確認
PowerShellで以下のコマンドを実行し、正常にバージョンが表示された場合は、この章は読み飛ばしてください。

py -3.8 --version
以下、正常にバージョンが表示される場合の例。

> py -3.8 --version
Python 3.8.10
以下、正常にバージョンが表示されない場合の例。

> py -3.8 --version
Python 3.8 not found!
Installed Pythons found by C:\WINDOWS\py.exe Launcher for Windows
-3.6-64 *

Requested Python version (3.8) not installed, use -0 for available pythons
Python3.8のインストール
[Python3.8の配布ページ](https://www.python.org/downloads/release/python-384/) から、Windows向けインストーラ(Windows x86-64 executable installer)をダウンロードしてください。

ダウンロード後、インストーラを実行しPython3.8をインストールしてください。

Update 2022-07-12
[Microsoft Store](https://www.microsoft.com/store/productId/9MSSZTT1N39L) からもダウンロードできるようです。

インストールが完了した後、PowerShellから以下のコマンドを実行しPython 3.8.??のように、バージョンが表示されればインストールは成功です。

py -3.8 --version
Note
py(もしくはpy.exe)コマンドは、Windows向けの公式Pythonランチャーです。
このPythonランチャーのおかげで、PCに複数のバージョンのPythonがインストールされている場合でも、実行時にバージョンを指定することができます。
参考資料：[Pythonの実行方法: Python環境構築ガイド - python.jp](https://www.python.jp/install/windows/py_launcher.html#mzDjw)

Poetryのインストール
PowerShellを開き、以下のコマンドを実行してください。

(Invoke-WebRequest -Uri https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py -UseBasicParsing).Content | py -3.8 -
インストール完了後、一旦PowerShellを閉じてください。
その後、新たに開いたPowerShellから以下のコマンドを実行し、バージョンが正常に表示されたらPoetryのインストールは完了です。

poetry --version
以下、実行例。

> poetry --version
Poetry version 1.1.13
参考資料：[Introduction | Documentation | Poetry - Python dependency management and packaging made easy](https://python-poetry.org/docs/)

Make for Windowsのインストール
Note
この章は、 [Windows10環境でmakeコマンドを使用する方法【ハマリ回避】 - Qiita](https://qiita.com/BARANCE_TW/items/c7ffdb311df84d47bddd) を参考にしています。

1. Make for Windowsのダウンロード
[Make for Windowsの配布ページ](http://gnuwin32.sourceforge.net/packages/make.htm) からセットアップ用プログラムをダウンロードしてください(Complete package, except sourcesを選択)。

make-for-windows

2. セットアップ用プログラムの実行
Warning
適当にNextを押さず、以下の説明の通りにインストールを行ってください。

2.1 インストール先をCドライブ直下にする
セットアップ用プログラムを実行し、インストール先を選択する画面まで進んでください。
以下のようなインストール先を選択する画面が表示されたら、インストール先をC:\GnuWin32に設定してください。 image

その後の画面は、デフォルトの設定のままインストールを進めて問題ありません。

Note
インストール先をCドライブ直下にしなかった場合(Program Filesフォルダ等を想定)、makeコマンドのパスにスペースが入ってうまく動かないそうです。
参考資料：[Windows10環境でmakeコマンドを使用する方法【ハマリ回避】 - Qiita](https://qiita.com/BARANCE_TW/items/c7ffdb311df84d47bddd#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E5%85%88%E3%82%92c%E3%83%89%E3%83%A9%E3%82%A4%E3%83%96%E7%9B%B4%E4%B8%8B%E3%81%AB%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)

2.2 パスの設定
本ページの方法に従って、Cドライブ直下にMake for Windowsをインストールした場合、C:\GnuWin32\binをパスに追加してください。
別の場所にインストールした場合は、適宜読み替えてください。 sys-env-path

参考資料：[【Windows 11対応】Path環境変数を設定／編集して、独自のコマンドを実行可能にする：Tech TIPS - ＠IT](https://atmarkit.itmedia.co.jp/ait/articles/1805/11/news035.html)

Pythonの仮想環境のセットアップ
PowerShellでプロジェクトルート(etrobocon2022-camera-system)を開き、次の手順に従ってカメラシステム専用のPython環境を作成します。

Note
WSLでプロジェクトルートを開いている場合は、powershell.exeコマンドを実行することでプロジェクトルートをPowerShellで開くことができます。

1. Virtualenvのセットアップ
カメラシステム専用のPython環境をVirutualenvを用いて作成します。
以下のコマンドをプロジェクトルートで実行すると、仮想環境を作成することができます。

py -3.8 -m venv .venv
プロジェクトルートに.venvというフォルダが新たに作成されたら、成功です。

Note
Windowsのエクスプローラから.venvというフォルダが見えない場合は、隠しファイルを非表示にする設定になっている可能性があります。
その場合は、隠しファイルを表示する設定に変更することを推奨します。
参考資料: [隠しファイルを表示する Microsoftサポート](https://support.microsoft.com/ja-jp/windows/%E9%9A%A0%E3%81%97%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%99%E3%82%8B-0320fe58-0117-fd59-6851-9b7f9840fdb2)

2. Pythonパッケージのインストール
Poetryを用いてカメラシステムに必要なパッケージをインストールします。
PowerShellでプロジェクトルートを開き、以下のコマンドを実行することでインストールを行うことができます。

poetry install
3. 実行（動作確認）
PowerShellでプロジェクトルートを開き、以下のコマンドを正常に実行できたら環境構築は成功です。

make test
以下、実行例。

> make test
poetry run python -m unittest
.....
----------------------------------------------------------------------
Ran 5 tests in 0.001s

OK