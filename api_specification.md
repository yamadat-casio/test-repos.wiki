# API 仕様

EXILIMプラグインがサポートするプロファイルとAPIの一覧です。

## 標準プロファイル


<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
  </tr>
  <tr>
    <td rowspan=6>MediaStreamRecording Profile</td>
    <td rowspan=2>Preview API</td>
    <td>PUT</td>
  </tr>
  <tr>
    <td>DELETE</td>
  </tr>
  <tr>
    <td>TakePhoto API</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>Record API</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>Stop API</td>
    <td>POST</td>
  </tr>
  <tr>
    <td>OnRecordingChange API</td>
    <td>EVENT</td>
  </tr>

  <tr>
    <td rowspan=2>Camera Profile</td>
    <td rowspan=2>Zoom API</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>PUT</td>
  </tr>

  <tr>
    <td rowspan=2>File Profile</td>
    <td>File API</td>
    <td>GET</td>
  </tr>
  <tr>
    <td>List API</td>
    <td>GET</td>
  </tr>

</table>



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

<table>
  <tr>
    <td>プロファイル名</td>
    <td>API名</td>
    <td>メソッド</td>
  </tr>
  <tr>
    <td>Thumbnail Profile</td>
    <td>Thumbnail API</td>
    <td>GET</td>
  </tr>
</table>

