## DFP動画リワードメディエーションの実装（DFP配下でGenieeの動画リワードを配信する）


DFPのメディエーション機能を使用することで、Geniee SDKの動画リワードをDFPから配信することができます。

## 実装準備
動画リワード広告では、以下の実装準備が必要です。

- Google Play Services SDK
Geniee 広告SDKを使用するには、Google Play Services SDKを必ず導入する必要があります。
Google Play Services SDKの導入手順は以下の通りです。

1. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
 ```
 
  - Google Play Services SDKを既に導入済み場合、追加は必要ありません。
    - Google Developers公式サイト[Setting Up Google Play Services](https://developers.google.com/android/guides/setup)
    - `Project Structure`の`Dependencies`に追加されていることを確認します。

- Geniee SDK

	下記スタートガイドより、Geniee SDK(`GNAdSDK`) をアプリに導入する必要があります。  
	[スタートガイド](Install-Android-SDK)
	
- 各アドネットワーク用SDKとアダプター
	
	DFPのメディエーション機能とGeniee SDKを使用して配信する、アドネットワーク毎のSDKの設定とアダプター(`GNSRewardAdapter`)の設定が必要です。<br>
	全アドネットワークを一括で設定するには、以下リンクの導入方法を参照して下さい。<br>
	[全アドネットワークの一括実装](RewardVideo-Ads-Integration-ADNW-All-For-Android)
	<br>

		
	また、アドネットワークを個別で利用するには、以下よりアドネットワークのリンクを選択して、導入方法を参照して下さい。

	| アドネットワーク　　　　　　　　　　　　　 | 検証済みバージョン　　　　|
	|:-----------|------------:|
	| [maio](RewardVideo-Ads-Integration-ADNW-Maio-For-Android) | 1.1.6 |
	| [AppLovin](RewardVideo-Ads-Integration-ADNW-Applovin-For-Android) | 8.1.0 | 
	| [Unity Ads](RewardVideo-Ads-Integration-ADNW-UnityAds-For-Android) | 2.3.0 | 
	| [AdColony](RewardVideo-Ads-Integration-ADNW-AdColony-For-Android) | 3.3.5 | 
	| [CAReward](RewardVideo-Ads-Integration-ADNW-CAReward-For-Android) | 2.4.0 | 
	| [Tapjoy](RewardVideo-Ads-Integration-ADNW-Tapjoy-For-Android) | 12.0.0 | 
	| [Vungle](RewardVideo-Ads-Integration-ADNW-Vungle-For-Android) | 6.3.17 | 
	| [Nend](RewardVideo-Ads-Integration-ADNW-Nend-For-Android) | 5.0.2 | 
	| [AMoAd](https://github.com/geniee-ssp/RewardVideo-Ads-Integration-ADNW-Amoad-For-Android) | playable-1.0.0 | 
	
## DFP動画リワードメディエーション用SDKの実装
### Mavenで実装する場合(推奨)
1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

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
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

	```
    dependencies {
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:5.1.2.0'
    }
	```

3. 実装例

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
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.2' // GenieeSDK
	    implementation 'jp.co.geniee.gnsrewardadapter:GNSRewardAdapter:3.0.1'
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPRewardMediationAdapter:5.1.2.0'
	    
	    // Nend
	    implementation 'com.android.support:recyclerview-v7:26.1.0'
	    implementation 'com.android.support:cardview-v7:26.1.0'
		
	    // Vungle
	    implementation 'com.google.android.gms:play-services-gcm:15.0.1'
    }
	```

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>
### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSRewardAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNAdDFPRewardMediationAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNAdDFPRewardMediationAdapter-5.1.2.0.jar

  - `Module/build.gradle`の`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## DFP動画リワード広告の実装
DFPの管理画面でメディエーション設定した動画リワードのUnitIDで呼び出すことで、DFPのメディエーションすることが可能です。<br>
DFPの動画リワードの実装方法については、以下のサイトを参考にしてください。<br>
[https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video](https://developers.google.com/mobile-ads-sdk/docs/dfp/android/rewarded-video)

## DFP動画リワード広告がNo fillとなる場合の対応
DFPの動画リワードがLoad失敗になった場合に、Geniee SDKを呼び出すことで、広告の空き枠を防ぐことができます。実装手順は以下の通りです。

1. Geniee SDKの`GNSVideoReward`をインポートします。

    ```
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAd;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSRewardVideoAdListener;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardData;
	import jp.co.geniee.gnadsdk.rewardvideo.GNSVideoRewardException;
    ```

2. Geniee SDKの`GNSRewardVideoAd`のインスタンスを`ZoneID`を指定して作成します。

	```
   private GNSRewardVideoAd mReward;
   private GNSRewardVideoAd mGNReward;

   setContentView(R.layout.activity_main);
   mReward = MobileAds.getRewardedVideoAdInstance(this);
   mGNReward = new GNSRewardVideoAd("YOUR_SSP_APP_ID", MainActivity.this);
	```
		
3. Geniee SDKの`GNAdVideoListener`インタフェースを実装します。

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


4. DFPのLoadが失敗した場合に呼び出されるメソッド`onRewardedVideoAdFailedToLoad `にGeniee SDK動画リワードの`loadRequest`メソッドを実装します。
    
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

	- １つの動画の再生完了後に別の動画を見せる場合、再びロードリクエストを行う必要があります。

5. DFP → Geniee SDKの順で、loadAd/loadRequestが完了しているかを確認し、`show`メソッドで動画を表示します。

    
    ```
        if (mReward.isLoaded()) {
            mReward.show();
        } else if (mGNReward != null && mGNReward.canShow()) {
            mGNReward.show();
        }
       
    ```
	- showは必ずDFPのLoad実行後に実施するようにして下さい。   

6. Geniee SDKのコールバックメソッドのdidRewardUserWithRewardで、ユーザーに報酬を付与します。

	```
	@Override
    public void didRewardUserWithReward(GNSVideoRewardData data) {
      Log.i("GNSReward", "ユーザにリワードを付与。(" + data.adName + " " + data.amount + data.type + ")"));
    }
	```
	
	- ジーニーの動画リワード広告で収益を最大化するためには、動画視聴者に報酬を与えることが重要です。GNSAdRewardメソッドには以下の項目が含まれます。

		- reward.type：SSPにおける報酬タイプの設定
		- reward.amount：SSPにおける報酬量の設定

7. Activityのライフサイクルを処理のつなぎ込みを実施します。このつなぎ込みは広告の停止や再開の制御に使われます。
    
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


- DFPのライフサイクルイベントのつなぎ込みも必ず実施してください。
- アプリケーション全体で動画リワードを使用する場合
mReward.onDestroy()の実装は除外してください。 
mReward.onDestroy()を実装すると動画リワード内のデータが破棄されます。


