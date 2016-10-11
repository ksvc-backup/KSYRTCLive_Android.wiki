连麦的过程中有很多状态变化，通过注册RTCEngineEventListener，可以获得是否注册成功、是否正常建立连接等事件。
 
```java
   
   mStreamer.registerRTCEventListener(this);

   @Override
    public void onRegister(int status) {
        //注册的回调,status为200表示注册成功
        mHandler.obtainMessage(MSG_MAIN_REGISTER, status, 0).sendToTarget();
    }

    @Override
    public void onUnregister(int status) {
        //反注册的回调,status为200表示注册成功
    }


    @Override
    public void onCallStart(int status) {
        //通话开始的回调,status为200表示注册成功
        if (status == 200) {
            mRTCConnecting = true;
        }
        mHandler.obtainMessage(MSG_MAIN_START_CALL, status, 0).sendToTarget();
    }


    @Override
    public void onCallStop(int status) {
        //通话结束的回调,status为200表示注册成功
        mRTCConnecting = false;
        mHandler.obtainMessage(MSG_MAIN_STOP_CALL, status, 0).sendToTarget();
    }


    @Override
    public void onIncomingCall(String remoteURI) {
       //来电的回调,status为200表示注册成功
       mHandler.obtainMessage(MSG_MAIN_INCOMMING_CALL, remoteURI).sendToTarget();
    }

    @Override
    public void onServiceError() {
       //对方断网的回调
        mRTCConnecting = false;
        mHandler.obtainMessage(MSG_MAIN_RTC_BREAK, 0).sendToTarget();
    }

    @Override
    public void onDataChannelConnectChange(int status) {
       //数据通路连接状态变化的回调
        Log.d(TAG,"--------onDataChannelConnectChange status = " + status);
    }

    @Override
    public void onAuthFailed() {
        //认证的回调
        if (mHandler != null) {
            mHandler.obtainMessage(MSG_MAIN_AUTH_FAILED).sendToTarget();
        }
    }
```