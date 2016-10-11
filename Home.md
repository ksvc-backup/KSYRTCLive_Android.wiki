##金山连麦原理介绍
```
1.主播（A）与辅播（B）之间进行实时通信
A和B实时通信延时时间在200ms之内，A和B之间直接推送和接受对方的音视频；A推送给B的视频数据和接受B的视频数据均可以进行宽高比的缩小，从而减少带宽和发热量；
主播的上行带宽＝（1+连麦人数）＊码率；
主播的下行带宽＝连麦人数＊码率；
A和B显示画面一致：大窗主播（A）视频和小窗辅播（B）视频。

2.主播（A）将自己和辅播（B）音视频混流推送给其他观众
观众观看画面和A、B一致：大窗主播（A）视频和小窗辅播（B）视频；
主播可对小窗口的大小和位置进行调整。
```
当前支持一对一连麦，一对多连麦处于开发中。
##1：鉴权
### 1.1配置鉴权参数
具体参见[鉴权逻辑]（https://github.com/ksvc/KSYStreamer_Android/wiki/%E8%BF%9E%E9%BA%A6%E9%89%B4%E6%9D%83)      
### 1.2配置其它参数 
```
KSYStreamerConfig mStreamerBuilder = mStreamer.getConfig();
mStreamerBuilder.setRTCAuthURI(RTC_AUTH_URI)
    .setRTCAuthString(authString)
    .setRTCUID(m_etUserName.getText().toString())
    .setRTCUniqueName(RTC_UINIQUE_NAME)
    .setRTCPipLeft(0.6f) //设置小画面左上角的相对横坐标
    .setRTCPipTop(0.6f) //设置小画面的左上角的相对纵坐标
    .setRTCPipWidth(0.4f) //设置小画面的相对宽度 
    .setRTCPipHeight(0.4f) //设置小画面的相对高度 
    .setRTCFps(15) //设置连麦的视频帧率
    .setRTCVideoBitrate(256); //设置连麦的视频码率，单位为kbps
    .setEnableTLS(true); //是否打开TLS加密传输，由于用户环境可能存在防火墙等，建议打开

mStreamer.updateConfig(mStreamerBuilder);
```
### 1.3发起注册
```
mStreamer.registerRTC();
```
### 1.3通过回调函数监控状态
```
mStreamer.registerRTCEventListener(this);
```
## 2:发起呼叫（主播侧）
### 2.1：发起呼叫
NOTE:远端id的获取，需要客户自己保证，SDK不获取。
```
mStreamer.startCall(remoteID)；
```
## 3：应答呼叫（辅播侧）
### 3.1：配置音视频参数（参看2.1）
### 3.2：incoming回调
```
    @Override
    public void onIncomingCall(String remoteURI) {

    }
```

### 3.3：应答呼叫
接受呼叫
```
mStreamer.answerCall();
```
拒绝呼叫
```
mStreamer.rejectCall();
```
## 4：连麦建立
### 4.1：连麦建立成功
```
    @Override
    public void onCallStart(int status) {

    }
```
## 5：连麦断开
### 5.1：断开
```
mStreamer.stopCall();
```
### 5.2：连接断开回调
```
 @Override
    public void onCallStop(int status) {

    }
```
## 6：反注册
### 6.1:发起
```
mStreamer.unregisterRTC();
```
### 6.2:反注册回调
```
    @Override
    public void onUnregister(int status) {

    }
```

