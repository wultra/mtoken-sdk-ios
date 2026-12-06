# SDK Integration

## Requirements

- iOS 15.0+
- [PowerAuth Mobile SDK](https://github.com/wultra/powerauth-mobile-sdk) needs to be available in your project

## Swift Package Manager

Add `https://github.com/wultra/mtoken-sdk-ios` repository as a package in Xcode UI and add `WultraMobileTokenSDK` library as a dependency.

Alternatively, you can add the dependency manually. For example:

```swift
// swift-tools-version:5.7
import PackageDescription
let package = Package(
    name: "YourLibrary",
    platforms: [
        .iOS(.v15)
    ],
    products: [
        .library(
            name: "YourLibrary",
            targets: ["YourLibrary"]
        ),
    ],
    dependencies: [
        // Replace VERSION_DEFINITION with the actual package version.
        .package(url: "https://github.com/wultra/mtoken-sdk-ios.git", .from("VERSION_DEFINITION"))
    ],
    targets: [
        .target(
            name: "YourLibrary",
            dependencies: ["WultraMobileTokenSDK"]
        )
    ]
)
```

## CocoaPods

CocoaPods integration is no longer available due to the fact that the project is in maintenance mode. Please migrate to Swift Package Manager.

## Guaranteed PowerAuth Compatibility

| WMT SDK               | PowerAuth SDK |
|-----------------------|---------------|
| `3.2.x`               | `2.1.x`       |
| `3.0.x` - `3.1.x`     | `2.0.x`       |
| `2.0.x` - `2.4.x`     | `1.9.x`       |
| `1.12.x`              | `1.9.x`       |
| `1.8.x` - `1.11.x`    | `1.8.x`       |
| `1.6.x` - `1.7.x`     | `1.7.x`       |
| `1.3.x` - `1.5.x`     | `1.6.x`       |
| `1.0.x` - `1.2.x`     | `1.5.x`       |

## Xcode Compatibility

We recommend using Xcode version 16.0 or newer.
