## Please note that wi-fi speed test is not part of the free version

## This module measures speed of the local network  (wi-fi) between user device and the router. It does NOT measure speed of the Internet (for that use [SpeedcheckerSDK.SpeedTest.startTest(this);](https://github.com/speedchecker/speedchecker-sdk-android)

### Setup &quot;Wi-fi speed test&quot; module

**1. Check SpeedCheckerSDK [main instructions](https://github.com/speedchecker/speedchecker-sdk-android).**

**2. Initialize SpeedcheckerSDK inside the main activity (`onCreate()`).**
<pre>
@Override
public void onCreate() {
    super.onCreate();
    SpeedcheckerSDK.init(this);
}
</pre>

**3. To get more accurate test results, please ask Location permission (we ask `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` permissions).**
<pre>SpeedcheckerSDK.askPermissions(this);</pre>

**4. Implement the `WifiSpeedTestListener` interface and override its methods. (An example below shows a new class with overriding methods but you could implement the interface at MainActivity or somewhere else).**
<pre>
import com.speedchecker.android.sdk.Public.WifiSpeedTestListener;

public class WifiSpeedTestCallbacks implements WifiSpeedTestListener {

   @Override
   public void onTestStarted() {
      //your code here
   }

   @Override
   public void onPingStarted() {
      //your code here
   }

   //… other methods here
}
</pre>

**5. Set the implemented interface.**
<pre>
SpeedcheckerSDK.WifiSpeedTest.setOnWifiSpeedTestListener(new WifiSpeedTestCallbacks());
OR
SpeedcheckerSDK.WifiSpeedTest.setOnWifiSpeedTestListener(this);
</pre>

**6. Start Speed test.**
<pre>SpeedcheckerSDK.WifiSpeedTest.startTest(this);</pre>

**7. That's it!**