## Implementation of Tapjoy

Describe the Tapjoy implementation procedure for mediation setting of FullscreenInterstitial advertisement.
For implementation of the startup guide and FullscreenInterstitial advertisement, refer to the following implementation procedure. <br>
[[Startup|The-Introduction-of-Advertising-SDK-English]]<br>
[[Implementation of FullscreenInterstitial advertisement| FullscreenInterstitial-Ads-Integration-For-Android-English]]

Implementation procedure:

1. Introducing libraries in Maven
2. Manually install the library
3. Writing the manifest file

## Introducing libraries in Maven(recommended)

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.

	```
	allprojects {
		repositories {
	      	google()     	
			// GenieeSDK
			maven { 
				url 'https://raw.github.com/geniee-ssp/Geniee-Android-SDK/master/repository' 
			}
			// Tapjoy SDK
			maven {
				name "Tapjoy's maven repo"
				url "https://tapjoy.bintray.com/maven"
			}
		}
	}
	```
    
2. Add the following to `dependencies` of `Module>build.gradle`.

	```
    dependencies {
	    // Geniee
        implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Tapjoy:2.0.0'
	  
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
			// Tapjoy SDK
			maven {
				name "Tapjoy's maven repo"
				url "https://tapjoy.bintray.com/maven"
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
	    implementation 'jp.co.geniee.gnadsdk:GNAdSDK:5.1.2' // GenieeSDK
	    implementation 'jp.co.geniee.gnsfullscreeninterstitialadapter:GNSFullscreenInterstitialAdapter-Tapjoy:2.0.0'
    }
 ```

## Manually install libraries

If you followed the `Introducing libraries in Maven` procedure, you do not need to do this step.


<details><summary>Manual introduction procedure here</summary>

### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

Please check with your sales representative for `Fullscreen Interstitial - Adnws - Android - SDK` required for` manually installing libraries `.

### Placing the Local Library

1. Unzip Geniee Android SDK.

2. Add GNSFullscreenInterstitialAdapter to the project.
  - If the `libs` folder does not exist, create it as necessary.
  - Copy the following files under the `GNSFullscreenInterstitialAdapter` folder to the `libs` folder. <br>
  
	    - GNSFullscreenInterstitialAdapter-Tapjoy-2.0.0.jar
  - Copy the following files under the `FullscreenInterstitial-Adnws-Android-SDK` folder to the `libs` folder. <br>
  	    - tapjoyconnectlibrary-12.0.0.jar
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
  - Add it to `dependencies` of `Module/build.gradle`.

  	  ```   	
	    dependencies {
			implementation fileTree(include: ['*.jar'], dir: 'libs')
    		implementation 'com.android.support.constraint:constraint-layout:1.0.2'
		}
  	  ```


</details>

## Description of manifest file
Write the necessary information in the manifest file AndroidManifest.xml.

1. If you followed the procedure `Installing libraries with Maven`, you do not need to perform this step.
	
	
	<details><summary>Manual introduction procedure here</summary>
	
    - Describe the activity information used by the SDK in `<application>` in the manifest file.
	    
	    ```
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
	    ```
    
	</details>
