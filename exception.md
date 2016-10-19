1. 本方断网的时候，需要主动调用stopCall。   
2. 对方断网时，会收到onServiceError的回调，在这个回调中可以提示用户对方已断网。