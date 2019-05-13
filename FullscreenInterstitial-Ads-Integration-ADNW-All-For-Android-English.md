## Bulk implementation of all ad networks


Describe the procedure for bulk implementation of all ad networks for mediation setting of fullscreen interstitial advertisement.
For implementation of the startup guide and fullscreen interstitial advertisement, refer to the following implementation procedure. <br>
[[Startup|The-Introduction-of-Advertising-SDK-English]]<br>
[[Implementation of FullscreenInterstitial advertisement|FullscreenInterstitial-Ads-Integration-For-Android-English]]


Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven(recommended)
1. Download Geniee Adapter SDK

	- Download Geniee Android SDK from the following URL.
	 **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**
	- For the necessary `FullscreenInterstitial-Adnws-Android-SDK` please contact your sales representative.

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.
		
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
    
2. Add the following to `dependencies` of `Module>build.gradle`.

	```
	dependencies {	
	    implementation fileTree(include: ['*.jar'], dir: 'libs')
	    implementation 'com.android.support.constraint:constraint-layout:1.1.1'
	    
	    // Geniee
	       implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter:2.0.0'
	    
	    // Nend
	    implementation 'com.android.support:recyclerview-v7:26.1.0'
	    implementation 'com.android.support:cardview-v7:26.1.0'
		
	    // Vungle Optional Google Play Services
	    implementation 'com.google.android.gms:play-services-location:15.0.1'
	    // Vungle Optional Google Play Services
       implementation 'com.google.android.gms:play-services-location:15.0.1'
	}
	    
	```

3. Implementation example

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
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter:1.0.0'
	    // Nend
	    implementation 'com.android.support:cardview-v7:26.1.0'
	    // Vungle Optional Google Play Services
       implementation 'com.google.android.gms:play-services-location:15.0.1'
    }
 	```
 
## Manually install libraries

If you followed the `Introducing libraries in Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

Please check with your sales representative for `FullscreenInterstitial-Adnws-Android-SDK` required for` manually installing libraries `.

### Placing the Local Library

1. Unzip Geniee Android SDK.

2. Add GNSFullscreenInterstitialAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSFullscreenInterstitialAdapter ` folder to the `libs` folder. <br>
  
	    - GNSFullscreenInterstitialAdapter-AppLovin-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Maio-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Nend-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Zucks-1.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Vungle-2.0.0.jar
	    - GNSFullscreenInterstitialAdapter-UnityAds-2.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Tapjoy-2.0.0.jar
	    - GNSFullscreenInterstitialAdapter-Imobile-2.0.0.jar

	   
  - Copy the following files under the `RewardVideo-Adnws-Android-SDK` folder to the `libs` folder. <br>
  
	    - applovin-sdk-8.1.0.jar
	    - maio-1.1.6.aar
	    - nend-sdk-5.0.2.aar
	    - ZucksAdNetworkSDK-4.6.1.jar
	    - tapjoyconnectlibrary-12.0.0.jar
	    - unity-ads-2.3.0.aar
	    - VNG-moat-mobile-app-kit-2.2.0.jar
	    - converter-gson-2.2.0.jar
	    - fetch-1.1.5.jar
	    - gson-2.7.jar
	    - logging-interceptor-3.7.0.jar
	    - okhttp-3.7.0.jar
	    - okio-1.12.0.jar
	    - retrofit-2.2.0.jar
	    - vungle-android-sdk-6.3.17.jar
	    - imobileSdkAds.jar
	    
  - Add it to `allprojects>repositories` in `Project/build.gradle`.

  	  ```
		allprojects {
		    repositories {
		        flatDir {
		            dirs 'libs'
		        }
		    }
		 }
  	  ```

  - Add it to `android` and `dependencies` of `Module/build.gradle`.
		
			 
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
			implementation 'com.android.support.constraint:constraint-layout:1.1.2'
			    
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


## Description of manifest file
Write the necessary information in the manifest file AndroidManifest.xml.

1. Enter the AppLovin key

    - To use AppLovin, enter the key specified in `YOUR_APPLOVIN_SDK_KEY_HERE`.

		```
		<application>
			<meta-data
			        android:name="applovin.sdk.key"
			        android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
		</application>
			
		```
	
2. If you followed the procedure `Installing libraries with Maven`, you do not need to perform this step.
	
	
	<details><summary>Manual introduction procedure here</summary>
	
    - Describe the activity information used by the SDK in `<application>` in the manifest file.
	    
	    ```
		<!-- AppLovin -->
		<activity android:name="com.applovin.adview.AppLovinInterstitialActivity" android:configChanges="orientation|screenSize"/>
		<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" android:configChanges="orientation|screenSize"/>
		<meta-data
			android:name="applovin.sdk.key"
			android:value="YOUR_APPLOVIN_SDK_KEY_HERE" />
			
			
		<!-- Tapjoy -->
		<activity
		    android:name="com.tapjoy.TJAdUnitActivity"
		    android:configChanges="orientation|keyboardHidden|screenSize"
		    android:hardwareAccelerated="true"
		    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
		<activity
		    android:name="com.tapjoy.mraid.view.ActionHandler"
		    android:configChanges="orientation|keyboardHidden|screenSize" />
		<activity
		    android:name="com.tapjoy.mraid.view.Browser"
		    android:configChanges="orientation|keyboardHidden|screenSize" />
		<activity
		    android:name="com.tapjoy.TJContentActivity"
		    android:configChanges="orientation|keyboardHidden|screenSize"
		    android:theme="@android:style/Theme.Translucent.NoTitleBar"
		    android:hardwareAccelerated="true" />
		    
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
		  	
		  <!--Vungle Required Permissions-->
		  <uses-permission android:name="android.permission.INTERNET" />
		  <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
		  <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
		
		  <!--Optional Permissions-->
		  <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
	    ```
    
	</details>
