## Please note that wi-fi speed test is not part of the free version


Setup &quot;Wi-fi speed test&quot; module

1. Check &quot;SpeedChecker Android SDK: main instruction&quot; documentation.

2. Initialize SpeedcheckerSDK inside the main activity (_onCreate()_).

_@Override_

_public void onCreate() {_

_super.onCreate();_

_**SpeedcheckerSDK.init(this);**_

_}_

3. To get more accurate test results, please ask Location permission (we ask _ACCESS\_COARSE\_LOCATION_ and _ACCESS\_FINE\_LOCATION_ permissions).

_**SpeedcheckerSDK.askPermissions(this);**_

4. Implement the &quot;_WifiSpeedTestListener&quot;_ interface and override its methods. (An example below shows new class with overriding methods but you could implement the interface at MainActivity or somewhere else)

_ **import com.speedchecker.android.sdk.Public.WifiSpeedTestListener;** _

_ **public class WifiSpeedTestCallbacks implements WifiSpeedTestListener {** _

_ **@Override** _

_**public void onTestStarted() {**_

_ **//your code here** _

_ **}** _

_ **@Override** _

_**public void onPingStarted() {**_

_ **//your code here** _

_ **}** _

_ **//… other methods here** _

_ **}** _

5. Set implemented interface.

_**SpeedcheckerSDK.WifiSpeedTest.setOnWifiSpeedTestListener(new WifiSpeedTestCallbacks());**_

_OR_

_**SpeedcheckerSDK.WifiSpeedTest.setOnWifiSpeedTestListener(this);**_

6. Start Speed test.

_**SpeedcheckerSDK.WifiSpeedTest.startTest(this);**_
