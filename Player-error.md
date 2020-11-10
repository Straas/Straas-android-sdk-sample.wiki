# ErrorReason

## Outline

- [Error message](#error-message)
- [Error detail](#error-detail)
- [Retry](#retry)

## Error Message

Player 在使用 [playFromMediaId(...)](https://developer.android.com/reference/android/media/session/MediaController.TransportControls#playFromMediaId(java.lang.String,%20android.os.Bundle)) 播放後有可能出現各種 error, 而用戶可以利用 [MediaControllerCompat.registerCallback(...)](https://developer.android.com/reference/kotlin/android/support/v4/media/session/MediaControllerCompat#registerCallback(android.support.v4.media.session.MediaControllerCompat.Callback)) 註冊 callback, 接著就可以從 callback [onPlaybackStateChanged(...)](https://developer.android.com/reference/android/media/session/MediaController.Callback#onPlaybackStateChanged(android.media.session.PlaybackState)) 中拿到 [PlaybackState](https://developer.android.com/reference/android/media/session/PlaybackState), 並利用 [PlaybackState.getErrorMessage()](https://developer.android.com/reference/android/media/session/PlaybackState#getErrorMessage()) 檢查是否有 error 發生

error message 須先轉成 string, 而可能出現的 error message 都記錄在 [ErrorReason](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html) 中, 各 error 從該如何處理為出發點的說明如下:

### 建議 Retry

- [NETWORK_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#NETWORK_ERROR)
    - root cause: 取得 media 資訊時失敗
    - e.g. client 端網路被關掉時嘗試播放 media
    - retry 建議: 如 client 端網路正常, 可利用 [playFromMediaId(...)](https://developer.android.com/reference/android/media/session/MediaController.TransportControls#playFromMediaId(java.lang.String,%20android.os.Bundle)) 重新輸入 media id 進行 retry

- [DATA_SOURCE_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#DATA_SOURCE_ERROR)
    - root cause: 取得 data source 失敗
    - e.g. 播放途中突然關掉 client 端網路
    - retry 建議: 如 client 端網路正常, 可嘗試 retry

- [SLOW_INTERNET_SPEED](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#SLOW_INTERNET_SPEED)
    - root cause: 和 server 連線狀況不佳, 建議提示使用者此狀況
    - e.g. client 端被限速
    - retry 建議: retry 即可恢復, 但如 client 端網路狀況不佳則會持續發生

### 由開發者決定是否 Retry

- [SOCKET_CONNECTION_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#SOCKET_CONNECTION_ERROR)
    - root cause: socket 連線中斷, 且 SDK 內部經過 retry 還是無法連線成功
    - e.g. client 端網路被關掉
    - retry 建議: 利用 [playFromMediaId(...)](https://developer.android.com/reference/android/media/session/MediaController.TransportControls#playFromMediaId(java.lang.String,%20android.os.Bundle)) 重新輸入 media id 進行播放或放棄播放該 live event

- [PLAYLIST_STUCK](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#PLAYLIST_STUCK)
    - root cause: m3u8 超過一定時間沒有更動, 可以先確認是否有 cache 住, 接著確認開播端是否穩定
    - e.g. CDN 把 m3u8 cache 住 / 開播端打上來的串流不穩定
    - retry 建議: 因為多為主播端訊號不穩, 所以不確定恢復時間, 建議如果用戶可以等再進行 retry

- [TEMPORARILY_UNAVAILABLE](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#TEMPORARILY_UNAVAILABLE)
    - root cause: 取得 data 失敗 (http status code 非 2xx) / 開播端異常終止, 又突然開播 / 找不到 rtmp url
    - e.g. 開播端切斷網路導致串流異常終止後, 又馬上進行一次開播
    - retry 建議: 因為多為主播端訊號不穩, 所以不確定恢復時間, 建議如果用戶可以等再進行 retry

- [INTERNAL_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#INTERNAL_ERROR)
    - root cause: 未定義的 player error, 需從 [Error detail](#error-detail) 取得更多資訊以判斷原因
    - e.g. player 出現非預期錯誤
    - retry 建議: 不建議 retry, 因為成功機率不高

- [UNKNOWN](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#UNKNOWN)
    - root cause: Straas server 傳來非預期 http status code, 需從 [Error detail](#error-detail) 取得更多資訊以判斷原因
    - e.g. server 出現非預期錯誤 / client 端版本不相容於 server
    - retry 建議: 不建議 retry, 因為成功機率不高

### 不應該 Retry

- [UNAUTHORIZED](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#UNAUTHORIZED)
    - root cause: 使用者的 member token 無效, 可能輸入錯誤或過期
    - e.g. 使用者的 member token 已過期
    - retry 建議: 不該 retry, 需更新 member token 後再重新播放

- [DATA_DESERIALIZE_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#DATA_DESERIALIZE_ERROR)
    - root cause: client 端版本和 server 不相容, 請聯繫 iKala FAE
    - e.g. 所使用 Staas Android SDK 版本過舊
    - retry 建議: 大多需更版才能解決, retry 不會成功

- [NOT_FOUND](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#NOT_FOUND)
    - root cause: 所要播放 media 不存在
    - e.g. 填入錯誤的 media id
    - retry 建議: retry 不會成功

- [NOT_PUBLIC](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#NOT_PUBLIC)
    - root cause: 所要求 media 非公開
    - e.g. media 被設定為不公開
    - retry 建議: 需將 media 設定為公開後, 才可能播放成功, 在此之前 retry 不會成功

- [MEDIA_PERMISSION_DENIAL](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#MEDIA_PERMISSION_DENIAL)
    - root cause: 使用者沒有權限觀看該 media
    - e.g. 嘗試播放沒有權限觀看的付費 media
    - retry 建議: 需購買後才可以播放, 在此之前 retry 不會成功

- [TOO_MANY_REQUESTS](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#TOO_MANY_REQUESTS)
    - root cause: server 在短時間內收到太多 request
    - e.g. server 承受 api 達到 rate limit
    - retry 建議: 如繼續 retry 可能導致 server 負荷更重, 建議需等待一段時間再進行使用

## Error detail

大部分 error 都可以取得進一步的資訊, 方法如下:

從 [前面](#error-message) 提到的 [PlaybackState](https://developer.android.com/reference/android/media/session/PlaybackState) 中利用 [PlaybackState.getExtras()](https://developer.android.com/reference/android/media/session/PlaybackState#getExtras()) 取得 extras, 再利用此 extras 呼叫 [BaseBundle.getString()](https://developer.android.com/reference/android/os/BaseBundle#getString(java.lang.String)) 填入 key: [EVENT_PLAYER_ERROR_MESSAGE](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#EVENT_PLAYER_ERROR_MESSAGE) 取得 detail:

```
String detail = state.getExtras().getString(StraasMediaCore.EVENT_PLAYER_ERROR_MESSAGE);
```

## Retry

在 [建議-retry](#建議-retry) 或 [由開發者決定是否 Retry](#由開發者決定是否-Retry) 的狀況下, 大部分都可以利用 [COMMAND_PLAYER_RETRY](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.html#COMMAND_PLAYER_RETRY) 進行 retry

```
MediaControllerCompat controller = ...;
controller.getTransportControls().sendCustomAction(StraasMediaCore.COMMAND_PLAYER_RETRY, null);
```

例外:
- [NETWORK_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#NETWORK_ERROR): 因取得 media 資訊時就出錯, 故須重新輸入 media id 以復原
- [SOCKET_CONNECTION_ERROR](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#SOCKET_CONNECTION_ERROR): 需要重新輸入 media id 以復原
- [UNKNOWN](https://straas.github.io/Straas-android-sdk-sample/io/straas/android/sdk/media/StraasMediaCore.ErrorReason.html#UNKNOWN): 因取得 media 資訊時就出錯, 故須重新輸入 media id 以復原

在例外的狀況下, 可以利用 [playFromMediaId(...)](https://developer.android.com/reference/android/media/session/MediaController.TransportControls#playFromMediaId(java.lang.String,%20android.os.Bundle)) 輸入 media id 重新跑一次播放流程即可