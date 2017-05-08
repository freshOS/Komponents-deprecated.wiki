For the time being Carthage is the preferred way to install Komponents.

[Carthage](#carthage)  
[Manually](#manually)  
[Cocoapods](#cocoapods)  
[Swift Package Manager](#swift-package-manager)  


# Carthage


## Not using Carthage yet ?

*This is an excerpt from the Carthage documentation :*

There are multiple options for installing Carthage

* **Installer:** Download and run the `Carthage.pkg` file for the latest [release](https://github.com/Carthage/Carthage/releases), then follow the on-screen instructions.

* **Homebrew:** You can use [Homebrew](http://brew.sh) and install the `carthage` tool on your system simply by running `brew update` and `brew install carthage`. (note: if you previously installed the binary version of Carthage, you should delete `/Library/Frameworks/CarthageKit.framework`).


## Carthage already installed

- Create a `Cartfile` file at the root of your project folder.

- Add `github "freshOS/Komponents"` to your Cartfile

- Run `carthage update`

- Drag and drop `Komponents.framework` and `Stevia.framework` from `/Carthage/Build/iOS/` to Linked frameworks and libraries in Xcode (Project>Target>General>Linked frameworks and libraries)

- Add new run script (Project>Target>Build Phases>+> New run script phase) `/usr/local/bin/carthage copy-frameworks`

- Add Input files `$(SRCROOT)/Carthage/Build/iOS/Komponents.framework`
- Add Input files `$(SRCROOT)/Carthage/Build/iOS/Stevia.framework`

There you go!

# CocoaPods

[CocoaPods](http://cocoapods.org) is a dependency manager for Cocoa projects. You can get it with the following command:

```bash
$ gem install cocoapods
```

To link `Komponents` into your Xcode project using CocoaPods, add this in your `Podfile`:


```ruby
target 'MyAppTarget' # Replace with your target's name
pod 'Komponents'
use_frameworks!
```

Then, run the following command:

```bash
$ pod install
```
Open the project via the `myProject.xcworkspace` and you're good to go!


# Manually
- Clone or download the repository
- Copy and paste all the `.swift` files from the `Source` folder in your Xcode Project
- Link Stevia, which you can find installation steps : [here]( https://github.com/freshOS/Stevia#installation)

# Swift Package Manager
In your `Package.swift` file, add the following dependency :
```swift
dependencies: [
    .Package(url: "https://github.com/freshOS/Komponents.git")
]
```



