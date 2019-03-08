## Implementation of DFP fullscreen interstitial mediation (deliver Geniee fullscreen interstitial under DFP)

By using mediation function of DFP, it can distribute fullscreen interstitial of Geniee SDK from DFP. 

## Preparation for implementation
For Fullscreen Interstitial Advertisement, the following implementation preparation is necessary.

- Google Play Services SDK
To use the Geniee ad SDK, you must install the Google Play Services SDK.
The Google Play Services SDK installation procedure is as follows.

1. Add the following to `dependencies` of` Module> build.gradle`.

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
 ```

  - If you have already installed the Google Play Services SDK, no addition is required.
    - Google Developers Official Site
[Setting Up Google Play Services](https://developers.google.com/android/guides/setup)
    - Make sure that it is added to `Dependencies` of` Project Structure`.
 
- Geniee SDK

    From the start guide below, you need to install Geniee SDK (`GNAdSDK`) in the application.<br>
[Start Guide](The-Introduction-of-Advertising-SDK-English)
    
- AndroidManifest.xml

    Please set the following permissions to AndroidManifest.xml.
    
    ```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    ```
    
- SDK for each add network and adapters
    
    It is necessary to set the SDK for each ad network and the adapter to distribute using Mediation function of DFP and Geniee SDK.<br>
    To set all the ad networks collectively, please refer to the following link introduction method.<br>
    [Bulk Implementation of All Ad Networks](FullscreenInterstitials-Ads-Integration-ADNW-All-For-Android-English)
    <br>

        
    Also, in order to use the ad network individually, please select the ad network link from the following and refer to the introduction method.

    | Ad Network　　　　　　　　　　　　　 | Verified version　　　　|
    |:-----------|------------:|
    | [maio](FullscreenInterstitial-Ads-Integration-ADNW-Maio-For-Android) | 1.1.6 |
    | [AppLovin](FullscreenInterstitial-Ads-Integration-ADNW-Applovin-For-Android) | 8.1.0 | 
    | [Nend](FullscreenInterstitial-Ads-Integration-ADNW-Nend-For-Android) | 5.0.2 | 
    | [Zucks](FullscreenInterstitial-Ads-Integration-ADNW-Zucks-For-Android) | 4.6.1 | 
    | [Tapjoy](FullscreenInterstitial-Ads-Integration-ADNW-Tapjoy-For-Android-English) | 12.0.0 |
    | [UnityAds](FullscreenInterstitial-Ads-Integration-ADNW-UnityAds-For-Android-English) | 2.3.0 |
    | [Vungle](FullscreenInterstitial-Ads-Integration-ADNW-Vungle-For-Android-English) | 6.3.17 |
    | [i-mobile](FullscreenInterstitial-Ads-Integration-ADNW-Imobile-For-Android-English) | 2.0.20 |

    
## Implementation of SDK for DFP Interstitial Mediation
### When implementing with Maven(recommended)
1.  Add the following to `allprojects> repositories` in` Project> build.gradle`.

    ```
    allprojects {
        repositories {
            // GenieeSDK
            maven { 
                url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
            }
        }
    }
    ```
    
2. Add the following to `dependencies` of` Module> build.gradle`.

    ```
    dependencies {
        implementation 'jp.co.geniee.gnaddfpfullscreeninterstitialmediationadapter:GNAdDFPFullscreenInterstitialMediationAdapter:5.1.1.0'
    }
    ```

3. Implementation example

- Project>build.gradle

    ```
    allprojects {
        repositories {
            jcenter()
            google()            
            // GenieeSDK
            maven { 
                url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository'
            }
            // nendSDK
            maven {
                url 'http://fan-adn.github.io/nendSDK-Android-lib/library'
            }
            // Maio SDK
            maven{
                url "https://imobile-maio.github.io/maven"
            }
            // ZucksSDK
            maven {
                url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/'
            }
            // Tapjoy SDK
            maven {
                url "https://tapjoy.bintray.com/maven"
            }
            // VungleSDK
            maven { 
                url 'https://jitpack.io' 
            }
        }
    }
    ```

- Module>build.gradle

    ```
    dependencies {  
        implementation fileTree(include: ['*.jar'], dir: 'libs')
         // Google SDK
        implementation 'com.android.support:appcompat-v7:26.1.0'
        implementation 'com.android.support.constraint:constraint-layout:1.1.1'
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
        
        // Geniee
        implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.1' // GenieeSDK
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Nend:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Maio:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-AppLovin:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Zucks:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Tapjoy:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-UnityAds:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Vungle:2.0.0'
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Imobile:2.0.0'
        implementation 'jp.co.geniee.gnaddfpfullscreeninterstitialmediationadapter:GNAdDFPFullscreenInterstitialMediationAdapter:5.1.1.0'
        
        // Nend
        implementation 'com.android.support:recyclerview-v7:26.1.0'
        implementation 'com.android.support:cardview-v7:26.1.0'
        
        // Vungle
        implementation 'com.google.android.gms:play-services-gcm:15.0.1'
    }
    ```

## Introduce libraries manually
If it followed the `Installing libraries with Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

###  Placing the Local Library

1. Extract Geniee Android SDK.

2. Add GNSFullscreenInterstitialAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSFullscreenInterstitialAdapter ` folder to the` libs` folder. <br>
        - GNAdDFPFullscreenInterstitialMediationAdapter-5.1.1.0.jar

  - Add to `dependencies` of` Module / build.gradle`.

    ```
    dependencies {
        implementation fileTree(include: ['*.jar'], dir: 'libs')
    }
    ```

</details>

## Implementation of DFP video reward advertisement
You can mediate DFP by calling it with the UnitID of the video rewinding mediated in DFP's management screen. <br>
For details on how to implement DFP fullscreen interstitial, please refer to the following site. <br>
[https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial](https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial)


## Correspondence when the DFP video reward ad becomes No fill
If DFP's interstitial fails to load, you can prevent the vacancy of ads by calling Geniee SDK. The implementation procedure is as follows.

1. Import the `GNSFullscreenInterstitialAd ` of Geniee SDK.

    ```
    import jp.co.geniee.gnadsdk.common.GNSException;
    import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAd;
    import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAdListener;

    ```

2. Create an instance of `GNSFullscreenInterstitialAd ` in Geniee SDK by specifying` ZoneID`.

    ```
   private PublisherInterstitialAd mPublisherInterstitialAd;
   private GNSFullscreenInterstitialAd mGNSFullscreenInterstitialAd;

   setContentView(R.layout.activity_main);
   mPublisherInterstitialAd = new PublisherInterstitialAd(this);
   mGNSFullscreenInterstitialAd = new GNSFullscreenInterstitialAd("YOUR_SSP_APP_ID", MainActivity.this);
    ```

3. Implement the Geniee SDK `GNSFullscreenInterstitialAdListener ` interface.

    ```
    mGNSFullscreenInterstitialAd.setFullscreenInterstitialAdListener(new GNSFullscreenInterstitialAdListener() {
       @Override
       public void fullscreenInterstitialAdDidReceiveAd() {
           Log.i("GNSFullscreen", "Fullscreen interstitial loaded.");
       }
       @Override
       public void fullscreenInterstitialAdWillPresentScreen(String adName) {
           Log.i("GNSFullscreen", "Fullscreen interstitial present.(" + adName + ")");
       }
       @Override
       public void fullscreenInterstitialAdDidClose(String adName) {
           Log.i("GNSFullscreen", "Fullscreen interstitial has been closed(" + adName + ")");
       }
       @Override
       public void didFailToLoadWithError(GNSException e) {
           Log.i("GNSFullscreen", "Fullscreen interstitial load failed。(" + e.getAdnetworkName() +
            " Code:" + e.getCode() + " " +
             e.getMessage());
       }
    });

    ```

4. Implement the `loadRequest` method of the Geniee SDK RewardVideo on the method` onAdFailedToLoad `which is invoked if DFP Load fails.

    
    ```
    @Override
    public void onAdFailedToLoad(int errorCode) {
        String errorMassage = "";
        switch (errorCode){
           case PublisherAdRequest.ERROR_CODE_INTERNAL_ERROR:
               errorMassage = "Something happened internally; for instance, an invalid response was received from the ad server";
               break;
           case PublisherAdRequest.ERROR_CODE_INVALID_REQUEST:
               errorMassage = "The ad request was invalid for instance, the ad unit ID was incorrect";
               break;
           case PublisherAdRequest.ERROR_CODE_NETWORK_ERROR:
               errorMassage = "The ad request was unsuccessful due to network connectivit";
               break;
           case PublisherAdRequest.ERROR_CODE_NO_FILL:
               errorMassage = "The ad request was successful, but no ad was returned due to lack of ad inventory";
               break;
        }
        Log.w(TAG, "onAdFailedToLoad: Interstitial loading Failed( Code:" + errorCode + " Massage:" + errorMassage + ")");
            
        //Geniee SDK Load
        if(mGNSFullscreenInterstitialAd != null){
            mGNSFullscreenInterstitialAd.loadRequest();
        }
    }
    ```

    - If you want to show another interstitial after presented one ad, you need to make a load request again.

5. Check that loadAd / loadRequest is completed in the order of DFP → Geniee SDK and display the FullscreenInterstitial by `show` method.


    
    ```
        if (mPublisherInterstitialAd.isLoaded()) {
            mPublisherInterstitialAd.show();
        } else if (mGNSFullscreenInterstitialAd != null && mGNSFullscreenInterstitialAd.canShow()) {
            mGNSFullscreenInterstitialAd.show();
        }       
    ```
    - Please be sure to execute show after loading DFP.


6. We will link the activity life cycle to the process. This stitching is used to control stop and restart of advertisements.
    
    ```
     @Override
    protected void onStart() {
        super.onStart();
        if (mGNSFullscreenInterstitialAd != null) {
            mGNSFullscreenInterstitialAd.onStart();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (mGNSFullscreenInterstitialAd != null) {
            mGNSFullscreenInterstitialAd.onResume();
        }
    }

    @Override
    protected void onPause() {
        if (mGNSFullscreenInterstitialAd != null) {
            mGNSFullscreenInterstitialAd.onPause();
        }
        super.onPause();
    }

    @Override
    protected void onStop() {
        if (mGNSFullscreenInterstitialAd != null) {
            mGNSFullscreenInterstitialAd.onStop();
        }
        super.onStop();
    }


    @Override
    protected void onDestroy() {
        if (mGNSFullscreenInterstitialAd != null) {
            mGNSFullscreenInterstitialAd.onDestroy();
        }
        super.onDestroy();
    }
    ```

- Also be sure to link DFP life cycle events.
- When using interstitial for the whole application
Please exclude the implementation of mPublisherInterstitialAd.onDestroy().
If you implement mPublisherInterstitialAd.onDestroy() the data of interstitial will be destroyed.

