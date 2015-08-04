## Full Phonegap workflow
1. Install Phonegap (need NodeJS). In command line: <code>sudo npm install -g phonegap</code>
2. Create new Phonegap app: <code>phonegap create app-name</code>
3. Redirect to the new folder: <code>cd app-name</code>

### Setup files for p5 sketch
1. Download p5 [here](http://p5js.org/download/). 
2. In Finder, navigate to www/js folder, add the p5.js or p5.min.js file. 
3. Open index.html in a text editor, replace with [this code](https://github.com/OhJia/p5-mobile-phonegap/blob/master/www/index.html).
4. In www/js, create a new file sketch.js, write p5 sketch in this file.

Example p5 Phonegap app: https://github.com/OhJia/p5-mobile-phonegap

### Setup for running app on iOS device
1. Download and install Xcode 7. Xcode 7 now allows you to install and run apps on iOS devices without an Apple developer account. https://developer.apple.com/xcode/
2. In command line, open the Phonegap project folder, add iOS platform: <code>phonegap platform add ios</code>
3. Prepare iOS: <code>phonegap prepare ios</code>
4. In Finder, navigate to /platforms/ios. Open the .xcodeproj file in Xcode 7.
5. Be sure your device is connected through USB. In Xcode 7, go to Product>Destination, then select your device name. 
6. Click the run button in Xcode. The app should install run on the iOS device.

### Edit and run p5 sketch on iOS device 
1. Edit in the sketch.js file
2. In command line, prepare iOS platform: <code>phonegap prepare ios</code>
3. Open the .xcodeproj file in Xcode 7
4. Connect device via USB, and click the run button in Xcode

## References
- Install Phonegap: http://phonegap.com/install/
- Phonegap guide: http://docs.phonegap.com/en/edge/guide_platforms_index.md.html
- AOAC class notes on Phonegap setup: http://itp.nyu.edu/~sve204/alwaysonalwaysconnected_spring15/week1.html
- Testing on iOS device with Xcode: http://9to5mac.com/2015/06/10/xcode-7-allows-anyone-to-download-build-and-sideload-ios-apps-for-free/

## Phonegap developer app