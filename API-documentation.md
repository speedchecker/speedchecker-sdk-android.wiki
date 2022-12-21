
## Documentation

### Classes

**SpeedcheckerSDK**

`void init(Context context)`

This function initialize SDK
***

`void askPermissions(Activity activity)`

This function asks required permissions
***

`void reportConnectionIssue(Context context, int connectionIssue, String phoneNumber, String comment, IReportConnectionIssue callback)`

This function report connection issue
***
`void startYoutubeTest(Context context, YouTubeTestListener listener)`

This function starts YouTube test.
***

`void VoIPTest.startTest(Context context, Long callDuration, Integer callCount, Long rtpTimeout, PayloadType payloadType, IVoIPTestListener callback)`

This function starts VoIP test.
***

**SpeedcheckerSDK.SpeedTest**

`void startTest(Context context)`

`void startTest(Context context, SpeedTestOptions options)`

`void startTest(Context context, Server server)`

`void startTest(Context context, Server server, SpeedTestOptions options)`

`void startTest(Context context, String downloadURL, String uploadURL)`

`void startTest(Context context, String downloadURL, String uploadURL, SpeedTestOptions options)`

These functions start a new speed test from your code.
***

`void setOnSpeedTestListener(SpeedTestListener listener)`

This function sets callbacks that you can use to change Views.
***

`void getBestServer(Context context, SpeedTestListener.GetBestServer listener)`

Use this function to get the Server before the test.
***

`void interruptTest()`

This function finishes the current speed test from your code.
***

`void setAfterTestUserInfoListener(SpeedTestListener.AfterTestUserInfo listener)`

This function will register listeners which will fire when user IP and ISP are available (fire after onTestFinished() event).
***

`interface AfterTestUserInfo{`

`void getUserInfoCallback(String IP, String ISP);`

`}`

Use this interface to get user IP and ISP.
***

**SpeedTestResult**

`Date getDate()`

Returns a Speed test date
***

`Float getDownloadSpeed()`

Returns the value of download speed in Mb/s.
***

`Float getUploadSpeed()`

Returns the value of upload speed in Mb/s.
***

`public Integer getPing()`

Returns the value of ping time in ms.
***

`public double getDownloadTransferredMb()`

Returns the value of transferred download data in Mb.
***

`public double getUploadTransferredMb()`

Returns the value of transferred upload data in Mb.
***

`public Float getDownloadCrossTrafficSpeed()`

`public Float getUploadCrossTrafficSpeed()`

Returns cross-traffic speed in Mb/s (for a Wifi connection only).
***

`public Float getDownloadCrossTrafficTransferredMb()`

`public Float getDownloadCrossTrafficTransferredMb()`

Returns cross-traffic transferred Mb (for a Wifi connection only).
***

`Server getServer()`

Returns the Server object. Please, go to Server classes to get more information.
***

_\* Also, you could find many &quot;helpers&quot; for your flow. Something like `isValid()` or `hasDownloadSpeed()`._
***
**Server** (this object has public fields)

`String Domain`

Returns the value of the Server domain name.
***

`Location Location`

Returns the Location object of the Server location.
***

**Location** (this object has public fields)

`String CountryCode`

`String Country`

`String City`
***
**SpeedcheckerSDK.WifiSpeedTest**

`void startTest(Context context)`

This function starts a new wifi speed test from your code.
***
`void startTest(Context context, int testTimeSeconds)`

This function starts a new wifi speed test from your code using the test time parameter.
***
`void startTest(Context context, double maxTransferDataMb)`

This function starts a new wifi speed test from your code using the max transfer data limit in Mb.
***
`void startTest(Context context, int testTimeSeconds, double maxTransferDataMb)`

This function starts a new wifi speed test from your code using the test time parameter and max transfer data limit in Mb.
***
`void setOnWifiSpeedTestListener(WifiSpeedTestListener listener)`

This function sets callbacks that you can use to change Views.
***
`void interruptTest()`

This function finishes the current wifi speed test from your code.
***
**WifiSpeedTestResult**

`int getFrequency()`

Returns the current frequency in MHz
***
`int getSignalStrength()`

Returns the received signal strength indicator of the current 802.11 networks, in dBm.
***
`double getSpeed()`

Returns the value of throughput in Mb/s.
***
`int getRouterLatency()`

Returns the value of ping time in ms.
***
`double getLinkSpeed()`

Returns the current link speed in Mb/s.
***
`double getTransferredMb()`

Returns the transferred data in Mb.
***
**VoIP test** 
To start VoIP test use:

`SpeedcheckerSDK.VoIPTest.startTest(
                this,
                callDuration,
                callCount,
                rtpTimeout,
                payloadType,
                callback
               );`
***
**VoIP test interface** 

To implement VoIP test interface use:
`
IVoIPTestListener callback = new IVoIPTestListener() {
            @Override
            public void onResult(VoIPCallTaskResult result) {
                //handle result
            }

            @Override
            public void onProgress(int progress) {
               //show progress
            }

            @Override
            public void onFatalError(String message) {
               //handle error
            }
        };
`
***


**YouTubeTestResult** 

Contains measurement results associated with YouTube test.

`long getStartTime()`

Time delay (in milliseconds) before video started playing.

`int getRebufferRate()`

A counter represents how many times BUFFERING events took place during video play.
 
`float getSpeed()`

Download internet speed during the video play (in Mb/s)
 
`String getLastBitrate()`

Represents last playback resolution (e.g. hd1080 or hd2160)

`List<SCellInfo> getCellInfoList()`

List delivered serving cell information and associated measurements. 

***

**SCellInfo**

Сontains cellular info associated with either Speed Test or YouTube Test

`long getCellId()`

Returns Cell id

`int getLAC()`

Returns Location Area Code

`int getTAC()`

Returns Tracking Area Code

`int getMCC()`

Returns Mobile Country Code

`int getMNC()`

Returns Mobile Network Code

`int getChannelNumber()`

Returns Absolute Radio Frequency Channel Number
  
`String getType()`

Returns Radio Access Type (e.g. WIFI, 5G, 4G, 3G, 2G)
  
`boolean isFromDataSim()`

Returns a flag that represents if info about the cell comes from SIM that is used for DATA
  
`boolean isFromCallSim()`

Returns a flag that represents if info about the cell comes from SIM that is used for CALLS

`int getLteRSRP()`

Returns LTE Reference Signal Received Power in dBm

`int getLteRSRQ()`

Returns LTE Reference Signal Received Quality in dB
  
`int getLteRSSNR()`

Returns LTE Reference Signal Signal-to-Noise Ratio in dB
  
`int getLteCQI()`

Returns LTE Channel Quality Indicator

`int getNrRSRP()`

Returns 5G NR SS Reference Signal Received Power in dBm
  
`int getNrRSRQ()`

Returns 5G NR SS Reference Signal Received Quality in dB
  
`int getNrSINR()`

Returns 5G NR SS Signal-to-Noise and Interference Ratio in dB
  
`int getGsmRSSI()`

Returns GSM Received Signal Level (RxLev in dBm)
  
`int getWcdmaRSCP()`

Returns 3G WCDMA CPICH RSCP in dBm 

***

**WifiSpeedTestError**

`public static DEVICE_NOT_SUPPORTED`

`public static EMPTY_RESULT`

`public static NO_CONNECTION`

`public static USER_STOPPED_TEST`

`public static EXCEPTION`
***
**ConnectionIssue**

`public static String CALL_DROP = &quot;CallDrop&quot;;`

`public static String POOR_CALL_QUALITY = &quot;PoorCallQuality&quot;;`

`public static String NO_SIGNAL = &quot;NoSignal&quot;;`

`public static String UNABLE_TO_MAKE_A_CALL = &quot;UnableToMakeACall&quot;;`

`public static String NO_MOBILE_INTERNET = &quot;NoMobileInternet&quot;;`

`public static String SLOW_INTERNET_SPEED = &quot;SlowInternetSpeed&quot;;`
***
### Events (Speed test)

`void onFetchServerFailed()`

This occurs when you have no active server defined in the SDK, or none of them are currently responding over the Internet.
***
`void onTestStarted()`

This occurs when the speed test process started.
***
`void onTestFinished(SpeedTestResult result)`

This occurs when the speed test is finished successfully.
***
`void onPingStarted()`

This occurs when the speed test started to measure user&#39;s latency (ping).
***
`void onPingFinished(int ping, int jitter)`

This occurs when the speed test finishes measuring user&#39;s latency (ping) and jitter.
***
`void onDownloadTestStarted()`

This occurs when the speed test starts to measure user&#39;s download speed.
***
`void onDownloadTestProgress(int progress, double speedMbs, double transferredMb)`

This occurs during the download speed testing process.
***
`void onDownloadTestFinished(double speedMbs)`

This occurs when the speed test finishes measuring user&#39;s download speed.
***
`void onUploadTestStarted()`

This occurs when the speed test starts to measure user&#39;s download speed.
***
`void onUploadTestProgress(int progress, double speedMbs, double transferredMb)`

This occurs during the upload speed testing process.
***
`void onUploadTestFinished(double speedMbs);`

This occurs when the speed test finished measuring user&#39;s upload speed
***
`void onFindingBestServerStarted()`

This occurs when the SDK tries to find the best server
***
`void onTestFatalError(String errorMessage)`

This occurs when the speed test stopped because of some fatal error
***
`void onTestInterrupted(String message)`

This occurs when the speed test is interrupted by the user
***
### Events (Wifi speed test)

`void onTestStarted();`

This occurs when the wifi speed test process started.
***
`void onPingStarted()`

This occurs when the wifi speed test started to measure user&#39;s router latency (ping).
***
`void onPingFinished(int timeMs)`

This occurs when the wifi speed test is finished measuring user&#39;s router latency (ping).
***
`void onTestFinished(WifiSpeedTestResult result)`

This occurs when the wifi speed test is finished successfully.
***
`void onTestProgress(int progress, double speedMbs, double transferredMb)`

This occurs during the wifi speed testing process.
***
`void onTestFatalError(WifiSpeedTestError error)`

This occurs when the wifi speed test stopped because of some fatal error.
***
`void onTestInterrupted(WifiSpeedTestError error)`

This occurs when the wifi speed test is interrupted by the user.

### Events (YouTube quality tests)

`interface YouTubeTestListener`

An interface for communication during YouTube test.

`onResult(YouTubeTestResult result)`

Callback that returns measurement results from YouTube test. All data is collected in YouTubeTestResult object.

`onError(String msg)`

Returns an error message. Not for UI usage. Mostly for dev and debugging.

### Events (VoIP tests)

`interface IVoIPTestListener`

An interface for communication during VoIP test.

`onResult(VoIPCallTaskResult result)`

Callback that returns measurement results from VoIP test. All data is collected in VoIPCallTaskResult object.

`onError(String msg)`

Returns an error message. Not for UI usage. Mostly for dev and debugging.

`onProgress(int progress)`

Returns current test progress.

***
**VoIPCallTaskResult**

`List<VoIPCallResult> callResultList`

List of call results.

`int callCompletionSuccessCount`

Count of successfully completed calls.

`int callSetupSuccessCount`

Count of successfully established calls.

`int taskCallAttemptCount`

Count of call setup attempts.

`Long getAverageCallSetupTime()`

Returns average calls setup time in milliseconds.
***

**VoIPCallResult**

`VoIPCallResultState resultState`

Call result state(OK,
        ERROR,
        TIMEOUT)

`RtpResult downloadRtpResult`

Download result.

`RtpResult downloadRtpResult`

Upload result.

`Long callSetupTime`

Call setup time in milliseconds
***

**RtpResult**

`float meanJitter`

Mean Jitter.

`long avgStallTime`

Average Stall time.

`float MOS`

MOS
***