# 動画撮影

カメラに録画コマンドを送って動画を撮影します。
録画したデータをコピーできるのは静止画と同じです。

前提条件

プラグインがpreviewを実行中

#### 撮影開始

1. 録画中の通知をアプリが取得するために、onRecordingChange イベントをセットする
1. アプリは通知を受け取る口としてWebSocketを開く
1. アプリから record リクエストを送る
1. プラグインはカメラに録画を開始させるとともに、イベントとして"recording"通知を送る


#### 撮影終了

* アプリから終了させる場合
	1. 録画終了時にはアプリから stop リクエストを送る
	1. プラグインはカメラに録画を終了させ、アプリにはリクエストに対するレスポンスとイベントとして"stop"を送る
	1. 録画処理が完了したらプラグインはアプリにrecordリクエストのレスポンスを送る
	1. アプリはレスポンス内の"path"フィールドを引数にしてfile APIで動画データをカメラからコピーすることができる
	1. アプリは onRecordingChange イベントを削除し、WebSocketもクローズする

* カメラが自発的に終了する場合(SDカードの容量不足や電池切れの場合)
	1. カメラが録画を終了させたことを受け、プラグインはアプリにイベントとして"stop"を送る
	1. 録画処理が完了したらプラグインはアプリにrecordリクエストのレスポンスを送る
	1. アプリはレスポンス内の"path"フィールドを引数にしてfile APIで動画データをカメラからコピーすることができる
	1. アプリは onRecordingChange イベントを削除し、WebSocketもクローズする



![movie_sequense](https://github.com/yamadat-casio/test-repos/wiki/images/movie_sequense.png)


### Web Socketについて

サンプルアプリではDConnectSDKを利用してWebSocketを実装しています。
SDKについては[Device Connectの解説ページ](https://github.com/DeviceConnect/DeviceConnect-Android)を参照してください。
