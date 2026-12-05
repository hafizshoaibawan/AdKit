# AdKit

Shared AdMob + Firebase setup for my iOS apps. Adding this one package brings in:

- Google Mobile Ads (AdMob)
- User Messaging Platform (GDPR consent form)
- Firebase Core, Analytics and Crashlytics
- `AdManager`: banner, interstitial, rewarded and app open ads, consent, tracking permission and "remove ads" support

Requires iOS 16+.

---

## Setup steps (for Claude in Xcode, or by hand)

Do every step in the app that is currently open. Keep all existing code and styling.

### 1. Add the package
Add this package to the app target: `https://github.com/hafizshoaibawan/AdKit`, product **AdKit**.
(Manual: File > Add Package Dependencies > paste the URL.)

### 2. Info.plist
Add these keys (paste as source code: right-click Info.plist > Open As > Source Code):

```xml
<!-- Google's test App ID. Replace it with the real AdMob App ID before release. -->
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
<!-- Firebase Analytics stays off until the tracking prompt is answered; AdKit turns it on. -->
<key>FIREBASE_ANALYTICS_COLLECTION_ENABLED</key>
<false/>
<key>NSUserTrackingUsageDescription</key>
<string>This lets us show you more relevant ads and keep the app free.</string>
<key>SKAdNetworkItems</key>
<array>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>cstr6suwn9.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>4fzdc2evr5.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>2fnua5tdw4.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>ydx93a7ass.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>p78axxw29g.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>v72qych5uu.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>ludvb6z3bs.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>cp8zw746q7.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>3sh42y64q3.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>c6k4g5qg8m.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>s39g8k73mm.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>wg4vff78zm.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>3qy4746246.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>f38h382jlk.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>hs6bdukanm.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>mlmmfzh3r3.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>v4nxqhlyqp.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>wzmmz9fp6w.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>su67r6k2v3.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>yclnxrl5pm.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>t38b2kh725.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>7ug5zh24hu.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>gta9lk7p23.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>vutu7akeur.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>y5ghdn5j9k.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>v9wttpbfk9.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>n38lu8286q.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>47vhws6wlr.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>kbd757ywx3.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>9t245vhmpl.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>a2p9lx4jpn.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>22mmun2rn5.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>44jx6755aq.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>k674qkevps.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>4468km3ulz.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>2u9pt9hc89.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>8s468mfl3y.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>klf5c3l5u5.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>ppxm28t8ap.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>kbmxgpxpgc.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>uw77j35x4d.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>578prtvx9j.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>4dzt52r2t5.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>tl55sbb4fm.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>c3frkrj4fj.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>e5fvkxwrpn.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>8c4e2ghe7u.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>3rd42ekr43.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>97r2b46745.skadnetwork</string>
	</dict>
	<dict>
		<key>SKAdNetworkIdentifier</key>
		<string>3qcr597p9d.skadnetwork</string>
	</dict>
</array>
```

The tracking prompt is required: Apple rejects apps that link AdMob but never show it.
AdKit asks only once the app is active and the consent form has fully closed, asks again
if iOS ignored the request, and starts ads and Analytics only after it is answered.
Before every App Store submission, check on a real device: delete the app, make sure
Settings > Privacy & Security > Tracking > "Allow Apps to Request to Track" is on,
install fresh, and confirm the prompt appears.

### 3. App entry point
In the `@main` App struct:

```swift
import SwiftUI
import AdKit

@main
struct MyApp: App {
    @Environment(\.scenePhase) private var scenePhase

    init() {
        AdManager.shared.configure(
            banner: "YOUR_BANNER_ID",
            interstitial: "YOUR_INTERSTITIAL_ID",
            rewarded: "YOUR_REWARDED_ID",
            appOpen: "YOUR_APP_OPEN_ID"   // or nil to turn app open ads off
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .task { await AdManager.shared.start() }
        }
        .onChange(of: scenePhase) { phase in
            if phase == .active { AdManager.shared.showAppOpenIfAvailable() }
        }
    }
}
```

`configure()` also starts Firebase if `GoogleService-Info.plist` is in the app.
Debug builds always use Google's test ad IDs, so it's safe to tap ads while testing.

### 4. Show ads
- **Banner:** add `AdBanner()` at the bottom of the main screen, e.g. `.safeAreaInset(edge: .bottom) { AdBanner() }`.
- **Interstitial:** call `AdManager.shared.showInterstitial()` at one natural "task finished" moment (after saving, after a result, when closing a detail screen). Not on launch and not mid-task.
- **Rewarded:** gate premium actions (export, unlock, remove watermark):
  ```swift
  AdManager.shared.showRewarded {
      unlockFeature()
  } onUnavailable: {
      // show "Ad not ready, try again"
  }
  ```
- **Remove ads purchase:** set `AdManager.shared.adsRemoved = true`.
- **Privacy options (EU):** in Settings, if `AdManager.shared.isPrivacyOptionsRequired`, show a button that calls `await AdManager.shared.presentPrivacyOptions()`.

### 5. Build
Build the project and fix any errors.

---

## Still to do by hand for each app
1. Create the app in the Firebase console, download `GoogleService-Info.plist` and drag it into the project.
2. Create the app and ad units in AdMob, then put the real IDs in `configure(...)` and the real App ID in Info.plist.
3. Optional: add Crashlytics' dSYM upload run script (see Firebase Crashlytics docs).

## Updating
After changing this repo, push a new tag (e.g. `1.0.1`). In each app: File > Packages > Update to Latest Package Versions.
