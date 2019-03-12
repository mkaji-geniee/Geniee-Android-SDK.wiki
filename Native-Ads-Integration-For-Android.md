## Android ネイティブ広告の実装
ネイティブ広告では、完成した広告レイアウトを提供するのではなく、広告コンテンツ(部品)を提供することにより、オリジナルデザインで広告を配信する事ができます。タイトルや説明テキスト、アイコンなど、好きなデザインで配信する事が可能です。
広告インプレッション、広告クリックのトラッキングは、広告SDKで処理します。

## 実装準備
ネイティブ広告の実装準備は、下記スタートガイドから行ってください。  
Geniee SDK をプロジェクトにインストールする必要があります。  
[スタートガイド](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

## クラスとイベントリスナー
Android ネイティブ広告配信には、下記クラスを使用します。
- GNNativeAdRequest 非同期でネイティブ広告を取得するためのクラス
- GNNativeAd ネイティブ広告の情報を提供するためのクラス
- GNNativeAdRequestListener ネイティブ広告のロード結果を受け取るためのイベントリスナー

## SDK初期化
アプリのグローバルでSDK初期化します。

1. グローバルでSDK初期化します。  
    (例：アプリ起動時初期化をします。)
    ```java
    import android.app.Application;
    import jp.co.geniee.gnadsdk.common.GNAdSDK;

    public class MyApplication extends Application {
        GNAdSDK gnadsdk = null;
        @Override
        public void onCreate() {
            GNAdSDK gnadsdk = GNAdSDK.getInstatnce(getApplicationContext());
            gnadsdk.init();
        }
    }
    ```

## ネイティブ広告の取得

0. SDK をプロジェクトに追加します。[スタートガイド](https://github.com/geniee-ssp/Geniee-Android-SDK/wiki/Install-Android-SDK)

1. `GNNativeAd`をインポートします。
    ```java
    import jp.co.geniee.sdk.ads.nativead.GNNativeAd;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequest;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;
    ```


2. `GNNativeAdRequest`の変数を宣言します。
    ```java
    GNNativeAdRequest nativeAdRequest;
    ```

3. `GNNativeAdRequest` のインスタンスを初期化します。
  - 初期化 API  
    ```
    public GNNativeAdRequest(Context context, String zoneids)
    ```
  - 初期化 API の使用例  
    ```
    nativeAdRequest = new GNNativeAdRequest(this, "YOUR_SSP_APP_ID");
    ```  
  - 複数広告表示 初期化 API の使用例
    ```
    nativeAdRequest = new GNNativeAdRequest(this, "YOUR_SSP_APP_ID,YOUR_SSP_APP_ID2,YOUR_SSP_APP_ID3,...");
    ```  

thisパラメータは、アプリのContextを設定します。  
`YOUR_SSP_APP_ID` は、Geniee内での枠の管理IDを設定します。

4. `GNNativeAdRequestListener`のコールバック関数を実装し、
ネイティブ広告ロードイベントの結果を受け取ります。

    ```java
    GNNativeAdRequestListener nativeListener = new GNNativeAdRequestListener() {
        @Override
        public void onNativeAdsLoaded(GNNativeAd[] nativeAds) {
        }
        @Override
        public void onNativeAdsFailedToLoad(GNSException e) {
        }
        @Override
        public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
            return false;
        }
    };
    ```
受信したネイティブ広告`GNNativeAd`は、配列の`nativeAds`引数で渡されます。  
複数ネイティブ広告の振り分け処理には、`GNNativeAd`の`zoneID`情報で行います。  
`GNNativeAdRequest` 初期化時、APP_IDを１つ指定した場合、配列`nativeAds`の要素数は1個になります。

5. `GNNativeAdRequestListener`イベントリスナーをnativeAdRequestにセットします。
    ```java
    nativeAdRequest.setAdListener(nativeListener);
    ```

6. ネイティブ広告をロードします。
 - 単一広告取得する場合は下記メソッドで広告をロードして下さい
    ```java
    nativeAdRequest.loadAds(this);
    ```
 - 複数広告を取得する場合は下記メソッドで広告をロードして下さい
   ```java
   nativeAdRequest.multiLoadAds(this);
   ```
thisパラメータは、アプリのContextを設定します。

- ListActivity の実装例：
    ```java
    import jp.co.geniee.sdk.ads.nativead.GNNativeAd;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequest;
    import jp.co.geniee.sdk.ads.nativead.GNNativeAdRequestListener;
    import jp.co.geniee.gnadsdk.common.GNAdLogger;

    public class NativeAdSampleActivity extends ListActivity {
        private GNNativeAdRequest nativeAdRequest;

        private GNNativeAdRequestListener nativeListener = new GNNativeAdRequestListener() {
            @Override
            public void onNativeAdsLoaded(GNNativeAd[] nativeAds) {
                for (final GNNativeAd ad : nativeAds) {
                    queueAds.enqueue(ad);
                }
            }

            @Override
            public void onNativeAdsFailedToLoad(GNSException e) {
                Log.w(TAG, "onNativeAdsFailedToLoad Err " + e.getCode() + ":" + e.getMessage());
            }

            @Override
            public boolean onShouldStartInternalBrowserWithClick(String landingURL) {
                Log.i(TAG, "onShouldStartInternalBrowserWithClick : " + landingURL);
                return false;
            }
        };
        @Override
        public void onCreate(Bundle savedInstanceState) {
            nativeAdRequest = new GNNativeAdRequest(this, "YOUR_SSP_APP_ID");
            nativeAdRequest.setAdListener(nativeListener);
            //nativeAdRequest.setGeoLocationEnable(true);
            if (zoneId.split(",").length > 1) {
                nativeAdRequest.multiLoadAds(this);
            } else {
                nativeAdRequest.loadAds(this);
            }
        }
    }
    ```

## ネイティブ広告のレンダリング

受信したネイティブ広告の情報に基づいて、ネイティブ広告をレンダリングします。
- 情報データの型は、`GNNativeAd`クラスの定義を参照します。
- 情報データ（ String 型）の値が未設定の場合、`""`となります。
- 情報データ（int、double型）の値が未設定の場合、`0`となります。

    |  プロパティ名       |   型   |  内容               |
    |-----------------|-------|--------------------------|
    zoneID | String | Geniee内での枠の管理ID
    advertiser | String | 広告主の名前
    title | String | feed広告のタイトル
    description | String | 広告説明
    cta | String | call to actionの文言
    icon_aspectRatio | double | icon画像の横縦比
    icon_url | String | icon画像のURL
    icon_height | int | icon画像の高さ
    icon_width | int | icon画像の幅
    screenshots_aspectRatio | double | screenshot画像の横縦比
    screenshots_url | String | screenshot画像のURL
    screenshots_height | int | screenshot画像の高さ
    screenshots_width | int | screenshot画像の幅
    app_appName | String | アプリの名前
    app_appid | String | アプリのID(ios:数値、Android:パッケージ)
    app_rating | double | アプリの評価
    app_storeURL | String | アプリのストアのURL
    app_targetAge | String | アプリの対象年齢
    optout_text | String | オプトアウト情報
    optout_image_url | String | オプトアウト画像URL
    optout_url | String | オプトアウトページURL

- ListActivity の実装例：
管理画面に下記ネイティブ広告の情報を設定した場合
    - title
    - description
    - icon image URL
    ```java
    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        ViewHolder holder;

        Object cell = getItem(position);
        //SDK: Rendering NativeAd content
        if (cell instanceof GNNativeAd) {
            holder.textView.setText(((GNNativeAd)cell).title);
            holder.imageView.setTag(((GNNativeAd)cell).icon_url);
            new ImageGetTask(holder.imageView, ((GNNativeAd)cell).icon_url).execute();
            //SDK: Report impression
            ((GNNativeAd)cell).onTrackingImpression();
        } else {
            // GNNativeAd以外のセルの表示処理
        }
        return convertView;
    }
    ```

- 広告オプトアウトの表示
広告を表示する際にoptoutを表示して下さい。
オプトアウト変数はGNNativeAdインスタンスからアクセス可能です。

|  プロパティ名       |   型   |  内容               |
|-----------------|-------|--------------------------|
 optout_text | String | オプトアウト情報
 optout_image_url | String | オプトアウト画像URL
 optout_url | String | オプトアウトページURL

サンプルコード
```java
String optout_text = nativeAd.optout_text;
String optout_image_url = nativeAd.optout_image_url;
String optout_url = nativeAd.optout_url;
```
- 広告のオプトアウトのクリック

「optout_url」内容が設定した場合、オプトアウトの文字、画像がクリックされた際に、「optout_url」を外部ブラウザで実行して下さい。
広告にオプトアウト情報が設定されていない場合はoptout_url が空で返却される場合があります。

- ListActivity 実装例のイメージ

    ![image](images/native-ads-sample.png)

## ネイティブ広告のインプレッション報告

- ネイティブ広告がロードされた時、広告のインプレッションを報告します。
- インプレッション報告済みのネイティブ広告に対して、再度報告ができません。
- 新しい広告表示には、ネイティブ広告を再取得する必要があります。

    ```java
    nativeAd.onTrackingImpression();
    ```

## ネイティブ広告のクリックトラッキング

- ネイティブ広告がクリックされた時、広告のランディングページを外部ブラウザで起動します。

    ```java
    nativeAd.onTrackingClick();
    ```

- ListActivity の実装例：
    ```java
    @Override
    public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
        ListView listView = (ListView)parent;
        Object cell = listView.getItemAtPosition(position);
        if (cell instanceof GNNativeAd) {
            //SDK: Report click
            ((GNNativeAd)cell).onTrackingClick();
        }
    }
    ```

## クリックのランディングページ画面遷移の制御

広告のランディングページは、デフォルトで外部ブラウザで起動しますが、  
`GNNativeAdRequestListener`のコールバック関数を実装し、  
ランディングページのURLを使ってアプリ内ブラウザで起動することが可能です。  
また、関数の戻り値によって、外部ブラウザの起動を制御します。  
`true` を返した場合、アプリ側`landingURL` をリクエストする必要があります。
- false 外部ブラウザを起動します。
- true 外部ブラウザを起動しません。

    ```java
    public boolean onShouldStartInternalBrowserWithClick(String landingURL)
    ```

## ネイティブ広告の再取得

- 新しい広告表示には、ネイティブ広告を再取得する必要があります。

    - 単一広告取得する場合は下記メソッドで広告をロードして下さい
    ```java
    nativeAdRequest.loadAds(this);
    ```
 - 複数広告を取得する場合は下記メソッドで広告をロードして下さい
   ```java
   nativeAdRequest.multiLoadAds(this);
   ```
thisパラメータは、アプリのContextを設定します。

## 動画ネイティブ広告
管理画面よりNative Ad設定情報で動画を許可するoptionを追加することで動画ネイティブ広告を取得することがでます。

### クラスとイベントリスナー
Android 動画ネイティブ広告では、従来のクラスに追加して下記動画プレイヤークラスを使用します。
- GNSNativeVideoPlayerListener 動画ネイティブプレイヤーのロード結果を受け取るためのイベントリスナー
- GNSNativeVideoPlayerView 動画ネイティブプレイヤーViewを提供するためのクラス

### 動画ネイティブ広告判定
動画ネイティブ広告を表示する際はGNNativeAdインスタンスからhasVideoContent()を使って動画判定をして下さい。

|  メソッド       |   戻り型   |  内容               |
|-----------------|-------|--------------------------|
 hasVideoContent() | boolean | 動画広告保有判定

   ```java
   public void onNativeAdsLoaded(GNNativeAd[] nativeAds) {
       for (final GNNativeAd ad : nativeAds) {
           Log.i(TAG, ad.hasVideoContent());
       }
   }
   ```

### 動画ネイティブ実装方法

1. `GNSNativeVideoPlayerView`と`GNSNativeVideoPlayerListener`をインポートします。
    ```java
    import jp.co.geniee.sdk.ads.nativead.GNSNativeVideoPlayerListener;
    import jp.co.geniee.sdk.ads.nativead.GNSNativeVideoPlayerView;
    ```

2. `GNSNativeVideoPlayerView` のインスタンスの生成とView追加

  - NativeAdからの生成例
    ```java
    GNSNativeVideoPlayerView videoView = ((GNNativeAd)ad).getVideoView();
    containerView.AddView(videoView);
    ```

  - 新規での生成例
    ```java
    GNSNativeVideoPlayerView videoView = new GNSNativeVideoPlayerView(this);
    containerView.AddView(videoView);
    ```

  - レイアウトから呼び出す例
    ```java
    GNSNativeVideoPlayerView videoPlayerView = findViewById(R.id.videoPlayerView);
    ```
    ```xml
    <jp.co.geniee.sdk.ads.nativead.GNSNativeVideoPlayerView
        android:id="@+id/videoPlayerView"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
    ```


3. クリックで画面遷させるためにActivity連携をします。
    ```java
    videoView.setActivity(this);
    ```
thisパラメータは、アプリのContextを設定します。

4. ライフサイクル連携をします。

    ```java
    @Override
    protected void onResume() {
        super.onResume();
        if (videoView != null) {
            videoView.resume();
        }
    }
    @Override
    protected void onPause() {
        super.onPause();
        if (videoView != null) {
            videoView.pause();
        }
    }

    @Override
    protected void onDestroy() {
        // 他画面でvideoViewを使わない場合は以下記述ください
        if (videoView != null) {
            videoView.remove();
        }
        super.onDestroy();
    }
    ```


5. `GNSNativeVideoPlayerListener`のコールバック関数を実装し、
動画ネイティブプレイヤーイベントの結果を受け取ります。
    ```java
    GNSNativeVideoPlayerListener nativeVideoPlayerListener = new GNSNativeVideoPlayerListener() {
        // Sent when an video ad request succeeded.
        @Override
        public void onVideoReceiveSetting(GNSNativeVideoPlayerView videoView) {
            Log.i(TAG, "onVideoReceiveSetting videoView.isReady()=" + videoView.isReady());
            if (videoView.isReady()) {
                videoView.show();
                Log.i(TAG, "onVideoReceiveSetting videoView.show");
            }
        }
        // Sent when an video ad request failed.
        // (Network Connection Unavailable, Frequency capping, Out of ad stock)
        @Override
        public void onVideoFailWithError(GNSNativeVideoPlayerView videoView, GNSException e) {
            Log.w(TAG, "Err:" + e.getCode() + " " + e.getMessage()));
        }
        // When playback of video ad is started
        @Override
        public void onVideoStartPlaying(GNSNativeVideoPlayerView videoView) {
            Log.i(TAG, "Ad started playing.");
        }
        // When playback of video ad is completed
        @Override
        public void onVideoPlayComplete(GNSNativeVideoPlayerView videoView) {
            Log.i(TAG, "Ad finished playing.");
        }
     };
    ```
複数ネイティブ広告の振り分け処理には、ロード完了の第一引数の`GNSNativeVideoPlayerView`情報で行います。

6. `GNSNativeVideoPlayerListener`イベントリスナーをVideoViewにセットします。
    ```java
    videoView.setListener(nativeVideoPlayerListener);
    ```

7. `GNNativeAd`を設定し動画のリクエストをします。
- `GNNativeAd`から`GNSNativeVideoPlayerView`を生成した場合(2 NativeAdからの生成例)は以下でリクエストできます。
    ```java
    videoView.load();
    ```
- 新規で`GNSNativeVideoPlayerView`を生成した場合(2 新規での生成例)は、`GNNativeAd`を引数に設定し動画をリクエストをします。
    ```java
    videoView.load((GNNativeAd)ad);
    ```

8. 動画の準備ができれば動画準備完了判定と動画開始を実行します。
    ```java
    @Override
    public void onVideoReceiveSetting(GNSNativeVideoPlayerView videoView) {
        // 動画準備完了判定
        if (videoView.isReady()) {
            // 動画再生開始
            videoView.show();
        }
    }
    ```

9. オプションで以下値を取得できます。
    ```java
    // videoViewの開放
    videoView.remove();
    // mute設定
    setMuted(true);
    // mute設定取得
    getMuted(); // true or false, defaul true
    // muteボタン表示状態設定
    setVisibilityMuteButton(true);
    // muteボタン表示状態取得
    getVisibilityMuteButton(); // true or false, defaul true
    // プログレスバー表示状態設定
    setVisibilityProgressbar(true);
    // プログレスバー表示状態取得
    getVisibilityProgressbar(); // true or false, default true
    // 動画の横幅取得
    int width = getMediaFileWidth(); // 1600
    // 動画の縦幅取得
    int height = getMediaFileHeight(); // 900
    // 動画のアスペクト比取得
    float aspect = getMediaFileAspect(); // 1.777..
    // 動画の総秒数取得
    float duration = getDuration(); // 30.000
    // 現在の再生秒数取得
    float currentPosition = getCurrentPosition(); // 15.000
    // 再生中判定
    isPlaying(); // true or false
    ```

### 端末回転時でも引続き動画を再生する方法
- AndroidManifestのActivityに以下のようにandroid:configChanges="orientation|screenSize"属性を追加します。
    ```java
    <activity
        android:name=".MainActivity"
        android:configChanges="orientation|screenSize">
    ```
- Activityに以下メソッドを追加します。
    ```java
    @Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);
        final Handler handler = new Handler();
        handler.post(new Runnable() {
            @Override
            public void run() {
                if (videoView != null) {
                    videoView.getLayoutParams().height = (int) (videoView.getWidth() / videoView.getMediaFileAspect());
                }
            }
        });
    }
    ```
### 動画の自動再生停止について
動画ネイティブについては以下のように動画面積が端末コンテンツ表示面積の割合によって再生停止します。
スクロールによって割合が変化したタイミングや、別アプリに切り替えたタイミングで再生停止されます。
- 動画再生条件・・・動画面積が端末コンテンツ表示面積の50%以上のとき
- 動画停止条件・・・動画面積が端末コンテンツ表示面積の50%未満のとき

### 複数動画について
- 動画表示についてはメモリ負荷を理由に1画面に1つをメモリ推奨しております。
- 不要となった動画インスタンスは開放を推奨しております。

### 動画広告のレギュレーション
動画広告についてadvertiserとoptout-urlの表示は
必ず行ってください。
アプリの特性上、表示させたくないなどの理由がある場合は
Geniee担当者にご相談ください。

