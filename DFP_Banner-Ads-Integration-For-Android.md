## DFPバナーメディエーションの実装（DFP配下でGenieeのバナーを配信する）


DFPのメディエーション機能を使用することで、Geniee SDKのバナーをDFPから配信することができます。

## 実装準備
バナー広告では、以下の実装準備が必要です。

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
	
	* DFPバナーメディエーションを実施する場合、Geniee SDKはバージョン3.2.1以上である必要があります。 
	
## DFPバナーメディエーション用SDKの実装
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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPBannerMediationAdapter:5.1.2.0'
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
	    implementation 'jp.co.geniee.gnaddfprewardmediationadapter:GNAdDFPBannerMediationAdapter:5.1.2.0'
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
  - `libs` フォルダに`GNAdDFPBannerMediationAdapter`フォルダ配下の以下ファイルをコピーします。<br>
	    - GNAdDFPBannerMediationAdapter-5.1.2.0.jar

  - `Module/build.gradle`の`dependencies`に追加します。

	```
	dependencies {
		implementation fileTree(include: ['*.jar'], dir: 'libs')
	}
	```

</details>

## DFPバナー広告の実装
DFPの管理画面でメディエーション設定したバナーのUnitIDで呼び出すことで、DFPのメディエーションすることが可能です。<br>
DFPのバナーの実装方法については、以下のサイトを参考にしてください。<br>
[https://developers.google.com/ad-manager/mobile-ads-sdk/android/banner](https://developers.google.com/ad-manager/mobile-ads-sdk/android/banner)
