Welcome to the IOS_M_SDK_1.3.0-English-Version- wiki!
###Mobvista SDk M

###V1.3.0

The "M" version of MobvistaSDK.
    
## In This Version:
* 1.Native ads. The M-SDK gives you access to an ad's individual assets so you can lay them out the way you want to
* 2.AppWall.With one click of the entrance image, the App Wall will show automatically
* 3.Integrated with Facebook's advertising of native
* 4.Integrated with Applovin video ads, Integrated with NativeX video ads
* 5.RewardVideo, provide reward video ad format, which will display full-screen video ads. It will notice developers about the content of rewards when the video dismissed.
* **6.The iOS Version should be 7 or above**
* 7.Using M-SDK will make your app size 1MB larger; 2MB larger if both the M-SDK and the Facebook SDK are integrated
* 8.After the test, the final IPA will be 1.4MB larger if both the M-SDK and the Applovin SDK are integrated; 1.4MB larger if both the M-SDK and the NativeX SDK are integrated


## Preparation
* 1.Import the jar packages below to the libs of your project
* 2.Add dependent system library as below:
* `CoreGraphics.framework`
* `Foundation.framework`
* `UIKit.framework`
* `libsqlite3.tbd` (`libsqlite3.dylib` if Xcode Version is under 7)
* `libz.tbd` (`libz.dylib` if Xcode Version is under 7)
* `AdSupport.framwork`
* `StoreKit.framewrok`
* `QuartzCore.framework`
* `CoreLocation.framework`
* `CoreTelephony.framework`
* `MobileCoreServices.framework`
* `Accelerate.framework`
* `SystemConfiguration.framework` **FaceBook Special added**
* `FBAudienceNetwork.framework` (for Facebook Ads)
* `CoreMotion.framework`(for Facebook Ads)
* `AVFoundation.framework`(for Facebook Ads)
* `CoreMedia.framework`(for Facebook Ads) **NativeX Special added**
* `MediaPlayer.framework`(for NativeX Ads)
* `MessageUI.framework`(for NativeX Ads)
* `CoreMedia.framework`(for NativeX Ads) **Applovin Special added**

**Note：Facebook SDK Integration Guideline: https://developers.facebook.com/docs/audience-network/getting-started?locale=en_US**
 
* 3.In the "Build Settings" tab of your project,find the "ther Linker Flags" button and add a flag:`-ObjC`. Please note it's case sensitive.

* 4.Because of the "App Transport Security" in iOS9,you have to modify the `info.plist` of your project to allow http connection:
* Add an `NSAPPTransportSecurity` Dictionary in the `info.plist`;add an Boolean called `NSAllowArbitraryLoads` and set the value to `Yes`
    
    
## Notes For Facebook SDK Integration
**The iOS version should be 7 or above to use Facebook SDK**

## SDK Initialization
* 1.In the `- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions` method in AppDelegate,call the init-method：
* `[[MVSDK sharedInstance] setAppID:@"appID” ApiKey:@“apiKey”]`; AppID and ApiKey are available on [M-Portal](http://mmonetization.com)
* The SDK will get the configuration information from server while initializing


## Native Ads Integration
* 1.Make sure the SDK has already been initialized
* 2.`#import <MVSDK/MVNativeAdManager.h>`
    `#import <MVSDK/MVNativeScrollView.h>`(for frame ads)
    `#import <MVSDK/MVTemplate.h>`(for frame ads)
* 3.Use the method of MVNativeAdManager as follows<br/>
For native ads：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                    forNumAdsRequested:(NSUInteger)numAdsRequested
              presentingViewController:(nullable UIViewController *)viewController;`<br/>
For template ads：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                    supportedTemplates:(nullable NSArray *)templates
                        autoCacheImage:(BOOL)autoCacheImage
                            adCategory:(MVAdCategory)adCategory
              presentingViewController:(nullable UIViewController *)viewController
;`<br/>
For frame ads：`- (nonnull instancetype)initWithUnitID:(nonnull NSString *)unitId
                         fbPlacementId:(nullable NSString *)fbPlacementId
                              frameNum:(NSUInteger)frameNum
                    supportedTemplates:(nullable NSArray *)templates
                        autoCacheImage:(BOOL)autoCacheImage
                            adCategory:(MVAdCategory)adCategory
              presentingViewController:(nullable UIViewController *)viewController;`<br/>
For frame ads,you should add `#import <MVSDK/MVTemplate.h>`，`supportedTemplates` is the array of suport template you need，each template has its own `adnum` for its `MVAdTemplateType`,and get the value of `- (void)loadAds` through callback of the delegate.
* 4.Use the method of MVSDK as follows <br/>
For native ads：`- (void)preloadNativeAdsWithUnitId:(nonnull NSString *)unitId fbPlacementId:(nullable NSString *)fbPlacementId forNumAdsRequested:(NSUInteger)numAdsRequested;`<br/>
For template ads：`- (void)preloadNativeAdsWithUnitId:(nonnull NSString *)unitId
                     fbPlacementId:(nullable NSString *)fbPlacementId
                supportedTemplates:(nullable NSArray *)templates
                    autoCacheImage:(BOOL)autoCacheImage
                        adCategory:(MVAdCategory)adCategory;`<br/>
For frame ads：`- (void)preloadNativeFramesWithUnitId:(nonnull NSString *)unitId
                        fbPlacementId:(nullable NSString *)fbPlacementId
              supportedFrameTemplates:(nullable NSArray *)templates
                       autoCacheImage:(BOOL)autoCacheImage
                           adCategory:(MVAdCategory)adCategory
                             frameNum:(NSUInteger)frameNum;`<br/>
For frame ads,you should add `#import <MVSDK/MVTemplate.h>`，`supportedTemplates` is the array of suport template you need，each template has its own `adnum` for its `MVAdTemplateType`.
* 5.Register the ads view to SDK by calling the `- (void)registerViewForInteraction:(nonnull UIView *)view withCampaign:(nonnull MVCampaign )campaign` method or `- (void)registerViewForInteraction:(nonnull UIView *)view withClickableViews:(nonnull NSArray *)clickableViews withCampaign:(nonnull MVCampaign *)campaign` to regist more then one view when you get the ads data,the ad will show when the view is clicked
* 6.Call `- (void)unregisterView:(nonnull UIView *)view` method if you want to terminate the bound of view and ad
* 7.The `FBAudienceNetwork.framework` is mandatory for Facebook Ads. The SDK will request Facebook ads if Facebook has been configured on the [M-Portal](http://mmonetization.com/unit) and the SDK will convert the Facebook ads data to `MVCampaign` data structure.
    
* **Sample：**
```objective-c
//Init MVNativeAdManager
//For native ads
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id forNumAdsRequested:num presentingViewController:self];
adManager.delegate = self;

//For template ads
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id supportedTemplates:temArr autoCacheImage:YES adCategory:0 presentingViewController:self];
adManager.delegate = self;

//For frame ads
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
MVNativeAdManager *adManager = [[MVNativeAdManager alloc] initWithUnitID:unit_native fbPlacementId:fb_id frameNum:2 supportedTemplates:temArr autoCacheImage:YES adCategory:0 presentingViewController:self];
adManager.delegate = self;


//prelaod
//For native ads
[[MVSDK sharedInstance] preloadNativeAdsWithUnitId:unit_native fbPlacementId:fb_id forNumAdsRequested:num];

//For template ads
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
[[MVSDK sharedInstance] preloadNativeAdsWithUnitId:unit_native fbPlacementId:fb_id supportedTemplates:temArr autoCacheImage:YES adCategory:0];

//For frame ads
MVTemplate *template1 = [MVTemplate templateWithType:MVAD_TEMPLATE_BIG_IMAGE adsNum:1];
MVTemplate *template2 = [MVTemplate templateWithType:MVAD_TEMPLATE_ONLY_ICON adsNum:10];
NSArray *temArr = @[template1, template2];
[[MVSDK sharedInstance] preloadNativeFramesWithUnitId:unit_native fbPlacementId:fb_id supportedFrameTemplates:temArr autoCacheImage:YES adCategory:0 frameNum:10];

//The delegate for frame ads 
1）Call `setDataList` when you get the data to show in MVNativeFrameScrollView：
- (void)nativeFramesLoaded:(NSArray *)nativeFrames
{
    [self.nativeScrollView setDataList:nativeFrames];
}
- (void)nativeFramesFailedToLoadWithError:(NSError *)error
{
    [self log:[NSString stringWithFormat:@"Failed to load frame ads, error:%@", error.domain]];
}

2）The delegate for MVNativeFrameScrollView(for frame ads)：
- (void)customFrameViewWithSuperView:(nonnull UIView *)superView nativeFrame:(nonnull MVFrame *)nativeFrame atIndex:(NSUInteger)index
{
    //Custom the view for return data in each Frame
}

//laod
[adManager loadAds];

//register ads View
[adManager registerViewForInteraction:self.nativeDemoView withCampaign:self.currentAd];

//unregister ads view
[adManager unregisterView:self.nativeDemoView];
```

## Appwall Integration
* 1.Make sure the SDK has already been initialized
* 2.`#import <MVSDK/MVWallAdManager.h>`
* 3.Init `MVWallAdManager`
* 4.Call `- (void)preloadAppWallAdsWithUnitId:(nonnull NSString *)unitId` method in MVSDK to preload ads data
* 5.Set the entrance image by calling `- (void)loadWallIconToView:(nonnull UIView *)view withIconImage:(nonnull UIImage *)image` method.The view you send can be null and the SDK will handle the entrance image and red dot of the App Wall entrance. You can also appoint a tag for the subview in the view you sent to SDK thus the SDK will replace the entrance image and also take control of the red dot on the entrance image. For Example: If you set the tag of one subview in view as`TAG_IMAGEVIEW`，SDK will take this subview as the view of entrance image; If you set the tag of another subview in view as`TAG_REDVIEW`,SDK will take this subview as the view of red dot.
* 6.The UI of AppWall can be customized through a series of APIs
* 7.If the `MVWallAdManager` has been created as temporary variable, the memory occupied by `MVWallAdManager` will be cleared when the view which has already loaded the AppWall entrance is destroyed. 
* 8.If the `MVWallAdManager` has been created as permanent variable, the `retain count` of `MVWallAdManager` will add `1`when the entrance has been loaded to the view and minus `1` when the view is destroyed. 
* **Sample：**
```objective-c
//Init MVNativeAdManager by modalview
MVWallAdManager *adManager = [[MVWallAdManager alloc] initWithUnitID:unitid_wall presentingViewController:self];

//Init MVNativeAdManager by push
MVWallAdManager *adManager = [[MVWallAdManager alloc] initWithUnitID:unitid_wall withNavigationController:self];

//Preload
[[MVSDK sharedInstance] preloadAppWallAdsWithUnitId:unitid_wall];

//Set view as entrance of App Wall
[adManager loadWallIconToView:self.appWallView withDefaultIconImage:[UIImage imageNamed:@"appwall-icon.jpg"]];

//Customize App Wall UI
[adManager setAppWallTitle:@"YOYOYO" titleColor:customWhiteColor];
[adManager setAppWallNavBarTintColor:ColorFromRGB(121, 112, 206)];
```
**## MVCampaign Data Structure**
* @property (nonatomic, copy  ) NSString       *adId;//Offerid
* @property (nonatomic, copy  ) NSString       *packageName;//appid of this application in AppStore
* @property (nonatomic, copy  ) NSString       *appName;//Name of this application
* @property (nonatomic, copy  ) NSString       *appDesc;//Description of this application
* @property (nonatomic, copy  ) NSString       *appSize;//Size of this application
* @property (nonatomic, copy  ) NSString       *iconUrl;//Logo URL of this application
* @property (nonatomic, copy  ) NSString       *imageUrl;//image(1200x627) URL of this application
* @property (nonatomic, copy  ) NSString       *adCall;//text on Call-to-Action button
* @property (nonatomic, assign) MVAdSourceType type;//ad source
* @property (nonatomic, assign) double      timestamp;//timestamp

## RewardVideo Integration
* 1.Make sure the SDK has already been initialized
* 2.`#import <MVSDK/MVRewardAdManager.h> #import <MVSDK/MVRewardAdInfo.h>`
* 3.Init MVRewardAdManager, using `+ (nonnull instancetype)sharedInstance`
* 4.Call `- (void)loadVideo:(nonnull NSString *)unitId delegate:(nullable id <MVRewardAdLoadDelegate>)delegate` method in MVSDK to request video ads
* 5.Check whether there is a reward video ready to play by calling `- (BOOL)isVideoReadyToPlay:(nonnull NSString *)unitId` method, if YES please display the video ad using `- (void)showVideo:(nonnull NSString *)unitId withRewardId:(nonnull NSString *)rewardId delegate:(nullable id <MVRewardAdShowDelegate>)delegate viewController:(nonnull UIViewController*)viewController`, if NO you should give up this opportunity to display the ad.
* 6.Get reward information(MVRewardAdInfo) by MVRewardAdShowDelegate `- (void)onVideoAdDismissed:(nullable NSString *)unitId withConverted:(BOOL)converted withRewardInfo:(nullable MVRewardAdInfo *)rewardInfo` Get reward detail by MVRewardAdInfo.

* **Sample：**
```
//Load Video
- (IBAction)loadVideoButtonAction:(id)sender
{
    [self log:@"Reward video is loading"];
    
    [[MVRewardAdManager sharedInstance] loadVideo:KRewardUnitID delegate:self];
}

//Check isReady before you show a reward video
    if ([[MVRewardAdManager sharedInstance] isVideoReadyToPlay:KRewardUnitID]) {
        [self log:@"Show reward video ad"];
        
//Show Video
        [[MVRewardAdManager sharedInstance] showVideo:KRewardUnitID withRewardId:KRewardID delegate:self viewController:self];
    }
    else {
        //We will help you to load automatically when isReady is NO
        
        [self log:[NSString stringWithFormat:@"No ad to show"]];
    }

```