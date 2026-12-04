# Photo Sync 5 (`iphone_sync`) — App Store Submission Review Status (2026-12-04)

- **App**: `Photo Sync 5` (`com.shuk.iphonesync.ios`, ASC App ID `6800669029`)
- **Version / Build**: `1.0.0 (5)`
- **Submission ID**: `a0c07b70-537f-49cc-a67f-46c99144c048`
- **Submitted At**: `2026-11-27 16:23` (GMT+8) by `LiuShuk`
- **Current Status**: **已拒絕 / 問題未解決** (`2.1.0 Performance: App Completeness`)

## 1. Review Issue (`2026-11-28 20:07` — Apple Automated Message)

Apple's automated analysis flagged the app as potentially containing VPN functionality and rejected the submission under **2.1.0 Performance: App Completeness**:

- Questions asked if VPN is present:
  - What user information is the app collecting using VPN?
  - For what purposes is this information collected?
  - Will the data be shared with third parties?
- **If no VPN features exist**:
  - Reply to the message in App Store Connect to confirm the app has no VPN features.
  - Add this clarification to the **App Review Information -> Notes** section of App Store Connect.

## 2. Root Cause & Codebase Verification

- **Root Cause Found (App Store Description)**: The `REQUIREMENTS` section of the App Store Description contained the word `VPN`:
  > `Both devices on the same Wi-Fi network, with Bonjour reachable. Guest networks, client isolation, and some VPN configurations will block discovery.`
  Apple's automated metadata/submission scanner flagged `VPN` in the description and triggered the automated 2.1.0 VPN questionnaire.
- **Codebase Verification**: Searched `iphone_sync/apps/ios` and `packages/SyncCore/Sources` for `vpn`, `vpc`, `utun`, `tunnel`, `NetworkExtension`, and `getifaddrs`: **0 matches**. `Photo Sync 5` has **no VPN functionality** and no `NetworkExtension` entitlement. It only uses `Network.framework` (TLS 1.2 PSK + Bonjour / mDNS) for local-network photo backup.

## 3. How to Resolve

1. **Remove `VPN` from App Store Description** (`iOS App 1.0.0` -> `編輯` -> `描述`):
   Replace:
   `Both devices on the same Wi-Fi network, with Bonjour reachable. Guest networks, client isolation, and some VPN configurations will block discovery.`
   With:
   `Both devices on the same Wi-Fi network, with Bonjour reachable. Guest networks or client isolation will block discovery.`
2. **Reply in Resolution Center** (`回覆 App 審查` button on submission `a0c07b70-537f-49cc-a67f-46c99144c048`):
   Confirm that the app does **not** contain any VPN functionality, does not use `NetworkExtension` or tunnel providers, and that the word `VPN` in the App Store Description was only a troubleshooting note (now removed).
3. **Update App Review Information -> Notes** (`iOS App 1.0.0` -> `編輯` -> `App 審查資訊 -> 備註`):
   Add the same clarification that `Photo Sync 5` has no VPN features and collects/shares zero network traffic data.
4. **Resubmit**: Click `重新提交至 App 審查` (Resubmit for Review) — no new build upload is required.
