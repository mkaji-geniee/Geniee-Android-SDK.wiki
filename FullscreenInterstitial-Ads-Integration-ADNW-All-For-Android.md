## 全アドネットワークの一括実装

全画面インタースティシャル広告のメディエーション設定をするための、全アドネットワーク一括実装手順を記載します。 スタートアップガイドや全画面インタースティシャル広告の実装については、以下の実装手順を参照して下さい。<br>
[スタートアップ](Install-Android-SDK)<br>
[全画面インタースティシャル広告の実装](FullscreenInterstitial-Ads-Integration-For-Android)


実装手順:

1. Mavenでライブラリを導入する
2. 手動でライブラリを導入する
3. マニフェストファイルの記述

## Mavenでライブラリを導入する(推奨)
1. Geniee Adapter SDK のダウンロード

	- 以下の URL から Geniee Android SDK をダウンロードします。
	 **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**
	 
	- 必要な`FullscreenInterstitial-Adnws-Android-SDK`については、営業担当者にご確認ください。

1. `Project>build.gradle`の`allprojects>repositories`に以下を追加します。

 ```
	allprojects {
		repositories {
			jcenter()        	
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
			//Zucks SDK
			maven {
			    url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/'
			}
		}
	}
    
 ```
    
2. `Module>build.gradle`の`dependencies`に以下を追加します。

 ```
    dependencies {
    	implementation fileTree(include: ['*.jar'], dir: 'libs')
    	implementation 'com.android.support.constraint:constraint-layout:1.1.3'
	    
    	// Geniee
    	implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter:1.0.0'
    	// Nend
    	implementation 'com.android.support:cardview-v7:26.1.0'
    }
    
 ```

3. 実装例

- Project>build.gradle

 ```
	allprojects {
		repositories {
			google()
			jcenter()
			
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
			//Zucks SDK
			maven {
			    url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/'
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
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter:1.0.0'

	    
	    // Nend
	    implementation 'com.android.support:cardview-v7:26.1.0'
    }
 ```
 

## 手動でライブラリを導入する
`Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。


<details><summary>手動導入手順はこちら</summary>

### Geniee Adapter SDK のダウンロード

以下の URL から Geniee Android SDK をダウンロードします。

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

`手動でライブラリを導入する`で必要な`RewardVideo-Adnws-Android-SDK`については、営業担当者にご確認ください。

### Localライブラリの配置

1. Geniee Android SDK を解凍します。

2. プロジェクトにGNSFullscreenInterstitialAdapterを追加します。
  - `libs` フォルダーが存在しない場合、必要に応じて作成します。
  - `libs` フォルダに`GNSFullscreenInterstitialAdapter`フォルダ配下の以下ファイルをコピーします。
  
	    - GNSFullscreenInterstitialAdapter-AppLovin-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Maio-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Nend-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Zucks-1.0.0.jar

	    
  - `libs` フォルダに`FullscreenInterstitial-Adnws-Android-SDK`フォルダ配下の以下ファイルをコピーします。
  
	    - applovin-sdk-8.1.0.jar
	    - maio-1.1.6.aar
	    - nend-sdk-5.0.2.aar
	    - ZucksAdNetworkSDK-4.6.1.jar
	    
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
  	  
  - `Module/build.gradle`の`android`と`dependencies`に追加します。

		 
  	  ```
		android {
			sourceSets {
			    main {
			        jniLibs.srcDirs = ['libs']
			    }
			}
		}
			
		dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
			implementation 'com.android.support:appcompat-v7:27.1.1'
			implementation 'com.android.support.constraint:constraint-layout:1.1.3'
			    
			// Maio AAR integration
			implementation(name: 'maio-1.1.6', ext: 'aar')
			 
			// Nend
			implementation(name:'nend-sdk-5.0.2', ext:'aar')
			implementation 'com.android.support:cardview-v7:26.1.0'
				
		    // Vungle Optional Google Play Services
		    implementation 'com.google.android.gms:play-services-location:15.0.1'
		}
  	  ```
	    
</details>


## マニフェストファイルの記述
マニフェストファイル AndroidManifest.xml に必要情報を記述します。

1. AppLovinのキー入力
    - AppLovinを使用する場合、`YOUR_APPLOVIN_SDK_KEY_HERE`に指定されているキーを入力して下さい。

		```
		<meta-data
		        android:name="applovin.sdk.key"
		        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
			
		```
	
    - `Applovin key`は営業担当者に確認してください。


2. `Mavenでライブラリを導入する`の手順を実行した場合、この手順は実行する必要はありません。
	
	
	<details><summary>手動導入手順はこちら</summary>
	
    - マニフェストファイルの`<application>`にSDKが使用するアクティビティの情報を記述します。
			    
		```
	    <!-- AppLovin -->
	    <activity android:name="com.applovin.adview.AppLovinInterstitialActivity" android:configChanges="orientation|screenSize"/>
	    <activity android:name="com.applovin.adview.AppLovinConfirmationActivity" android:configChanges="orientation|screenSize"/>
	    <meta-data
	        android:name="applovin.sdk.key"
	        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
		```
	
	
	</details>

