Use the following setup instructions for the previous versions of the library if you use an older version of Swift.

## Swift 2.2

*Library version / git tag:* 2.1.5

**Add source (iOS 7+)**

Simply add two files to your project:

1. Moa image downloader [MoaDistrib.swift](https://github.com/evgenyneu/moa/blob/3.0.0/Distrib/MoaDistrib.swift).
2. Auk image slideshow [AukDistrib.swift](https://github.com/evgenyneu/Auk/blob/2.1.5/Distrib/AukDistrib.swift).

**Setup with Carthage (iOS 8+)**

1. Add `github "evgenyneu/Auk" ~> 2.1` to your Cartfile.
2. Run `carthage update`.
3. Add `moa` and `Auk` frameworks into your project.

**Setup with CocoaPods (iOS 8+)**

If you are using CocoaPods add this text to your Podfile and run `pod install`.

    use_frameworks!
    target 'Your target name'
    pod 'Auk', '~> 2.1'


## Swift 2.0

* For manual setup include:
  * Image downloader: [MoaDistrib](https://github.com/evgenyneu/moa/blob/2.1.7/Distrib/MoaDistrib.swift).
  * Slideshow: [AukDistrib](https://github.com/evgenyneu/Auk/blob/2.0.19/Distrib/AukDistrib.swift).
* For Carthage/CocoaPods setup specify version `2.0.19` of the library.

## Swift 1.2

See [Swift 1.2 setup instuctions](https://github.com/evgenyneu/Auk/wiki/Setup-with-Xcode-6-and-Swift-1.2).