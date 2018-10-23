# 目標
因為目前架構上, 一種 publish 方法會多出一組 prepare/publish method，對於 code 來說會較凌亂, 所以 refactor 以減少此負擔。

# 更動版本
預計版本 0.10.0 會上此更新，一次新增新的 API 且同時 depricate 掉舊的 API。

# API 更動概述
- 不需要再呼叫 `CircallManager#prepare(...)` 、處理 `PREPARING` 和 `PREPARED` 兩種狀態，CircallManager 會更單純地負責 connection 狀態。
- 呼叫 `CircallManager#createStream(...)` 之後即可拿到各種 `CircallStream` (例如： `CircallRtspUrlStream`)以供 publish
- publish 時帶入上一部拿到的 `CircallStream` 即可辨別 Stream 種類，詳見[API 更動細節](#api-更動細節)

# API 更動細節

## Prepare
**移除此 method, 改以 `createStream` 產生 `CircallStream` 代表狀態完成**  

- old API

`Task<Void> prepareForUrl(Context context)`

- new API

`Task<CircallStream> createStream(CircallStreamConfig config)`

<br/>
    
- old sample

`mCircallManager.prepareForUrl(context)`

- new sample

`mCircallManager.createStream(new CircallStreamConfig.Builder(context).build())`

## Publish
**新增傳入從 `createStream` 產生之 `CircallStream`**

- old API

`CircallManager#publishWithUrl(CircallPublishWithUrlConfig config)`

- new API

`CircallManager#publish(CircallStream stream, CircallPublishConfig config)`

<br/>

- old sample

``` java
CircallPublishWithUrlConfig config = new CircallPublishWithUrlConfig.Builder().url("<RTSP URL>").build()
mCircallManager.publishWithUrl(config);
```
- new sample

``` java
CircallPublishRtspUrlConfig config = new CircallPublishRtspUrlConfig.Builder().build()
mCircallManager.publish(stream, config);
```

## Unpublish
**新增傳入`CircallStream`**

- old API

`CircallManager#unpublish()`

- new API

`CircallManager#unpublish(CircallStream stream)`

<br/>

- old sample

`mCircallManager.unpublish();`

- new sample

`mCircallManager.unpublish(stream);`

## CircallState
**移除 PREPARING、PREPARED**

- STATE_IDLE
- ~STATE_PREPARING~
- ~STATE_PREPARED~
- STATE_CONNECTING
- STATE_CONNECTED
- STATE_DISCONNECTING