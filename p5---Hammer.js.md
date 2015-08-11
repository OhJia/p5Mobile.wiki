# p5 + Hammer.js
(Brief introduction for hammer.js and gestures)

## Setup

Need
- hammer.js or hammer.min.js

Adding Hammer event listeners into p5 sketch
<code>
function setup(){
  var myCan = createCanvas(windowWidth, windowHeight);
  var element = document.getElementById(myCan.elt);
  mc = new Hammer(element);

  mc.on("press", function(e){
    // something happens here
  }); 
}
</code>

Examples/Template
- https://github.com/OhJia/p5MobileWebExamples/tree/master/p5HammerDoubleTap
- https://github.com/OhJia/p5MobileWebExamples/tree/master/p5HammerRotate

## Resources
- http://hammerjs.github.io/getting-started/