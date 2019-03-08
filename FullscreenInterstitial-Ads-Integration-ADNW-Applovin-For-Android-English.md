## Implementation of AppLovin

Describe the AppLovin implementation procedure for mediation setting of FullscreenInterstitial advertisement.
For implementation of the startup guide and FullscreenInterstitial advertisement, refer to the following implementation procedure. <br>
[[Startup|The-Introduction-of-Advertising-SDK-English]]<br>
[[Implementation of FullscreenInterstitial advertisement|FullscreenInterstitial-Ads-Integration-For-Android-English]]


Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven(recommended)

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.

 ```
allprojects {
	repositories {
		jcenter()
		// GenieeSDK
		maven { 
			url "https://github.com/geniee-ssp/Geniee-Android-SDK/raw/master/repository" 
		}
	}
}
 ```
    
2. Add the following to `dependencies` of `Module>build.gradle`.

 ```
    dependencies {	
    	// Geniee
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-AppLovin:1.0.0'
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
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.0' // GenieeSDK
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-AppLovin:1.0.0'
    }
 ```

## Manually install libraries

If you followed the `Introducing libraries in Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

Please check with your sales representative for `Fullscreen Interstitial- Adnws - Android - SDK` required for` manually installing libraries `.

### Placing the Local Library

1. Unzip Geniee Android SDK.

2. Add GNSFullscreenInterstitialAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSFullscreenInterstitialAdapter` folder to the `libs` folder. <br>
	    - GNSFullscreenInterstitialAdapter-AppLovin-1.0.0.jar
  - Copy the following files under the `FullscreenInterstitialo-Adnws-Android-SDK` folder to the `libs` folder. <br>
	    - applovin-sdk-8.1.0.jar
  - Add it to `dependencies` of `Module/build.gradle`.

	```   	
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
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
	    ```
    
	</details>
