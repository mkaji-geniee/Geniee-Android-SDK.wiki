## Implementation of DFP video reward mediation (deliver Geniee video reward under DFP)

By using mediation function of DFP, it can distribute video reward of Geniee SDK from DFP. 

## Preparation for implementation
For Video Reward Advertisement, the following implementation preparation is necessary.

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
	
- SDK for each add network and adapters
	
	It is necessary to set the SDK for each ad network and the adapter (`GNSRewardAdapter`) to distribute using Mediation function of DFP and Geniee SDK.<br>
	To set all the ad networks collectively, please refer to the following link introduction method.<br>
	[Bulk Implementation of All Ad Networks](RewardVideo-Ads-Integration-ADNW-All-For-Android-English)
	<br>

		
	Also, in order to use the ad network individually, please select the ad network link from the following and refer to the introduction method.

	| AD Network　　　　　　　　　　　　　 | Verified version　　　　|
	|:-----------|------------:|
	| [maio](RewardVideo-Ads-Integration-ADNW-Maio-For-Android-English) | 1.1.6 |
	| [AppLovin](RewardVideo-Ads-Integration-ADNW-Applovin-For-Android-English) | 8.1.0 | 
	| [Unity Ads](RewardVideo-Ads-Integration-ADNW-UnityAds-For-Android-English) | 2.3.0 | 
	| [AdColony](RewardVideo-Ads-Integration-ADNW-AdColony-For-Android-English) | 3.3.5 | 
	| [CAReward](RewardVideo-Ads-Integration-ADNW-CAReward-For-Android-English) | 2.4.0 | 
	| [Tapjoy](RewardVideo-Ads-Integration-ADNW-Tapjoy-For-Android-English) | 12.0.0 | 
	| [Vungle](RewardVideo-Ads-Integration-ADNW-Vungle-For-Android-English) | 6.3.17 | 
	| [Nend](RewardVideo-Ads-Integration-ADNW-Nend-For-Android-English) | 5.0.2 | 
	| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-Android-English) | playable-1.0.0 | 
	
## Implementation of SDK for DFP Movie Reward Mediation
### When implementing with Maven(Recommend)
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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:5.0.0.0'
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
			// VangleSDK
			maven { 
			    url 'https://jitpack.io' 
			}
			// nendSDK
			maven {
			    url 'http://fan-adn.github.io/nendSDK-Android-lib/library'
			}
			// Maio SDK
			maven{
			    url "https://imobile-maio.github.io/maven"
			}
			//Adcolony SDK
			maven {
			    url  "https://adcolony.bintray.com/AdColony"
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
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.0.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:3.0.0'
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:5.0.0.0'
	    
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

2. Add GNSRewardAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNAdDFPRewardMediationAdapter` folder to the` libs` folder. <br>
	    - GNAdDFPRewardMediationAdapter-5.0.0.0.jar

  - Add to `dependencies` of` Module / build.gradle`.

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## Implementation of DFP video reward advertisement
You can mediate DFP by calling it with the UnitID of the video rewinding mediated in DFP's management screen. <br>
For details on how to implement DFP video reward, please refer to the following site. <br>
[https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video)


## Correspondence when the DFP video reward ad becomes No fill
If DFP's video reward fails to load, you can prevent the vacancy of ads by calling Geniee SDK. The implementation procedure is as follows.

1. Import the `GNSVideoReward` of Geniee SDK.

    ```
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAd;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAdListener;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardData;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardException;
    ```

2. Create an instance of `GNSRewardVideoAd` in Geniee SDK by specifying` ZoneID`.

	```
   private GNSRewardVideoAd mReward;
   private GNSRewardVideoAd mGNReward;

   setContentView(R.layout.activity_main);
   mReward = MobileAds.getRewardedVideoAdInstance(this);
   mGNReward = new GNSRewardVideoAd("YOUR_SSP_APP_ID", MainActivity.this);
	```

3. Implement the Geniee SDK `GNAdVideoListener` interface.

	```
	mReward.setRewardVideoAdListener(new GNSRewardVideoAdListener() {
	   @Override
	   public void rewardVideoAdDidReceiveAd() {
	       Log.i("GNSReward", "Video ad is loading");
	   }
	   @Override
	   public void rewardVideoAdDidStartPlaying(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Video ad playback start(" + data.adName + ")");
	   }
	   @Override
	   public void didRewardUserWithReward(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Give users a reward(" +
	       	data.adName + " " + 
	       	data.amount + data.type + ")");
	   }
	   @Override
	   public void rewardVideoAdDidClose(GNSVideoRewardData data) {
	       Log.i("GNSReward", "Video ad has been closed(" + data.adName + ")");
	   }
	   @Override
	   public void didFailToLoadWithError(GNSVideoRewardException e) {
	       Log.i("GNSReward", "Video ad load failed.(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
	   }
	});

	```

4. Implement the `loadRequest` method of the Geniee SDK RewardVideo on the method` onRewardedVideoAdFailedToLoad `which is invoked if DFP Load fails.

    
    ```
    @Override
        public void onRewardedVideoAdFailedToLoad(int errorCode) {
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
            Log.w(TAG, "onRewardedVideoAdFailedToLoad: RewardVideo loading Failed( Code:" + errorCode + " Massage:" + errorMassage + ")");
                        
            //Geniee SDK Load
            if(mGNReward != null){
                mGNReward.loadRequest();
            }
        }
    ```

	- If you want to show another RewardVideo after the completion of playback of one RewardVideo, you need to make a load request again.

5. Check that loadAd / loadRequest is completed in the order of DFP → Geniee SDK and display the RewardVideo by `show` method.


    
    ```
        if (mReward.isLoaded()) {
            disableButton(mShowBtn);
            mReward.show();
        } else if (mGNReward != null && mGNReward.canShow()) {
            disableButton(mShowBtn);
            mGNReward.show();
        }
       
    ```
	- Please be sure to execute show after loading DFP.

6. Grant the user with the Geniee SDK callback method didRewardUserWithReward.


	```
	@Override
    public void didRewardUserWithReward(GNSVideoRewardData data) {
      Log.i("GNSReward", "Video ad load failed.(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
    }
	```
	
	- To maximize revenue with Genie's RewardVideo Advertisement it is important to remunerate RewardVideo viewers. The GNSAdReward method contains the following items:

		- reward.type: Set reward type in SSP
		- reward.amount: setting reward amount at SSP

7. We will link the activity life cycle to the process. This stitching is used to control stop and restart of advertisements.
    
    ```
	 @Override
    protected void onStart() {
        super.onStart();
        if (mGNReward != null) {
            mGNReward.onStart();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        if (mReward != null) {
            mReward.resume(this);
        }
        if (mGNReward != null) {
            mGNReward.onResume();
        }
    }

    @Override
    protected void onPause() {
        if (mReward != null) {
            mReward.pause(this);
        }
        if (mGNReward != null) {
            mGNReward.onPause();
        }
        super.onPause();
    }

    @Override
    protected void onStop() {
        if (mGNReward != null) {
            mGNReward.onStop();
        }
        super.onStop();
    }


    @Override
    protected void onDestroy() {
        if (mReward != null) {
            mReward.destroy(this);
        }
        if (mGNReward != null) {
            mGNReward.onDestroy();
        }
        super.onDestroy();
    }
    ```

- Also be sure to link DFP life cycle events.
- When using video rewind for the whole application
Please exclude the implementation of mReward.onDestroy ().
Implementing mReward.onDestroy () destroys the data in the video reward.

