##金山连麦原理介绍
```
1.主播（A）与辅播（B）之间进行实时通信
A和B实时通信延时时间在200ms之内，A和B之间直接推送和接受对方的音视频；A推送给B的视频数据和接受B的视频
数据均可以进行宽高比的缩小，从而减少带宽和发热量；
主播的上行带宽＝（1+连麦人数）＊码率；
主播的下行带宽＝连麦人数＊码率；
A和B显示画面一致：大窗主播（A）视频和小窗辅播（B）视频。

2.主播（A）和辅播（B）均可以将自己和辅播的音视频混流推送给其他观众
观众观看画面和A、B一致：大窗主播（A）视频和小窗辅播（B）视频；
主播和辅播均可对小窗口的大小和位置进行调整。
```
当前支持一对一连麦，一对多连麦处于开发中。
##1：鉴权
### 1.1配置鉴权参数
具体参见[鉴权逻辑]（https://github.com/ksvc/KSYRTCLive_Android/wiki/auth)      
### 1.2配置其它参数 
参考Demo中doRegister函数
```
//must set before register
//设置小窗口的大小、位置、显示模式
mStreamer.setRTCSubScreenRect(0.65f, 0.f, 0.35f, 0.3f, RTCConstants.SCALING_MODE_CENTER_CROP);
//设置AuthURI、AuthString、UID
mStreamer.getRtcClient().setRTCAuthInfo(RTC_AUTH_URI, authString,mRTCLocalURIEditText.getText().toString());
//设置UniqueName
mStreamer.getRtcClient().setRTCUniqueName(RTC_UINIQUE_NAME);
//has default value
设置分辨率对比预览分比率的缩放比例
mStreamer.getRtcClient().setRTCResolutionScale(0.5f); 
//设置连麦fps  
mStreamer.getRtcClient().setRTCFps(Integer.parseInt(mRTCFpsEditText.getText().toString()));
//设置连麦视频码率
mStreamer.getRtcClient().setRTCVideoBitrate(256 * 1024);
```
> vRTC1.5.0版本不支持通过KSYStreamerConfig设置  

### 1.3发起注册
```
mStreamer.registerRTC();
```
### 1.3通过回调函数监控状态
```
//错误监控
mStreamer.getRtcClient().setRTCErrorListener(mRTCErrorListener);
//event监控 
mStreamer.getRtcClient().setRTCEventListener(mRTCEventListener);
```
## 2:发起呼叫（主播侧）
### 2.1：发起呼叫
NOTE:远端id的获取，需要客户自己保证，SDK不获取。
```
mStreamer.startCall(remoteID)；
```
## 3：应答呼叫（辅播侧）
### 3.1：配置音视频参数（参看1.2）
### 3.2：RTCClient.RTC_EVENT_CALL_COMMING
```
    private RTCClient.RTCEventChangedListener mRTCEventListener = new RTCClient.RTCEventChangedListener() {
        @Override
        public void onEventChanged(int event, Object arg1) {
            switch (event) {
                case RTCClient.RTC_EVENT_REGISTED:
                    doRegisteredSuccess();
                    break;
                case RTCClient.RTC_EVENT_STARTED:
                    doStartCallSuccess();
                    break;
                case RTCClient.RTC_EVENT_CALL_COMMING:
                    doReceiveRemoteCall(String.valueOf(arg1));
                    break;
                case RTCClient.RTC_EVENT_STOPPED:
                    Log.d(TAG, "stop result:" + arg1);
                    doStopCallResult();
                    break;
                case RTCClient.RTC_EVENT_UNREGISTED:
                    Log.d(TAG, "unregister result:" + arg1);
                    doUnRegisteredResult();
                    break;
                default:
                    break;
            }

        }
    };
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
### 4.1：连麦建立成功，`RTCClient.RTCEventChangedListener的RTCClient.RTC_EVENT_STARTED`
### 4.2：连麦建立成功后，需要主动调用`mStreamer.startRTC()`连同视频和音频
```
    private RTCClient.RTCEventChangedListener mRTCEventListener = new RTCClient.RTCEventChangedListener() {
        @Override
        public void onEventChanged(int event, Object arg1) {
            switch (event) {
                case RTCClient.RTC_EVENT_REGISTED:
                    doRegisteredSuccess();
                    break;
                case RTCClient.RTC_EVENT_STARTED:
                    doStartCallSuccess();
                    break;
                case RTCClient.RTC_EVENT_CALL_COMMING:
                    doReceiveRemoteCall(String.valueOf(arg1));
                    break;
                case RTCClient.RTC_EVENT_STOPPED:
                    Log.d(TAG, "stop result:" + arg1);
                    doStopCallResult();
                    break;
                case RTCClient.RTC_EVENT_UNREGISTED:
                    Log.d(TAG, "unregister result:" + arg1);
                    doUnRegisteredResult();
                    break;
                default:
                    break;
            }

        }
    };
```
## 5：连麦断开
### 5.1：断开
```
mStreamer.stopCall();
```
### 5.2：连接断开回调
* 收到回调RTCClient.RTCEventChangedListener的RTCClient.RTC_EVENT_STOPPED
* 在连麦断开的回调中需要主动调用`mStreamer.stopRTC()`恢复正常的音频和视频  

### 5.3：连接异常断开回调 
* 收到回调RTCClient.RTC_ERROR_SERVER_ERROR或者RTCClient.RTC_ERROR_CONNECT_FAIL
* 在连麦异常断开的回调中需要主动调用`mStreamer.stopRTC()`恢复正常的音频和视频  

## 6：反注册
### 6.1:发起
```
mStreamer.unregisterRTC();
```
### 6.2:反注册回调
* RTCClient.RTCEventChangedListener的RTCClient.RTC_EVENT_UNREGISTED
* 如果是在连麦状态进行的反注册，在收到回调后，需要主动调用`mStreamer.stopRTC()`恢复音视频
```
        if (mIsConnected) {
            mStreamer.stopRTC();
            mIsConnected = false;
        }
```