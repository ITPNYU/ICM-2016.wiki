## Week 5
1. TEST YOURSELF
   - Complete the [Quiz](https://docs.google.com/document/d/17gw6v2rpDd9xKfxWxJOCpsaE52O2Ok5yMOvesQ3wRvY/edit?usp=sharing)

2. DO: 
   - Design a sketch in an object-oriented fashion. Follow these steps and see how far you get (even just doing the first couple steps is ok!)
      1. Make one single object with just variables.
      2. Put one or more functions in the object.
      3. Try manually making two objects.
      4. Duplicate the object using an array and make as many as you like!
   - In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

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

3. READ / WATCH
   - [Videos 7.1-7.16](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
   - p5.dom section of Chapter 13 in Getting Started with P5.js
   - Additional Resources
      - [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)
      - [p5.js DOM Reference](http://p5js.org/reference/#/libraries/p5.dom)
      - [CSS Reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)

4. Examples
   - In Class:
      * [Samantha's Butterflies Rewrite](http://alpha.editor.p5js.org/projects/BkMNBF-A)
      * [Functionalizing Bouncing Ball](http://alpha.editor.p5js.org/projects/B1Rc5-2p)
      * [Array of Bouncing Balls](http://alpha.editor.p5js.org/projects/ByszOYZ0)
   - [Video Examples for 7.1-7.14](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
   - [Getting Started with p5.js Chapters 13_05 + 13_06](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

#### Questions ([example questions](Example-Questions))
- Why would I use var x in my for loop versus var col?
 
#### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
