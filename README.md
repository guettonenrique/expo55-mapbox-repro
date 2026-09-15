# Expo SDK 55: RNMapbox and React Native Firebase iOS build reproduction

This repository reproduces an iOS CocoaPods linkage failure when Expo SDK 55 precompiled modules, React Native Firebase, and @rnmapbox/maps are used together.

## Update!

Repository: [Expo/Expo](https://github.com/expo/expo)
Upstream Issue: [#47330](https://github.com/expo/expo/issues/47330)
Fix: Resolved via [PR #47500](https://github.com/expo/expo/pull/47500)

## Environment

- Expo `55.0.27`
- React Native `0.83.6`
- `@rnmapbox/maps` `10.3.1`
- `@react-native-firebase/app` `25.1.0`
- `expo-build-properties` `55.0.15`

The iOS build configuration uses static frameworks and explicitly keeps the Firebase pod static. This is required by React Native Firebase. The relevant `app.json` configuration is:

```json
{
  "expo": {
    "plugins": [
      [
        "expo-build-properties",
        {
          "ios": {
            "useFrameworks": "static",
            "forceStaticLinking": ["RNFBApp"]
          }
        }
      ],
      "@rnmapbox/maps"
    ]
  }
}
```

The `@react-native-firebase/app` package remains installed and is included in the CocoaPods dependency graph through React Native autolinking. Its Expo config plugin is intentionally omitted so this reproduction does not require a project-specific `GoogleService-Info.plist`.

## Reproduction

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure `RNMAPBOX_MAPS_DOWNLOAD_TOKEN` as an EAS environment variable.

3. Run an iOS EAS build:

   ```bash
   npx eas-cli build --platform ios --profile development
   ```

## Actual behavior

RNMapbox first changes the Mapbox pods to dynamic frameworks, as it is intended to do:

```text
* [RNMapbox] Changed MapboxCommon to dynamic framework
* [RNMapbox] Changed MapboxCoreMaps to dynamic framework
* [RNMapbox] Changed MapboxMaps to dynamic framework
* [RNMapbox] Changed Turf to dynamic framework
```

Expo's precompiled-module processing subsequently disables framework linkage for those pods. CocoaPods then fails with:

```text
[!] The 'Pods-expo55-mapbox-repro' target has transitive dependencies that
include statically linked binaries: (MapboxCoreMaps, MapboxCommon, and Turf)
```

## Expected behavior

Expo's precompiled-module processing should preserve RNMapbox's required dynamic framework configuration, and CocoaPods installation should succeed.

## Workaround

Disable Expo precompiled modules in the EAS environment:

```text
EXPO_USE_PRECOMPILED_MODULES=0
```

With precompiled modules disabled, Firebase remains statically linked while RNMapbox keeps the Mapbox dependencies dynamically linked, and the iOS build succeeds.
