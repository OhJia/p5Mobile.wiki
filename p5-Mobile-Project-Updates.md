Welcome to the p5Mobile wiki!

## p5 Setup Workflow
1. Add sketch.js and in index.html
2. In sketch.js setup() add: var canvas = createCanvas(width, height); canvas.parent('p5Container');
3. Add p5.min.js or p5.js in folder and link in index.html
4. In index.html head add: <style> padding: 0; margin: 0; </style>
5. In index.html body add: <div id="p5Container"></div>

## Mobile Browser Server Workflow 
1. Set up server with connect
2. Run server on desktop
3. Find desktop IP address
4. Connect phone to same WiFi network
5. In the phone browser go to _desktop IP address:8080_

## Cordova Workflow 
1. Create new Cordova project
...


## Schedule/Progress
06/11 - 06/26: explore and learn
- examples: [mobile web](https://github.com/OhJia/p5MobileWebExamples) and cordova 
  x draw app: mouseX and touchX (mousePressed and touchstarted)
  - gyroscope
  - access the camera with browser and cordova
  - graphics
  - camera
  - tap
  - draw
  - live mobile streaming
  - compass
  - location
  - speech interfaces
  - BLE
  - app running in the background
  - push notification
  - with p5 sound
- test on different devices



##To dos for mobile browser

##To dos for Cordova