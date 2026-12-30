# Photo Sync (iphone_sync) — App Store Connect Worksheet

Evidence date: 2026-12-04
Status: `1.0.0` 於 ASC 顯示 `已可發佈` (2026-12-30), 但 `Paid Apps Agreement` 未簽署, 簽署前無法在 App Store 供應. 先前紀錄: `1.0.0 (5)` 等待審查（已移除描述中的 VPN 字樣、更新審查備註、回覆 Resolution Center 並於 2026-12-04 15:31 GMT+8 重新送審；中國大陸合規與 App 隱私權皆已啟用/發佈）。

## 1. App Store Connect Parameters

| 欄位 | 值 | 佐證 / 備註 |
| --- | --- | --- |
| ASC App ID | `6800669029` | App Store Connect `/apps/6800669029` |
| Bundle ID | `com.shuk.iphonesync.ios` | `project.yml` (`iPhoneSyncIOS`) |
| SKU | `com.shuk.iphonesync.ios` | App Store Connect |
| App Name (≤30) | `Photo Sync 5` | 若衝突則保留 `Photo Sync` 改綴字 |
| Subtitle (≤30) | `Sync album to pc daily` | App Store Connect |
| Primary / Secondary Category | `UTILITIES / PHOTO_AND_VIDEO` | `LSApplicationCategoryType = public.app-category.utilities` |
| Age Rating | `4+` (`sharedLocation: false`, `datingAndRelationships: false`) | 已更新於 ASC |
| Content Rights | `DOES_NOT_USE_THIRD_PARTY_CONTENT` | Media originates from user's Photo Library |
| Copyright | `Copyright © 2026 BizShuk` | 與 `appstore/copyright.html` 一致 |
| License | `Apple Standard EULA` | — |
| EU DSA Trader Status | `Confirmed` | 已於 `https://appstoreconnect.apple.com/business` 完成 |
| Price | `USD $1.99` | 2026-12-30 於 ASC 由 $19.99 調整, 重新載入後確認. 需先簽 `Paid Apps Agreement` (ASC 狀態 `新`, 未簽署); 收費後須重新自評 EU DSA Trader Status (目前為 non-trader) |
| Availability | `2` 個地區 (台灣, 新加坡), 排除 `China mainland` | 2026-12-30 於 ASC 確認中國大陸為 `未供應`, 無需變更 |

## 2. Version & Build Parameters

| 欄位 | 值 | 佐證 / 備註 |
| --- | --- | --- |
| Version / Build | `1.0.0 (5)` | `MARKETING_VERSION = 1.0.0`, ASC 掛載 build `5`（本地 `project.yml` 為 `4`） |
| Minimum OS | `iOS 18.0` | `project.yml` `deploymentTarget` |
| Privacy Policy URL | `https://bizshuk.github.io/pkg/copyright/iphone_sync/privacy.html` | HTTP 200（canonical: `https://bizshuk.github.io/pkg/iphone_sync/privacy.html`） |
| Support / Marketing URL | `https://bizshuk.github.io/pkg/copyright/iphone_sync/index.html` | HTTP 200（canonical: `https://bizshuk.github.io/pkg/iphone_sync/index.html`） |
| Copyright URL | `https://bizshuk.github.io/pkg/copyright/iphone_sync/copyright.html` | HTTP 200（canonical: `https://bizshuk.github.io/pkg/iphone_sync/copyright.html`） |
| Central Issue Tracker | `https://github.com/bizshuk/bizshuk.github.io/issues` | — |
| Keywords (≤100) | `backup,album,photo,video,local network,wifi transfer,originals,raw,live photo,offline,private` | 93 字元 |
| Promotional Text (≤170) | `Back up the albums you choose to a computer you own over Wi-Fi. Original resources only, verified by SHA-256, and nothing ever leaves your local network.` | 153 字元 |

## 3. Compliance & Security Parameters

| 項目 | 值 | 佐證 / 備註 |
| --- | --- | --- |
| `ITSAppUsesNonExemptEncryption` | `false` | `project.yml` (僅使用 OS Network.framework TLS 1.2 PSK / CryptoKit / Security) |
| `PrivacyInfo.xcprivacy` | `apps/ios/Sources/PrivacyInfo.xcprivacy` | 宣告 `CA92.1` (`UserDefaults`) 與 `C617.1` (`FileTimestamp`) |
| 中國大陸安全性評估 (`SECURITYASF395E`) | `否` | 已於 ASC 合規頁啟用（2026-11-27） |
| 中國大陸 AIGC 聲明 (`AIGENERATEFD1DE`) | `否` | 已於 ASC 合規頁啟用（2026-11-27） |

## 4. App Review Parameters

| 項目 | 值 |
| --- | --- |
| Sign-in required | `false`（無帳號，LAN Bonjour + 6 位數配對碼） |
| Tested devices / OS | iPhone 17 Pro Max Simulator, paired physical iPhone (iOS 18+) |
| External services | None (local Wi-Fi Bonjour + user-owned Mac/Windows receiver from `https://github.com/BizShuk/iphone_sync/releases/latest`) |
| Regional behavior | Consistent across all regions; no regulated industry |
| Attachment | 選填（若審查員無第二台電腦，可附 Mac receiver 配對同步 demo 影片） |

## Privacy Policy

- Public introduction: `https://bizshuk.github.io/pkg/copyright/iphone_sync/index.html`
- Privacy Policy URL: `https://bizshuk.github.io/pkg/copyright/iphone_sync/privacy.html`
- Copyright URL: `https://bizshuk.github.io/pkg/copyright/iphone_sync/copyright.html`
- In-app link: `apps/ios/Sources/ContentView.swift` (`aboutZone` -> `Privacy Policy` & `Support`).

## Privacy Choices

- Album selection, local pairing, forgetting a receiver, optional Delete After Sync (default-off), and app uninstall.

## App Privacy

- Answer in ASC: `Data Not Collected`, `Tracking: No`（已於 ASC 網頁端發佈）.

## Privacy Manifest

- `apps/ios/Sources/PrivacyInfo.xcprivacy` declares `NSPrivacyAccessedAPICategoryUserDefaults` (`CA92.1`) and `NSPrivacyAccessedAPICategoryFileTimestamp` (`C617.1`), with `NSPrivacyTracking = false`.

## Support

- Support URL: `https://bizshuk.github.io/pkg/copyright/iphone_sync/index.html`
- Central issue tracker: `https://github.com/bizshuk/bizshuk.github.io/issues`

## Copyright

- `Copyright © 2026 BizShuk` (`appstore/copyright.html`).

## Content Rights

- All media originates from the user's own Photo Library; no third-party content bundled.

## License

- Apple Standard Licensed Application End User License Agreement (`appstore/copyright.html`).

## Account Deletion

- Not applicable: Photo Sync creates no developer-operated account.

## App Store Description

```text
Photo Sync copies the original resources of the albums you choose to a computer you own on the same local network. There is no cloud, no account, and no developer relay. Your photos go from your iPhone to your own disk and nowhere else.

Pair once with the free Mac or Windows receiver, choose the albums you want, and the app transfers everything that is not backed up yet. Run it by hand from the app, from a Control Center button, or from a Shortcut. Turn on Automatic Sync and iOS will pick a moment after the daily time you set.

WHAT GETS BACKED UP
- Original resources as PhotoKit provides them, including RAW, video, and Live Photo components. The adjustment.plist edit sidecar is not transferred.
- Multiple albums at once, each into its own folder on the receiver.
- Only what is missing. Re-running the sync adds new items and leaves everything else untouched.

HOW IT STAYS SAFE
- Transfers are additive. Photo Sync never deletes or overwrites an existing file on the receiver.
- Every resource is verified with SHA-256 before it is committed to its final path.
- Interrupted transfers resume from a durable checkpoint instead of starting over.

HOW IT STAYS PRIVATE
- Discovery uses Bonjour on your local network. There is no internet relay and no sign-in.
- Pairing is explicit: the receiver shows a six-digit code that is never sent over the network.
- After pairing, transfers run over TLS with a pre-shared secret held in the Keychain.
- Photos that live only in iCloud are skipped rather than downloaded.

OPTIONAL: DELETE AFTER SYNC
Delete After Sync is off by default. When you turn it on, Photo Sync only offers a photo for deletion after the receiver has confirmed every one of its resources. Deletion always goes through the standard iOS confirmation, removes the item from your whole library rather than one album, and may affect other devices if you use iCloud Photos. Files already written to the receiver are never touched.

REQUIREMENTS
- A Mac running macOS 14 or later, or a PC running Windows 11, with the free receiver app installed from https://github.com/BizShuk/iphone_sync/releases/latest
- Both devices on the same Wi-Fi network, with Bonjour reachable. Guest networks or client isolation will block discovery.
```
