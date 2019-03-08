## Vungleの実装

全画面インタースティシャル広告のメディエーション設定をするための、Vungleの実装手順を記載します。
スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)<br>
[全画面インタースティシャル広告の実装](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/FullscreenInterstitial-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述

## Mavenでライブラリを導入する(推奨)

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

	```
	allprojects {
		repositories {
	      	google()     	
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
			}
			// VungleSDK
			maven { 
				url 'https://jitpack.io' 
			}
		}
	}	
	```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
    	// Geniee
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Vungle:2.0.0'
		// Vungle Optional Google Play Services
	    implementation 'com.google.android.gms:play-services-location:15.0.1'
	   
    }
 ```

3. 実装例

- Project>build.gradle

	```
	allprojects {
		repositories {
	      	google()     	
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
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
	    // Google SDK
       implementation 'com.android.support:appcompat-v7:26.1.0'
       implementation 'com.android.support.constraint:constraint-layout:1.1.1'
       implementation 'com.google.android.gms:play-services-ads:15.0.1'
   	   
       // Geniee
       implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.1' // GenieeSDK
       implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Vungle:2.0.0'
       
   		// Vungle Optional Google Play Services
       implementation 'com.google.android.gms:play-services-location:15.0.1'
    }
 ```

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>
### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

`手動でライブラリを導入する`で必要な`FullscreenInterstitial-Adnws-Android-SDK`については、営業担当者にご確認ください。

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSFullscreenInterstitialAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNSFullscreenInterstitialAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNSFullscreenInterstitialAdapter-Vungle-2.0.0.jar
  - `libs` フォルダに`FullscreenInterstitial-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。<br>
  	    
            - VNG-moat-mobile-app-kit-2.2.0.jar
	    - converter-gson-2.2.0.jar
	    - fetch-1.1.5.jar
	    - gson-2.7.jar
	    - logging-interceptor-3.7.0.jar
	    - okhttp-3.7.0.jar
	    - okio-1.12.0.jar
	    - retrofit-2.2.0.jar
	    - vungle-android-sdk-6.3.17.jar
  	    
  - `Project/build.gradle`の`allprojects> repositories`に追加します。

  
  	  ```
	    allprojects {
		    repositories {
		        flatDir {
		            dirs 'libs'
		        }
		    }
		 }
  	  ```
  - `Module/build.gradle`の`dependencies`に追加します。

	    ```    	
	    dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
			implementation 'com.android.support.constraint:constraint-layout:1.0.2'
		}
	    ```


</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>

1. SDKが使用する情報を記述します。	
    - マニフェストファイルの`<application>`にSDKが使用するアクティビティの情報を記述します。
		
		```
		<!--Vungle Activities-->
		 <activity
		  android:name="com.vungle.warren.ui.VungleActivity"
		  android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
		  android:launchMode="singleTop"
		  android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
		 <activity
		  android:name="com.vungle.warren.ui.VungleFlexViewActivity"
		  android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
		  android:hardwareAccelerated="true"
		  android:launchMode="singleTop"
		  android:theme="@android:style/Theme.Translucent.NoTitleBar" />
		```
	

    - マニフェストファイルにSDKが使用するパーミッションを記述します。

		
		```
		<!--Vungle Required Permissions-->
		 <uses-permission android:name="android.permission.INTERNET" />
		 <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
		 <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
		
		 <!--Optional Permissions-->
		 <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
		```
</details>
