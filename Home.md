Welcome to the RxKotlinStarter-Quick-N-Fast wiki!

# Known issue:
1. Gradle shows "Failed to resolve: com.google.android:android:x.y.z" for latest Android Studio 3.0 Canary Preview. 

**Simple Fix:** exclude google module from **ANY** Anko dependenc(ies). For example:
```gradle
compile("org.jetbrains.anko:anko:$anko_version") {
        exclude group: 'com.google.android', module: 'android'
    }
``` 

# Remarks:
* For any issue, please create an issue
* For any new feature, please create pull request or open an issue.
I will response back ASAP
