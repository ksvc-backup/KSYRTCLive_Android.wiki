register, unRegister,startCall, stopCall方法的返回值可能为以下值：

```
 RTC_STATE_OK = 0,            ---  成功
 RTC_ERROR_FATAL = -1,          ---  致命错误，
 RTC_ERROR_UNKOWN = -2,        ---  未知错误，
 RTC_ERROR_INVALIDPARAM = -3,   ---  输入参数错误
 RTC_ERROR_SDKFAIL = -4,        ---  SDK内部错误
 RTC_ERROR_NOTSUPPORTED = -5,     ---  不支持此调用
 RTC_ERROR_INVALID_STATE = -6,   ---  内部状态错误
```
