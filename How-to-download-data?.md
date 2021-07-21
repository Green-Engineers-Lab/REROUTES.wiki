# はじめに
REPOSのデータと公共系太陽光の空間按分のためのデータのダウンロードの方法をまとめます。

## 準備1. 環境設定
- ArcGIS Pro licenseのarcpy (python==3.X) が使えること
    - arcpyを使わない方法を検討中
- ChromeDriverがインストールされていること

## 準備2. 分析の際のディレクトリ構成は以下のように揃えること
- root
    - download
        - mesh
        - japan
        - repos
        - sunlight_public
    - calculate
        - mesh
        - repos
        - sunlight_public
            - landuse
            - hogehoge
            - hugahuga
            - 
    - result
        - mesh
        - repos_csv
        - sunlight_public_csv
    - remap

    

# データのダウンロード方法
## 1. 行政区域データをダウンロードする (download_japan.py)
### 設定するもの
- 行政区域データのダウンロード先フォルダ名
- chromedriverのパス

### どうするか？
seleniumで行政区域データをダウンロードして解凍する

### 手続き
1. 変数を設定
1. パッケージを読み込む
1. 保存先を指定してchrome driverを起動
1. 行政区域データをダウンロード
1. zipファイルを解凍

## 2. 地域標準メッシュデータをダウンロードする (download_mesh.py)
### 設定するもの
- 地域標準メッシュデータのダウンロード先フォルダ名
- chromedriverのパス

### どうするか？
seleniumでestatから地域標準メッシュデータをダウンロードして解凍する

### 手続き
1. 変数を設定
1. パッケージを読み込む
1. 保存先を指定してchrome driverを起動
1. 地域標準メッシュデータをダウンロード
1. zipファイルを解凍


## 3. REPOSの再生可能エネルギーポテンシャルデータをダウンロードする (download_repos.py)
### 設定するもの
- REPOSのダウンロード先のフォルダ名
- chromedriverのパス

### どうするか？
seleniumでREPOSから再生可能エネルギーポテンシャル(公共系太陽光以外)データをダウンロードして解凍する

### 手続き
1. 変数を設定
1. パッケージを読み込む
1. 保存先を指定してchrome driverを起動
1. REPOSデータをダウンロード
1. zipファイルを解凍


## 4. 公共系太陽光を空間割り付けするための諸GISデータをダウンロードする (download_sunlight_public.py)

### 設定するもの
- REPOSのダウンロード先のフォルダ名
- chromedriverのパス

### どうするか？
seleniumで国土数値情報から公共系施設GISデータをダウンロードして解凍する

### 手続き
1. 変数を設定
1. パッケージを読み込む
1. 保存先を指定してchrome driverを起動
1. **公共系施設の施設種別にデータをダウンロードする関数を定義**
1. REPOSデータをダウンロード
1. zipファイルを解凍
