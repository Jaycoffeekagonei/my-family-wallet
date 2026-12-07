# My Family Wallet V2
Back up V1 in Settings before replacing files. V2 uses the original family-wallet-v1 storage key on the same web origin. APK and different websites need JSON restore. No sample financial data included.

## GitHub
Extract ZIP. Upload contents (including .github/workflows) to existing repository main branch. If browser upload omits hidden folders, use GitHub Desktop to copy extracted contents into cloned repository and commit/push. Settings > Pages > Source: GitHub Actions. Actions > Deploy My Family Wallet > Run workflow. Open Pages URL after green check. Android: Actions > Build Android APK > Run workflow > open completed run > Artifacts > My-Family-Wallet-V2-APK. Extract artifact and install app-debug.apk. This is a debug APK; future builds may have different signing keys and require backup/uninstall/reinstall. iPhone: open Pages URL in Safari > Share > Add to Home Screen.

## Optional family synchronization (required for cross-phone sharing)
1. Create project at https://console.firebase.google.com/ (no Analytics required).
2. Authentication > Sign-in method > enable Email/Password. Add your GitHub Pages hostname under authorized domains if needed.
3. Firestore Database > Create database > production mode. In Rules replace contents with firestore.rules from this package and Publish.
4. Project settings > Your apps > add Web app. Copy its firebaseConfig object into firebase-config.js, replacing the empty object after `export const config =`. Web config is public by design; never upload service-account keys, passwords or backups.
5. Commit the config, deploy Pages and rebuild APK. On primary phone, Settings > Family sync > Create household login. Accept merge of existing records if prompted. Wait for synced status. On second phone sign in with same household email/password. Do not restore the same backup on both phones. Both phones have full access; income hiding is visual only. Use a dedicated household login, not your personal email password. Disconnect does not erase local data. Only use trusted devices.
6. Test with a small expense and verify it appears on both phones, then delete it. Cloud setup and live device tests have not been performed here. Offline writes after initial sync use Firestore cache where supported; initial connection needs internet. Avoid editing the same record concurrently. Export backups regularly.

## Limits
Receipt OCR remains English/Portuguese total recognition, requires network on first use. No separate family roles or QR invitations yet. APK camera/file picker/GPS, cloud synchronization and actual Android build need device/CI testing. No Android SDK in authoring environment. Source JS syntax checked. Do not upload personal records to GitHub.
