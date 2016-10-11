# Week 5

###  Don't forget!
* [Synthesis Friday, Oct 7 11am-2pm](https://github.com/ITPNYU/ICM-2016/wiki/Synthesis)

###  Read / Watch
* [Videos 6.1-6.11](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) cover more about objects, arrays, and the constructor function.
* Getting Started with p5.js chapters 10-11 also cover the same material.
* Next week we'll be covering the p5.js DOM library.  If you want to get a head start take a look at
   * [Videos 7.1-7.16](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
   * p5.dom section of Chapter 13 in Getting Started with P5.js
   * [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

### Do
1. In your blog post this week, please include some thoughts on the synthesis workshop, what you liked or didn't like about it, and any documentation of what you made.
2. Design a sketch in an object-oriented fashion. Follow these steps and see how far you get (even just doing the first couple steps is ok!)
   1. Write a constructor function with just variables and generate one single object.
   2. Put one or more functions in the constructor function and call them on the object.
   3. Try making two objects without an array.  Can you make them different?
   4. Duplicate the object using an array and make as many as you like!

In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);
  
  // A single object
  apple.chop();
  // Another object
  orange.peel();
  
  // Calling a function on all of the objects in an array
  for (var i = 0; i < grapes.length; i++) {
    grapes[i].pluck();
  }
}
```
### Example Code and Quiz
  * [Code from videos](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
  * [Learning Processing in p5.js](https://github.com/shiffman/LearningProcessing-p5.js): Chapters 8-9
  * [Getting Started with p5.js](https://github.com/lmccart/gswp5.js-code): Chapters 10-11
  * Examples
    * Objects
      * [Single Zoog Object](http://alpha.editor.p5js.org/projects/HJ3DSm9A)
      * [Two Gravity Ball Objects](http://alpha.editor.p5js.org/projects/SyNeazcR)
    * Arrays
      * [A Snake Following the Mouse](http://alpha.editor.p5js.org/projects/Sy1ECGcA)
      * [Two Snake Objects](http://alpha.editor.p5js.org/projects/ry8kMm9A)
      * [Multiple Zoog objects in an array](http://alpha.editor.p5js.org/projects/ByjDZX5R)
      * [Interactive Stripes](http://alpha.editor.p5js.org/projects/SJRI1mqC)
      * [MousePressed Adding New Gravity Ball Objects](http://alpha.editor.p5js.org/projects/SJysg7c0)
      * [MousePressed Adding New Images](http://alpha.editor.p5js.org/projects/HJvzCr90)
      * [An Array of Buttons](http://alpha.editor.p5js.org/projects/ByLFGX5R)
      * [Checking Objects Intersection](http://alpha.editor.p5js.org/projects/BJEYSU90)
  * Optional take-home [quiz](https://itpnyu.github.io/ICM-Quizzes/week5-objects-arrays/)
