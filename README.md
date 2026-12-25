# Flutter CI/CD with GitHub Actions: the basics

[![Flutter CI + CD](https://github.com/daniil-shumko/flutter_github_actions_basics/actions/workflows/flutter-ci-cd.yaml/badge.svg)](https://github.com/daniil-shumko/flutter_github_actions_basics/actions/workflows/flutter-ci-cd.yaml)

One workflow file that checks, builds and ships a Flutter app: [`.github/workflows/flutter-ci-cd.yaml`](.github/workflows/flutter-ci-cd.yaml).
It comes from a Flutter Scotland talk; the slides are in [`Presentation slides`](Presentation%20slides). The app itself is Flutter's
counter example.

## What it does

| Job | Every push and pull request | Run by hand | Run by hand with *deploy* ticked |
|---|---|---|---|
| **Code analysis and testing** | Format check, `flutter analyze`, `flutter test` | Same | Same |
| **Android** | Builds an app bundle (AAB) with the debug key | Signs it with your key | Also uploads it to Google Play's internal track |
| **iOS** | Builds the app without signing | Builds a signed IPA | Also uploads it to TestFlight |
| **Web** | Builds the site | Same | Same |

The builds are kept as artifacts on the run's page. **It works without any secrets**: a run by hand then does the same as a push.
Pull requests never use the signing keys.

## Use it in your own app

1. Copy `.github/workflows/flutter-ci-cd.yaml` into your repository and set `FLUTTER_VERSION` to the version you use.
2. Push. The four jobs should go green.
3. Add the signing below when you want builds you can publish.

### Android signing

1. Copy the `keystoreProperties` and `signingConfigs` parts of [`android/app/build.gradle.kts`](android/app/build.gradle.kts) into yours.
2. [Create an upload key](https://docs.flutter.dev/deployment/android#create-an-upload-keystore) if you have none.
3. Add these repository secrets (*Settings > Secrets and variables > Actions*):

| Secret | Value |
|---|---|
| `KEYSTORE_FILE_BASE64` | The output of `base64 -i key.jks` (`base64 -w0 key.jks` on Linux) |
| `KEY_PROPERTIES_FILE` | The four lines below, with your values |
| `ANDROID_SERVICE_ACCOUNT_JSON` | Only to upload: the JSON key of a [service account](https://docs.fastlane.tools/actions/supply/#setup) that may release your app |

The workflow saves the key as `android/key.jks`; the path is relative to `android/app`.

```properties
storeFile=../key.jks
storePassword=...
keyAlias=upload
keyPassword=...
```

4. Set `ANDROID_PACKAGE_NAME` in the workflow to your application ID. Google Play wants the very first bundle uploaded by hand.

### iOS signing

You need a paid Apple Developer account, an *Apple Distribution* certificate and an *App Store* provisioning profile.

1. In Xcode, open *Runner > Signing & Capabilities > Release*, turn off automatic signing and choose your profile.
2. Copy [`ios/ExportOptions.plist`](ios/ExportOptions.plist) and put in your team ID, bundle ID and profile name.
3. Add these repository secrets:

| Secret | Value |
|---|---|
| `FS_P12_FILE` | The certificate with its private key, exported from Keychain Access: `base64 -i cert.p12` |
| `FS_P12_PASS` | The password you gave that export |
| `FS_PROV_FILE` | `base64 -i profile.mobileprovision` |
| `FS_KEYCHAIN_PASS` | Any password; it protects a temporary keychain on the runner |
| `IOS_API_KEY` | Only to upload: the text of an [App Store Connect API key](https://appstoreconnect.apple.com/access/integrations/api) (`.p8`) |
| `IOS_API_KEY_ID`, `IOS_API_ISSUER_ID` | Only to upload: shown next to that key |

### Publish

*Actions > Flutter CI + CD > Run workflow*, tick *deploy*. Raise `version` in `pubspec.yaml` first: both stores refuse a build
number they have seen.

## Not covered yet

- Windows, macOS and Linux builds
- Deploying the web build to Firebase Hosting or GitHub Pages
