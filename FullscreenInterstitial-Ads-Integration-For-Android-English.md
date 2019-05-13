## Implementation of FullscreenInterstitial advertisement

Full screen interstitial advertisement is a full page advertisement displayed when the screen is switched by operation of the application, screen transition, etc. By displaying advertisements on screen transition, visibility of users can be improved.
You can also return to the original transition screen by pressing the X button(close button). <br>
In GenieeSDK, mediation function displays FullscreenInterstitial advertisement of each ad network.

## Preparation for implementation
For FullscreenInterstitial Advertisement, the following implementation preparation is necessary.


- Geniee SDK

	From the start guide below, you need to install Geniee SDK (`GNAdSDK`) in the application. 
	[StartGuide](Install-Android-SDK-English)
		
- Each Ad Network SDK and adapter
	
	For fullscreen interstitial, it is necessary to set the SDK for each ad network and the adapter . <br>
	To set all the ad networks collectively, please refer to the following link introduction method. <br>
	[Bulk Implementation of All Ad Networks] (FullscreenInterstitial-Ads-Integration-ADNW-All-For-Android-English)
			
	Also, in order to use the ad network individually, please select the ad network link from the following and refer to the introduction method.
	
	
	| AD Network　　　　　　　　　　　　　 | Verified version　　　　|
	|:-----------|------------:|
	| [maio](FullscreenInterstitial-Ads-Integration-ADNW-Maio-For-Android-English) | 1.1.6 |
	| [AppLovin](FullscreenInterstitial-Ads-Integration-ADNW-Applovin-For-Android-English) | 8.1.0 | 
	| [Nend](FullscreenInterstitial-Ads-Integration-ADNW-Nend-For-Android-English) | 5.0.2 | 
	| [Zucks](FullscreenInterstitial-Ads-Integration-ADNW-Zucks-For-Android-English) | 4.6.1 | 

## Classes and Interfaces
For Android fullscreen ad serving, we use the following classes.

- GNSFullscreenInterstitialAd Get fullscreen interstitial advertisement asynchronously, display class
- GNSFullscreenInterstitialAdListener Fullscreen interstitial advertisement Interface for loading, playing,  terminating

## Implementation of FullscreenInterstitial reward advertisement


1. Import `GNSFullscreenInterstitialAd`.


    ```
	import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAd;
	import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAdListener;
	import jp.co.geniee.gnadsdk.common.GNSException;
    ```

2. Create an instance of `GNSFullscreenInterstitialAd` with` ZoneID`.

	```
   private GNSFullscreenInterstitialAd mFullscreenInterstitial;

   setContentView(R.layout.activity_main);
   mFullscreenInterstitial = new GNSFullscreenInterstitialAd("YOUR_SSP_APP_ID", MainActivity.this);
	```
	

3. Implement the `GNSFullscreenInterstitialAdListener` interface.

	```
	mFullscreenInterstitial.setFullscreenInterstitialAdListener(new GNSFullscreenInterstitialAdListener() {
	   @Override
	   public void fullscreenInterstitialAdDidReceiveAd() {
	       Log.i("GNSFullscreen", "Fullscreen ad load success");
	   }
	   @Override
	   public void fullscreenInterstitialAdWillPresentScreen(String adName) {
	       Log.i("GNSFullscreen", "Fullscreen ad showing (" + adName + ")");
	   }
	   @Override
	   public void fullscreenInterstitialAdDidClose(String adName) {
	       Log.i("GNSFullscreen", "Fullscreen ad has been closed(" + adName + ")");
	   }
	   @Override
	   public void didFailToLoadWithError(GNSVideoRewardException e) {
	       Log.i("GNSFullscreen", "Fulscreen interstitial ad load failed.(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
	   }
	});

	```


4. Implement the `loadRequest` method of fullscreen interstitial.
    
    ```
    mFullscreenInterstitial.loadRequest();
    ```

	- Load requests can take several seconds or more, so please request ads as soon as possible.
	- If you want to show another ad after presented one video, you need to make a load request again.

5. Confirm that `loadRequest` method completed successfully with` canShow` method and show ad with `show` method.

    
    ```
   if (mFullscreenInterstitial.canShow()) {
       mFullscreenInterstitial.show();
   } else {
       Log.i("GNSFullscreen", "Fullscreen interstitial ad is loading");
   }
    ```
    
	- Be sure to perform the show after executing loadRequest.  

6. We will link the activity life cycle to the process. This stitching is used to control stop and restart of advertisements.
    
    ```
	@Override
	protected void onStart() {
	   super.onStart();
	   if (mFullscreenInterstitial != null) {
	       mFullscreenInterstitial.onStart();
	   }
	}
	
	@Override
	protected void onResume() {
	   super.onResume();
	   if (mFullscreenInterstitial != null) {
	       mFullscreenInterstitial.onResume();
	   }
	}
	
	@Override
	protected void onPause() {
	   if (mFullscreenInterstitial != null) {
	       mFullscreenInterstitial.onPause();
	   }
	   super.onPause();
	}
	
	@Override
	protected void onStop() {
	   if (mFullscreenInterstitial != null) {
	       mFullscreenInterstitial.onStop();
	   }
	   super.onStop();
	}
	
	@Override
	protected void onDestroy() {
	   if (mFullscreenInterstitial != null) {
	       mFullscreenInterstitial.onDestroy();
	   }
	   super.onDestroy();
	}
    ```


- When using fullscreen interstitial ad for the whole application
Please exclude the implementation of mFullscreenInterstitial.onDestroy ().
If you implement `mFullscreenInterstitial.onDestroy ()`data of interstitial ad will be destroyed.

## Implementation method to display advertisement with higher unit price than

By displaying advertisements after several tens of seconds from the ad ready event, we may increase unit price.
This is because, when requesting a plurality of advertisements at the same time to prepare the first advertisement, the application side is notified of the preparation completion, and there is a possibility that the advertisement with a higher unit price becomes ready in a few seconds thereafter That is why.
Therefore, by receiving the advertisement acquisition process in advance, it is possible to acquire a higher unit price advertisement.
