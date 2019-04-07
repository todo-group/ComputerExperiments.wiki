# LaTeXとgnuplotのインストールに関する情報

## LaTeX

### 教育用計算機システム(ECCS)

  LaTeX (TeX Live 2015)があらかじめインストールされている

### Windows

* LaTeX (TeX Live)のインストール

  1. https://www.tug.org/texlive/acquire-netinstall.html に行く
  2. その3行目にある install-tl-windows.exe (15MB)をダウンロードして開く
  3. 指示にしたがってインストールを進める

## macOS

* LaTeX (TeX Live)のインストール

  1. https://texwiki.texjp.org/?TeX%20Live%2FMac にしたがってインストール

* TeXShopで日本語の文書をコンパイルするには、初回に以下の設定が必要

  1. 「TexShop」メニュー > 「環境設定」を開く
  2. 左下の「設定プロファイル」プルダウンから「pTeX (ptex2pdf)」を選んだ後、「OK」
  3. TeXShopを終了し、再度開く

* macOSでキーボードからバックスラッシュ「\」が入力できないときは、option + ¥ を使えばよい

***

## gnuplot

### 教育用計算機システム(ECCS)

  gnuplot (5.0.6)があらかじめインストールされている

## Windows

* gnuplot (wgnuplot)のインストール

  1. https://sourceforge.net/projects/gnuplot/files/gnuplot/5.2.4/ に行く
  2. gp524-win32-mingw_2.exe (27.3MB)をダウンロードして開く
  3. 指示にしたがってインストールを進める

* gnuplot で作成したポストスクリプトファイルを見るには？
  * TeX Liveのインストール時に同時にインストールされるPS_Viewというプレビューワーを使えば、ポストスクリプトファイルを表示することができる

## macOS

* gnuplot のインストール

  1. http://ricardo.ecn.wfu.edu/pub/gnuplot/ に行く
  2. gnuplot-5.2.3-quartz.pkg (7.1MB)をダウンロードして開く
  3. 指示にしたがってインストールを進める