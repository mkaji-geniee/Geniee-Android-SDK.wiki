## ## Implementation of DFP banner mediation (delivering Geniee banner under DFP)

By using mediation function of DFP, you can distribute Geniee SDK banner from DFP.

## Preparation for implementation
For banner advertisement, the following mounting preparation is necessary.

- Google Play Services SDK
To use the Geniee ad SDK, you must install the Google Play Services SDK.
The Google Play Services SDK installation procedure is as follows.

1. Add the following to `dependencies` of `Module> build.gradle`.

 ```
    dependencies {
        implementation 'com.google.android.gms:play-services-ads:15.0.1'
    }
 ```
 
- If you have already installed the Google Play Services SDK, no addition is required.

	- Google Developers Official Site [Setting Up Google Play Services] (https://developers.google.com/android/guides/setup)

	- Make sure that it is added to `Dependencies` of` Project Structure`.

- Geniee SDK

	From the start guide below, you need to install Geniee SDK (`GNAdSDK`) in the application.
	[Start Guide] (The-Introduction-of-Advertising-SDK-English)

	* When implementing DFP banner mediation, the Geniee SDK must be version 3.2.1 or higher.

	
## Implementation of SDK for DFP banner mediation
### When implementing with Maven(Recommend)

1. Add the following to `allprojects>repositories` in `Project>build.gradle`.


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
    
2. Add the following to `dependencies` of `Module> build.gradle`.

	```
    dependencies {
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPBannerMediationAdapter:5.1.1.0'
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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPBannerMediationAdapter:5.1.1.0'
    }
	```

# Introduce libraries manually
If you followed the `Installing libraries with Maven` procedure, you do not need to do this step.

<details><summary>Manual introduction procedure here</summary>
### Download Geniee Adapter SDK

Download Geniee Android SDK from the following URL.

- **[Geniee-Android-SDK](https://github.com/geniee-ssp/Geniee-Android-SDK/releases)**

### Placing the Local Library

1. Extract Geniee Android SDK.

2. Add GNSRewardAdapter to the project.
	- If the `libs` folder does not exist, create it as necessary.
	- Copy the following files under the `GNAdDFPBannerMediationAdapter` folder to the` libs` folder. <br>
	- GNAdDFPBannerMediationAdapter-5.1.1.0.jar

	- Add to `dependencies` of` Module/build.gradle`.	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## Implementation of DFP banner advertisement
It is possible to mediate DFP by calling with the UnitID of the banner set up as mediation in DFP management screen. <br>
For details on how to implement DFP's banner, refer to the following site. <br>
[https://developers.google.com/ad-manager/mobile-ads-sdk/android/banner](https://developers.google.com/ad-manager/mobile-ads-sdk/android/banner)
