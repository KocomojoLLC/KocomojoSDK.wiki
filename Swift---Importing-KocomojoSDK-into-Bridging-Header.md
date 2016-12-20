If you have a Swift project there's an extra step that won't take too long to implement.  Because KocomojoSDK is originally written in Objective-C, you'll need a Swift Briding Header file.  

## Step 1: Check if you already have one
1. In XCode, select your project
2. Select your target
3. Click Build Settings, and search for `bridging header`
4. Underneath `Objective-C Bridging Header` will be listed a `.h` file.
5. If you have one, open it and skip to step 3.  If not...

## Step 2: Create a new one
1. Click File -> New -> File...
2. Select Header File
3. Name your file based on your project name.  For example if your project's name is `SuperApp`, then your header file would be named `SuperApp-Bridging-Header.h`
4. Find `Objective-C Bridging Header` (like above) and put in the same filename (assuming it's in the root of your project.)  You can also use `$(SRCROOT)/xyz/SuperApp-Bridging-Header.h` for example.
5. Open the `-Bridging-Header.h` file you just created

## Step 3: Add KocomojoSDK
1. At the bottom of your Bridging Header file, type in `#import <KocomojoSDK/KocomojoSDK.h>`
2. Save
3. Compile and it should work