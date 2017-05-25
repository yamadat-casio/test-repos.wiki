# 使い方(静止画撮影)

カメラにシャッターコマンドを送って静止画を撮影します。
また撮影した静止画をコピーすることができます。


前提条件

* プラグインがpreviewを実行中


操作手順：
1. 操作アプリからデバイスWebAPIにtakePhotoリクエストを送信
1. プラグインはカメラに撮影指示を送り、カメラ内に撮影ファイルが保存される
1. プラグインはカメラから撮影した画像のサムネイル画像を取得し、保存する
1. プラグインはレスポンスに画像取得用のファイルパスとサムネイル取得用のuriをセットする(下図参照)

* アプリが直前に撮影した写真のサムネイル画像を取得する
  1. アプリはtakePhotoレスポンスのURIにアクセス
  1. プラグインは保存した画像データをレスポンスでアプリ送る

* アプリがファイル名指定でサムネイル画像を取得する
  1. アプリからデバイスWebAPIに引数にtakePhotoレスポンスのpathを指定してthumbnailリクエスト(独自API)を送信
  1. プラグインはカメラから指定ファイルのサムネイル画像を取得し、ファイルとして保存する
  1. プラグインは保存したファイルにアクセスするためのURIをレスポンスにセットする
  1. アプリはthumbnailレスポンスのURIにアクセス
  1. レスポンスで画像ファイルを送る

* アプリがファイル名指定で画像ファイルを取得する
  1. アプリからデバイスWebAPIに引数にtakePhotoレスポンスのpathを指定してfileリクエストを送信(下図参照)
  1. プラグインはカメラから指定ファイルの画像を取得し、ファイルとして保存する
  1. プラグインは保存したファイルにアクセスするためのURIをレスポンスにセットする(下図参照)
  1. アプリはfileレスポンスのURIにアクセス
  1. レスポンスで画像ファイルを送る


![photo_sequense](https://cloud.githubusercontent.com/assets/27810794/26342689/07a1e0d8-3fd4-11e7-9560-31d827b95a37.png)


[takePhoto APIのレスポンス]
```
{
  "result": 0,
  "product": "Device Web API Manager",
  "uri": "http://localhost:4035/gotapi/files?uri=content://jp.co.casio.exilimplugin.liveviwe.provider/latest_thumb.jpg",
  "path": "/100CASIO/CIMG0001.JPG",
  "verdion": "2.0.5"
}
```

[file APIのリクエスト]
```
http://localhost:4035/gotapi/file?serviceId=xxxxxxxxxxxxxxxx&path=/100CASIO/CIMG000.JPG
```

[file APIのレスポンス]
```
{
  "result": 0,
  "product": "Device Web API Manager",
  "uri": "http://localhost:4035/gotapi/files?uri=content://jp.co.casio.exilimplugin.liveviwe.provider/CIMG0001.JPG",
  "verdion": "2.0.5"
}
```

