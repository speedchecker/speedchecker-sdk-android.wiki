
## Documentation

### Classes

**SpeedcheckerSDK**

_void init(Context context)_

This function initialize SDK

_void askPermissions(Activity activity)_

This function asks required permissions

_void reportConnectionIssue(String connectionIssue)_

This function report connection issue

**SpeedcheckerSDK.SpeedTest**

_void startTest(Context context)_

This function starts a new speed test from your code.

_void setOnSpeedTestListener(SpeedTestListener listener)_

This function sets callbacks which you can use to change Views.

_void interruptTest()_

This function finishes the current speed test from your code.

_void setAfterTestUserInfoListener(SpeedTestListener.AfterTestUserInfo listener)_

Will register listeners which will fire when user IP and ISP are available (fire after onTestFinished() event)_._

_interface AfterTestUserInfo{_

_void getUserInfoCallback(String IP, String ISP);_

_}_

Use this interface to get user IP and ISP_._

**SpeedTestResult**

_Date getDate()_

Returns a Speed test date

_Float getDownloadSpeed()_

Returns the value of download speed in Mb/s.

_Float getUploadSpeed()_

Returns the value of upload speed in Mb/s.

_public Integer getPing()_

Returns the value of ping time in ms.

_public double getDownloadTransferredMb()_

Returns the value of transferred download data in Mb.

_public double getUploadTransferredMb()_

Returns the value of transferred upload data in Mb.

_Server getServer()_

Returns the Server object. Please, go to Server classes to get more information.

\* Also, you could find many &quot;helpers&quot; for your flow. Something like _isValid()_ or _hasDownloadSpeed()_.

**Server** (this object has public fields)

_String Domain_

Returns the value of Server domain name.

_Location Location_

Returns the Location object of Server location.

**Location** (this object has public fields)

_String CountryCode_

_String Country_

_String City_

**SpeedcheckerSDK.WifiSpeedTest**

_void startTest(Context context)_

This function starts a new wifi speed test from your code.

_void startTest(Context context, int testTimeSeconds)_

This function starts a new wifi speed test from your code using test time parameter.

_void startTest(Context context, double maxTransferDataMb)_

This function starts a new wifi speed test from your code using max transfer data limit in Mb.

_void startTest(Context context, int testTimeSeconds, double maxTransferDataMb)_

This function starts a new wifi speed test from your code using test time parameter and max transfer data limit in Mb.

_void setOnWifiSpeedTestListener(WifiSpeedTestListener listener)_

This function set callbacks which you can use to change Views.

_void interruptTest()_

This function finishes the current wifi speed test from your code.

**WifiSpeedTestResult**

_int getFrequency()_

Returns the current frequency in MHz

_int getSignalStrength()_

Returns the received signal strength indicator of the current 802.11 network, in dBm.

_double getSpeed()_

Returns the value of throughput in Mb/s.

_int getRouterLatency()_

Returns the value of ping time in ms.

_double getLinkSpeed()_

Returns the current link speed in Mb/s.

_double getTransferredMb()_

Returns the transferred data in Mb.

**WifiSpeedTestError**

_public static DEVICE\_NOT\_SUPPORTED_

_public static EMPTY\_RESULT_

_public static NO\_CONNECTION_

_public static USER\_STOPPED\_TEST_

_public static EXCEPTION_

**ConnectionIssue**

_public static String CALL\_DROP = &quot;CallDrop&quot;;_

_public static String POOR\_CALL\_QUALITY = &quot;PoorCallQuality&quot;;_

_public static String NO\_SIGNAL = &quot;NoSignal&quot;;_

_public static String UNABLE\_TO\_MAKE\_A\_CALL = &quot;UnableToMakeACall&quot;;_

_public static String NO\_MOBILE\_INTERNET = &quot;NoMobileInternet&quot;;_

_public static String SLOW\_INTERNET\_SPEED = &quot;SlowInternetSpeed&quot;;_

### Events (Speed test)

_void onFetchServerFailed()_

Occurs when you have no active server defined in the SDK, or none of them are currently responding over the Internet.

_void onTestStarted()_

Occurs when the speed test process started.

_void onTestFinished(SpeedTestResult result)_

Occurs when the speed test finished successfully.

_void onPingStarted()_

Occurs when the speed test started to measure user&#39;s latency (ping).

_void onPingFinished(int ping)_

Occurs when the speed test finishes to measure user&#39;s latency (ping).

_void onDownloadTestStarted()_

Occurs when the speed test starts to measure user&#39;s download speed.

_void onDownloadTestProgress(int progress, double speedMbs, double transferredMb)_

Occurs during the download speed testing process.

void onDownloadTestFinished(_double speedMbs_)

Occurs when the speed test finishes to measure user&#39;s download speed.

_void onUploadTestStarted()_

Occurs when the speed test starts to measure user&#39;s download speed.

_void onUploadTestProgress(int progress, double speedMbs, double transferredMb)_

Occurs during the upload speed testing process.

_void onUploadTestFinished(double speedMbs);_

Occurs when the speed test finished to measure user&#39;s upload speed

_void onFindingBestServerStarted()_

Occurs when the SDK trying to find best server

_void onTestFatalError(String errorMessage)_

Occurs when the speed test stopped because of some fatal error

_void onTestInterrupted(String message)_

Occurs when the speed test interrupted by user

### Events (Wifi speed test)

_void onTestStarted();_

Occurs when the wifi speed test process started.

_void onPingStarted()_

Occurs when the wifi speed test started to measure user&#39;s router latency (ping).

_void onPingFinished(int timeMs)_

Occurs when the wifi speed test finished to measure user&#39;s router latency (ping).

_void onTestFinished(WifiSpeedTestResult result)_

Occurs when the wifi speed test finished successfully.

_void onTestProgress(int progress, double speedMbs, double transferredMb)_

Occurs during the wifi speed testing process.

_void onTestFatalError(WifiSpeedTestError error)_

Occurs when the wifi speed test stopped because of some fatal error.

_void onTestInterrupted(WifiSpeedTestError error)_

Occurs when the wifi speed test is interrupted by user.

Copyright 2019 SpeedChecker Ltd v1.1 Page | 15