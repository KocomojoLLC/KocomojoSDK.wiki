## Installation

KocomojoSDK is available through [CocoaPods](http://cocoapods.org). To install
it, simply add the following line to your Podfile:

```ruby
pod 'KocomojoSDK'
```

If this is a Swift project uncomment this line:

`use_frameworks!`


## Cocoapod Kocomojo SDK Gem

After running `pod install` there's one more step -- using the `cocoapod-kocomojo-gem` to add a build phase to your project.  To install:

`gem install cocoapods-kocomojo-sdk`

then run: 

`pod kocomojo-sdk`.  

If there's more than one `.xcodeproj` in your directory you'll need to specify it like: 

`pod kocomojo-sdk MyProject.xcodeproj`.