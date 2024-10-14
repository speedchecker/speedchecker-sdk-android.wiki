Please read the main instructions in [readme file](https://github.com/speedchecker/speedchecker-sdk-android)

Proguard rules: 

-keep class com.speedchecker.android.sdk.** { *; }

-keep class retrofit2.** { *; }

-keep class com.squareup.okhttp.** { *; }

-keep interface com.squareup.okhttp.** { *; }

-keep class okhttp3.** { *; }

-keep interface okhttp3.** { *; }

-dontwarn org.bouncycastle.jsse.BCSSLParameters

-dontwarn org.bouncycastle.jsse.BCSSLSocket

-dontwarn org.bouncycastle.jsse.provider.BouncyCastleJsseProvider

-dontwarn org.conscrypt.Conscrypt$Version

-dontwarn org.conscrypt.Conscrypt

-dontwarn org.conscrypt.ConscryptHostnameVerifier

-dontwarn org.openjsse.javax.net.ssl.SSLParameters

-dontwarn org.openjsse.javax.net.ssl.SSLSocket

-dontwarn org.openjsse.net.ssl.OpenJSSE


Further information about our SDK:

[API documentation](https://github.com/speedchecker/speedchecker-sdk-android/wiki/API-documentation)

[WiFi speed test instructions](https://github.com/speedchecker/speedchecker-sdk-android/wiki/Wi-fi-speed-test-instructions)

[Privacy & Consent](https://github.com/speedchecker/speedchecker-sdk-android/wiki/Privacy-&-consent)