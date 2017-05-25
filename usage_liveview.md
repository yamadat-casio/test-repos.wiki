# 使い方(ライブビュー)

カメラが映している画像をリアルタイムで転送します。

前提条件：

*プラグインがインストールされている端末とカメラが無線LANで接続していること。

操作アプリとデバイスWebAPIとの間の通信シーケンス：
1. 操作アプリからデバイスWebAPIにPUT previewリクエストを送信
1. レスポンス中のuriにアクセス(下図参照)
1. プラグインから操作アプリにmotionJpegのデータをストリーム配信する
	* Content-Type: multipart/x-mixed-replaceで、サーバ側からデータをプッシュ送信します(下図参照)
1. 操作アプリからデバイスWebAPIにGET/PUT zoomリクエストを送信するとカメラのズーム機能にアクセスする
1. 操作アプリからデバイスWebAPIにDELETE previewリクエストを送信すると画像送信を終了する

[シーケンス図]
![liveview_sequense](https://cloud.githubusercontent.com/assets/27810794/26303088/57f720ec-3f21-11e7-9fb0-2c614d86c63d.png)

[preview レスポンス例]
```
{
  "result": 0,
  "product": "Device Web API Manager",
  "uri": "http://localhost:9000/ab81459c-2abb-448d-924f-12bb0d7949a5",
  "verdion": "2.0.5"
}
```


[プッシュ送信の実体]
```
HTTP/1.0 200 OK
Server: Exilim Plugin Server
Connection: close
Max-Age: 0
Expires: 0
Cache-Control: no-store, no-cache, must-revalidate, pre-check=0, post-check=0, max-age=0
Pragma: no-cache
Content-Type: multipart/x-mixed-replace; boundary=c273ca37-b1a9-493c-9716-94610a3803b6

--c273ca37-b1a9-493c-9716-94610a3803b6
--c273ca37-b1a9-493c-9716-94610a3803b6
Content-type: image/jpg
Content-Length: 17371

<Jpeg Image>
--c273ca37-b1a9-493c-9716-94610a3803b6
・
・
・
```

