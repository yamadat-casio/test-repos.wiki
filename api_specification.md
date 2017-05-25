# API 仕様

EXILIMプラグインがサポートするプロファイルとAPIの一覧です。

## 標準プロファイル

|プロファイル名              |API名            |メソッド|
|:---------------------------|:----------------|:-------|
|MediaStreamRecording Profile|preview          |PUT     |
|                            |                 |DELETE  |
|                            |takePhoto        |POST    |
|                            |record           |POST    |
|                            |stop             |PUT     |
|                            |onRecordingChange|EVENT   |
|Camera Profile              |zoom             |GET     |
|                            |                 |PUT     |
|File Profile                |file             |GET     |
|                            |list             |GET     |


## 独自プロファイル

|プロファイル名   |API名    |メソッド|
|:----------------|:--------|:-------|
|Thumbnail Profile|thumbnail|GET     |
