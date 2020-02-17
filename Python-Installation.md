# Pythonのインストール法

ここでは Python 関連モジュール管理ソフト **Anaconda** のインストール法から環境構築，Pythonのインストール法について説明します．

This is for **Sharing Knowledge in [Shimamura Laboratory](http://www.sie.ics.saitama-u.ac.jp)**.

# インストール手順

以下の手順に従って，インストールと環境構築を行ってください．

   1. Anaconda のインストール

   2. Anaconda による仮想環境の構築

   3. PyCharm のインストール

   ここでは**pipインストールは推奨しません．**

## 1.  Anaconda のインストール

Anaconda とは，Pythonを含む様々な言語の開発環境を統合的に管理するためのツールです．
まずは Anaconda をインストールしましょう．

  1. 以下のページから Anaconda のインストールファイルをダウンロードする．  
[https://www.anaconda.com/distribution/#download-section](https://www.anaconda.com/distribution/#download-section).  
 
  <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/download_anaconda.png" width="500px">
  
  2. ファイルを実行する．`Next`を連打．**Pythonも自動でインストールされます．**

## 2.  Anaconda による仮想環境の構築

Python には様々なモジュール(C言語でいうライブラリ)がフリーで提供されています．
必要なモジュールを自分のPCにインストールし，自分だけの開発環境を構築しましょう．

Pythonのモジュールには，公式が提供する信頼性の高いものから個人が開発した信頼性の低いものまで様々あります．
このため，たまに**モジュール同士の相性が悪く，動作しない**場合や，同じモジュールでも**バージョン間で互換性のない**場合があります．
ですので，開発物によって異なる環境を構築したい状況があります．
ここでは，開発環境を複数用意するために便利な**仮想環境**を構築しましょう．

  1. Anaconda Prompt を実行する．Windowsの検索窓で「Anaconda」と入力し，`Anaconda Prompt` をクリックして実行する．

  2. インストールされたモジュールを確認する．以下のコマンドを入力して実行する．   

  ```
  $ conda list 
  ```
  
  3. リスト内から Python 3.7.X がインストールされていることを確認する．

  ```
  python                    3.7.4                h5263a28_0 
  ```

  4. 仮想環境を作成する．以下のコマンドを実行する．(環境名)は任意に決定する．

   ```
   $ conda create -n 環境名
   ```

  5. 
  
## 2.  PyCharm Installation

  1.  Donload **Community version of Pycharm** from [https://www.jetbrains.com/pycharm/download/#section=windows](https://www.jetbrains.com/pycharm/download/#section=windows). 
  
  2. Execute it and click `Next`.
  
## 3.  PyCharm Setting

   The following is almost the same as [here](https://akiyoko.hatenablog.jp/entry/2017/03/10/082912).

### 1. Memory Release Indicator
 To enable to release memory usage, show memory indicator.  
From `[File]` > `[Settings]` > `[Appearance & Behavior]` > `[Appearance]` , turn on `Show memory indicator`.    
<img src="https://cdn-ak.f.st-hatena.com/images/fotolife/a/akiyoko/20170310/20170310003158.png" width="700px">  
@akiyoko blog : PyCharm のオレオレ最強設定

Then you can **release memory by clicking memory indicator** on the lower right corner like this.  
<img src="https://cdn-ak.f.st-hatena.com/images/fotolife/a/akiyoko/20170310/20170310003752.png" width="300px">  
@akiyoko blog : PyCharm のオレオレ最強設定

#### 2. Heap Memory Allocation

From `[Help]` > `[Edit Custom VM Options]`, 
you can open `pycharm64` file.

From 
```
# custom PyCharm VM options

-Xms128m
-Xmx750m
-XX:ReservedCodeCacheSize=240m
-XX:+UseCompressedOops
```
you can increase the upper-bound of memory usage by 
```
# custom PyCharm VM options

-Xms2000m
-Xmx4000m
-XX:ReservedCodeCacheSize=240m
-XX:+UseCompressedOops
```
 > Of cause, memory limit is as you like, but must be set to match your PC environment!

## 4.  Python Module Installation

The following modules are my recommendations to install.
Basically, you can install & update them by command prompt. Please command 
```
pip install (***module name***) --upgrade 
```

### [Fundamentals]

Firstly, **Please update `pip`** in command prompt by the following command :
  ```
  pip install pip --upgrade
  ```
- **numpy**  
  many usable calculation functions
- **scipy**  
  file loader, writer, signal processing tools
- **scikit-learn**  
  powerful machine learning tools
- **matplotlib**  
  graph tools
- **numba**  
   for @jit compile


### [Audio]

- **soundfile**  
  wav IO tools

- **pyaudio**  
  real-time audio processor

### [Image]
- **Pillow**  
  image IO tools