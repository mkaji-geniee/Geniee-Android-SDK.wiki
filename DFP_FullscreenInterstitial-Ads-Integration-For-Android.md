## DFP全画面インタースティシャルメディエーションの実装（DFP配下でGenieeの全画面インタースティシャルを配信する）


DFPのメディエーション機能を使用することで、Geniee SDKの全画面インタースティシャルをDFPから配信することができます。

## 実装準備
全画面インタースティシャル広告では、以下の実装準備が必要です。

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
	
- AndroidManifest.xml

	AndroidManifest.xmlに以下のパーミッションを設定して下さい。
	
	```
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
	```
	
- 各アドネットワーク用SDKとアダプター
	
	DFPのメディエーション機能とGeniee SDKを使用して配信する、アドネットワーク毎のSDKの設定とアダプターの設定が必要です。<br>
	全アドネットワークを一括で設定するには、以下リンクの導入方法を参照して下さい。<br>
	[全アドネットワークの一括実装](FullscreenInterstitial-Ads-Integration-ADNW-All-For-Android)
	<br>

		
	また、アドネットワークを個別で利用するには、以下よりアドネットワークのリンクを選択して、導入方法を参照して下さい。

	| アドネットワーク　　　　　　　　　　　　　 | 検証済みバージョン　　　　|
	|:-----------|------------:|
	| [maio](FullscreenInterstitial-Ads-Integration-ADNW-Maio-For-Android) | 1.1.6 |
	| [AppLovin](FullscreenInterstitial-Ads-Integration-ADNW-Applovin-For-Android) | 8.1.0 | 
	| [Nend](FullscreenInterstitial-Ads-Integration-ADNW-Nend-For-Android) | 5.0.2 | 
	| [Zucks](FullscreenInterstitial-Ads-Integration-ADNW-Zucks-For-Android) | 4.6.1 |
	| [Tapjoy](FullscreenInterstitial-Ads-Integration-ADNW-Tapjoy-For-Android) | 12.0.0 |
	| [UnityAds](FullscreenInterstitial-Ads-Integration-ADNW-UnityAds-For-Android) | 2.3.0 |
	| [Vungle](FullscreenInterstitial-Ads-Integration-ADNW-Vungle-For-Android) | 6.3.17 |
	| [Imobile](FullscreenInterstitial-Ads-Integration-ADNW-Imobile-For-Android) | 2.0.20 |
	
## DFP全画面インタースティシャルメディエーション用SDKの実装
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
	    implementation 'jp.co.geniee.gnaddfpfullscreeninterstitialmediationadapter:GNAdDFPFullscreenInterstitialMediationAdapter:5.1.2.0'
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
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.2' // GenieeSDK
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter:2.0.0'
	    implementation 'jp.co.geniee.gnaddfpfullscreeninterstitialmediationadapter:GNAdDFPFullscreenInterstitialMediationAdapter:5.1.2.0'
	    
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

2. プロジェクトにGNSFullscreenInterstitialAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNAdDFPFullscreenInterstitialMediationAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNAdDFPFullscreenInterstitialMediationAdapter-5.1.2.0.jar

  - `Module/build.gradle`の`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## DFP全画面インタースティシャル広告の実装
DFPの管理画面でメディエーション設定した全画面インタースティシャルのUnitIDで呼び出すことで、DFPのメディエーションすることが可能です。<br>
DFPの全画面インタースティシャルの実装方法については、以下のサイトを参考にしてください。<br>
[https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial](https://developers.google.com/ad-manager/mobile-ads-sdk/android/interstitial)

## DFP全画面インタースティシャル広告がNo fillとなる場合の対応
DFPの全画面インタースティシャルがLoad失敗になった場合に、Geniee SDKを呼び出すことで、広告の空き枠を防ぐことができます。実装手順は以下の通りです。

1. Geniee SDKの`GNSFullscreenInterstitialAd`をインポートします。

    ```
	import jp.co.geniee.gnadsdk.common.GNSException;
	import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAd;
	import jp.co.geniee.gnadsdk.fullscreeninterstitial.GNSFullscreenInterstitialAdListener;
    ```

2. Geniee SDKの`GNSFullscreenInterstitialAd`のインスタンスを`ZoneID`を指定して作成します。

	```
   private PublisherInterstitialAd mPublisherInterstitialAd;
   private GNSFullscreenInterstitialAd mGNSFullscreenInterstitialAd;

   setContentView(R.layout.activity_main);
   mPublisherInterstitialAd = new PublisherInterstitialAd(this);
   mGNSFullscreenInterstitialAd = new GNSFullscreenInterstitialAd("YOUR_SSP_APP_ID", MainActivity.this);
	```
		
3. Geniee SDKの`GNSFullscreenInterstitialAdListener `インタフェースを実装します。

	```
	mGNSFullscreenInterstitialAd.setFullscreenInterstitialAdListener(new GNSFullscreenInterstitialAdListener() {
	   @Override
	   public void fullscreenInterstitialAdDidReceiveAd() {
	       Log.i("GNSFullscreen", "全画面インステ広告ロード成功。");
	   }
	   @Override
	   public void fullscreenInterstitialAdWillPresentScreen(String adName) {
	       Log.i("GNSFullscreen", "全画面インステを表示した。(" + adName + ")");
	   }
	   @Override
	   public void fullscreenInterstitialAdDidClose(String adName) {
	       Log.i("GNSFullscreen", "全画面インステが閉じられた。(" + adName + ")");
	   }
	   @Override
	   public void didFailToLoadWithError(GNSException e) {
	       Log.i("GNSFullscreen", "全画面インステ広告ロード失敗。(" + e.getAdnetworkName() +
	       	" Code:" + e.getCode() + " " +
	       	 e.getMessage());
	   }
	});

	```


4. DFPのLoadが失敗した場合に呼び出されるメソッド`onAdFailedToLoad `にGeniee SDK全画面インタースティシャルの`loadRequest`メソッドを実装します。
    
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

	- １つの広告の再生完了後に別の広告を見せる場合、再びロードリクエストを行う必要があります。

5. DFP → Geniee SDKの順で、loadAd/loadRequestが完了しているかを確認し、`show`メソッドで動画を表示します。

    
    ```
        if (mPublisherInterstitialAd.isLoaded()) {
            mPublisherInterstitialAd.show();
        } else if (mGNSFullscreenInterstitialAd != null && mGNSFullscreenInterstitialAd.canShow()) {
            mGNSFullscreenInterstitialAd.show();
        }
       
    ```
	- showは必ずDFPのLoad実行後に実施するようにして下さい。   

6. Activityのライフサイクルを処理のつなぎ込みを実施します。このつなぎ込みは広告の停止や再開の制御に使われます。
    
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


- DFPのライフサイクルイベントのつなぎ込みも必ず実施してください。
- アプリケーション全体で全画面インタースティシャルを使用する場合
mPublisherInterstitialAd.onDestroy()の実装は除外してください。 
mPublisherInterstitialAd.onDestroy()を実装すると全画面インタースティシャル内のデータが破棄されます。
