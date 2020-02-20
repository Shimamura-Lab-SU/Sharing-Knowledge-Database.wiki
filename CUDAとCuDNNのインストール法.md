# How to install CUDA & CuDNN

#### PythonでGPUを使用する場合のみ以下の作業を行ってください！

PythonでNvidia社製GPUを使用したい場合，並列化による高速演算ができる**CUDA**ライブラリが必須となります．
さらに，深層学習を実装したい場合，畳み込み演算を並列化できる**CuDNN**ライブラリが必須となります．

ここでは，**CUDA** と **CuDNN** のインストール法を説明します．  
<!--This repository explains how to install **CUDA** & **CuDNN** . --> 

  This is for **Sharing Knowledge in [Shimamura Laboratory](http://www.sie.ics.saitama-u.ac.jp)**.

# What's CUDA & CuDNN ?

- ### CUDA : 
   NVIDIAが開発・提供している，GPU向けの計算ライブラリ．**深層学習**を計算させる上で必須．  
   <!--Parallel computing platform for GPU created by NVIDIA. This is essential to calculate **Deep Learning** .-->

- ### CuDNN:
   NVIDIAが開発・提供している，GPU向けの**畳み込み演算**用ライブラリ．畳み込みレイヤーの計算を高速にできる．  
   <!--**Convolution operator** library for GPU created by NVIDIA. This can operate an convolution layer fast.-->

# Installation Step

## Step. 0 :  Visual Studio ビルドツールのインストール

はじめに， Visual Studio ビルドツールをインストールします．  インストールの詳細は下のページを参考にしてください．

東京大学 金子邦彦研究室 ：MSVC ビルドツール 2019 （Build Tools for Visual Studio 2019） のインストール
https://www.kkaneko.jp/tools/win/cuda10.html

## Step. 1 :  グラフィックドライバーの更新

次に，グラフィックドライバーを更新してください．ドライバーは[ここから](https://www.nvidia.co.jp/Download/index.aspx?lang=jp)ダウンロードできます． <!--Upgrade Graphic Driver. You can find [Here](https://www.nvidia.co.jp/Download/index.aspx?lang=jp).  -->

  <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/nvidia.png" width="550px">

## Step. 2 :  Download CUDA & CuDNN

次に，DNNフレームワークに適したCUDA・CuDNNバージョンを確認してください．
<!--You MUST check appropriate CUDA & CuDNN version for your DNN framework. **Latest version is not always Best !!**-->

  ### **[Pytorch]**
  
  1. [公式ページから](https://pytorch.org/get-started/locally/)使用するPytorchのバージョンを調べてください．  
  （2019.2.20時点では Pytorch 1.4 が最新．）  
   <!--Check Pytorch version that you use from [Official Page](https://pytorch.org/get-started/locally/).-->
  <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/pytorch.png" width="750px">

  2. 公式ページから，使用するPytorchバージョンに適したCUDAバージョンを確認してください．  
  （2019.2.20時点では CUDA 10.1 が対応バージョン．）  

  3. 調べたCUDAバージョンを[NVIDIAのページ](https://developer.nvidia.com/cuda-toolkit-archive)からダウンロードしてください．  

  4. [ここから](https://developer.nvidia.com/rdp/cudnn-archive)自身のCUDAバージョンに対応する最新のCuDNNをダウンロードしてください．Nvidiaの会員登録が必要です．  
  （2019.2.20時点では CuDNN 7.6.5 for CUDA 10.1 が対応バージョン．）  

  5. ダウンロードしたCUDAをインストールしてください．

  6. Step. 3 に進んでください．

  ### **[NNabla]**
  
  1. [リリースノートから](https://github.com/sony/nnabla/releases)使用するNNablaのバージョンを調べてください．
   <!--Check NNabla version that you use from [Release Note](https://github.com/sony/nnabla/releases).-->

  2. リリースノートから，使用するNNablaバージョンに適したCUDA・CuDNNバージョンを確認してください．  
  （2019.2.20時点では CUDA 10.1 および CuDNN 7.6.5 が対応バージョン．）  
  <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/nnabla.png" width="750px">

  3. CUDAを[NVIDIAのページ](https://developer.nvidia.com/cuda-toolkit-archive)からダウンロードしてください．  

  4. また，CuDNNを[ここから](https://developer.nvidia.com/rdp/cudnn-archive)ダウンロードしてください．

  5. まずはCUDA をインストールしてください．

  6. Step. 3 に進んでください．

## Step. 3 :  Install CuDNN

最後に CuDNN をインストールします．

  1. Step. 2でダウンロードしたCuDNNのzipファイルを適当なフォルダに解凍します．

  2. 解凍したフォルダ内に以下の3つのフォルダを確認できます．
     ```
     bin
     include
     lib
     ```

  3. CUDAのインストールフォルダを開きます．通常であれば，以下のディレクトリにあります．  
     `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA`

  4. `CuDNN_v.***`という名前のフォルダを作ります(***はCuDNNのバージョン)．  

     <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/cudnn_folder.png" width="550px">  

     CuDNNのバージョンは，一度インストールすると確認するのが非常に面倒ですが，こういうフォルダを作成することで，
     ### **CuDNNのバージョンは，このフォルダ名(CuDNN_v.＊＊＊)からいつでも確認できます！**

  5. `CuDNN_v.***`フォルダの中に，解凍した３つのフォルダ`bin`，`include`，`lib`をコピーして貼り付けます．
     ```
     bin
     include
     lib
     ```

  4. CUDAのインストールフォルダに戻り，`CUDA/v***`のフォルダ(***はCUDAのバージョン)を開き，CuDNNのzipファイルから解凍した３つのフォルダ`bin`，`include`，`lib`をコピーして貼り付けます． 
 
     <img src="https://github.com/Shimamura-Lab-SU/Sharing-Knowledge-Database/blob/master/nvidia_folder.png" width="550px">

  5. 上書き保存に関する注意が出ますが，「はい」をクリックしてインストールします．