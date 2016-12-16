### Guidelines

A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).

## Week 1

* SET UP:
   - Sign up for [a p5.js web editor account](http://alpha.editor.p5js.org)
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)
   - Sign up for a [Github Account](http://github.com). You need it to edit this wiki page.
   - If you would like to be a member of Shiffman's Coding Rainbow slack channel, where there is a #help channel for questions, let him know via e-mail.

* DO:
   - Here is an optional ["take-home" quiz to test your knowledge](https://itpnyu.github.io/ICM-Quizzes/week1-drawing/).  We'll be releasing one of these each week for self-study.  We'll discuss answers next week in class.  
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Elegant Composition](https://alpha.editor.p5js.org/projects/SyzYISCi)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2016/wiki/Inspiration). In the same post (or a new one), document the process of creating your sketches.  What pitfalls did you run into?  What could you not figure out how to do?  How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - [Videos 1.1 - 1.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) -- note these were recorded last year and reference the desktop editor which we are no longer using this semester.
   - After you do your homework, watch 2.1 - 2.3 to preview next week's discussion.
   - If the YouTube ads / format bother you, please contact daniel.shiffman@nyu.edu for a link to a shared google drive folder.
   - If you prefer books, I suggest Chapters 1-3 of [Getting Started with p5.js](http://amzn.to/2ckixCW). If you are logged into the NYU network you can read it [via safari books online](https://www.safaribooksonline.com/library/view/make-getting-started/9781457186769/).

* ASK QUESTIONS: Contribute at least 1 question below. (Name optional.)

### Questions | [Examples](Example-Questions)
* why is my blog not updating
https://acitp.wordpress.com/

* why does the p5js image show in the “visual” wordpress editor but not on the site?
https://acitp.wordpress.com/2016/09/12/my-screen-drawing/

* How do we get the nice gradient/spectrum in the first two examples here? 
http://p5js.org/reference/#/p5/colorMode

* What is the range of HSB? 
http://p5js.org/reference/#/p5/colorMode

* Please explain arch please!!?  

* How do I rotate an arc?
https://p5js.org/reference/#/p5/arc

* Yes, how do I rotate? (I only was able to get 50 degrees to work...) 

* Is there a way to join the base geometries into more complex ones? 

* How to I create reference points that I can call on to be used by multiple geometries? 

* Tips for keeping track of coordinates? Perhaps a grid view is possible? Particularly for drawing triangles.

* How to use Push and Pop function?

### Add Your Homework

* Allison Parrish -- [documentation](http://example.com), [Elegant Composition](https://alpha.editor.p5js.org/projects/SyzYISCi) -- any other comments
* Andrew Chang-- [Blog](https://acitp.wordpress.com/), [Joan Miro's Breakfast](https://alpha.editor.p5js.org/full/S13EZBNh)
* Chester Dols --[Blog] (http://www.chesterdols.com/category/icm/), [Most Elegant...]
(https://alpha.editor.p5js.org/projects/HykDlIP3)
* David Temchulla--- http://www.temchulla.work/mcomp/2016/9/14/sept-14th-hw; [Suprematism for Malevich] 
* Nate Padgett -- [Blog] (http://www.natepadgett.com/category/intro-to-computational-media/), [Nose cuts face] (https://alpha.editor.p5js.org/projects/B1voInv2)
* Nanou dimachki --[Blog](http://www.nanoud.com/?p=113&preview=true), [abstract something] (https://alpha.editor.p5js.org/projects/B1noqVE3)
* Dani Kim --- [Blog] (http://www.daniwhkim.com/2016/09/14/week-one-3/), [Editor] (https://alpha.editor.p5js.org/projects/S1iLVXw2)
* Dimos Markopoulos -- [Blog] (http://www.dimosthenium.com),(https://alpha.editor.p5js.org/projects/B1uLlLd2)
* Yutong Zhang(Carlie) -- [Blog] (http://www.carlieyz.com/category/icm/),  [An Early Robot](https://alpha.editor.p5js.org/projects/BkLc2vG3)
* Yuhan Zhang--[Blog](http://www.yuhanzhang.space/2016/09/15/week-1sketch/),[OH,FOOD!](https://alpha.editor.p5js.org/projects/SJhb988n)
* Michael Kripchak -- [Blog] (http://www.kripchak.com/2016/09/15/icm-week-1-post/) , [SnakeMonsterThing] (https://alpha.editor.p5js.org/projects/r1mLFOw3)


## Week 2

0. REVIEW - If you haven't already...
  * Variables [videos 2.1-2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) and 1st half of Chapter 4 of Getting Started with p5 (up to Example 4-5).
  * `map()` and `random()` videos [2.4 - 2.5](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
1. DO: 
  * Create a sketch that includes (all of these):
    * One element controlled by the mouse.
    * One element that changes over time, independently of the mouse.
    * One element that is different every time you run the sketch.
    * _(You can choose to build off of your week 1 design, but I might suggest starting over and working with one or two simple shapes in order to emphasize practicing with variables.  See if you can eliminate all (or as much as you can) hard-coded numbers from the sketch.)_
  * Here is an optional ["take-home" quiz to test your knowledge](https://itpnyu.github.io/ICM-Quizzes/week2-variables/).
2. READ AND WATCH:
  * Videos
    * Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
    * Loops [4.1 - 4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
  * Getting Started with p5: 
    * Read Chapters 5 (Response) and 8 (Motion).
    * Read the 2nd half of Chapter 4 on Loops (starting from Example 4-5 thru 4-13).
    * If you're interested, read Chapter 6 on Translate, Rotate and Scale. 
3. EXAMPLE CODE:
  * Video Examples: [chp03-06] (https://github.com/shiffman/LearningProcessing-p5.js)
  * Getting Started with p5 Examples: [04, 05, 06, 08](https://github.com/lmccart/gswp5.js-code).
  * [Animation examples from ICM 2015](https://github.com/ITPNYU/ICM-2015/tree/master/02_animation)
  * in class examples from the editor coming soon

### Questions ([example questions](Example-Questions))

* question
* Dols: How do we consolidate code? ... update, answered in video
* How do I map background color to another function? For example, if I want the color of a shape that follows my cursor to match the color of the background, how do I do that? What if I wan to shape's color to match the background color when I click the mouse the the background color changes? 

### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments
   * Yutong Zhang(Carlie) -- [Blog] (http://www.carlieyz.com/2016/09/18/w2-an-moving-sketch-by-p5js-icm/),  [help with the hair](https://alpha.editor.p5js.org/projects/Sy8K04on)
   * Chester Dols -- [Blog] (http://www.chesterdols.com/category/icm/), [StrobeEye] (https://alpha.editor.p5js.org/projects/H1zz3ue6) -- WARNING: may induce epileptic seizures... :(
   * Dimos Markopoulos -- [Blog] (https://alpha.editor.p5js.org/projects/r1XHk_b6)
   * David Temchulla--- [Blog] (http://www.temchulla.work/mcomp/2016/9/22/week-2-hw), [Moving Mountain] (https://alpha.editor.p5js.org/projects/rJ16g7nn)
   * Yuhan Zhang-- [Blog] (http://yuhanzhang.space/2016/09/22/icm-week-2/),  [Don't get stabbed](https://alpha.editor.p5js.org/projects/B1lwBD9O3)
   * Nanou Dimachki -- [Blog](http://www.nanoud.com/2016/09/22/blowing-bubbles/?preview_id=141&preview_nonce=582cf18b1a&post_format=standard&_thumbnail_id=-1&preview=true), [blowing bubbles](https://alpha.editor.p5js.org/projects/SJdTJPZp)
   * Nate Padgett - [Blog] (http://www.natepadgett.com/2016/09/22/flood-it/), [Flood It] (https://alpha.editor.p5js.org/projects/BJIlXSn3)
   * Dani Kim --- [Editor] (https://alpha.editor.p5js.org/projects/SJO7-sea)
   * Kripchak -- [Sketch](http://alpha.editor.p5js.org/projects/Bkd5bA91x), [blog](http://www.kripchak.com/2016/10/24/icm-week-2/)

## Week 3

### Review

Allison's notes:

* [Expressions, variables and
  loops](http://creative-coding.decontextualize.com/expressions-variables-and-loops/)
* [Interaction](http://creative-coding.decontextualize.com/interaction/)
  (scroll down for relational expressions and conditionals)

Re-watch Shiffman's [videos for loops and
conditionals](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
(3.1 through 4.2) as needed.

### Assignment

Create an interactive artwork that implements the concept of repetition with
variation. Use at least one `for` loop. Your artwork should also incorporate an
interactive interface element of your own design. For this assignment, work in
pairs. Write a blog post with a link to your sketch and a description of your
experience. Things to try:

* Make a rollover, a button, or a slider from scratch. Compare your code to
  the examples in "Examples" below. Later we'll look at how this compare to
  interface elements we'll get for free from the browser.
* Create an algorithmic design with simple parameters. (One example is
  [10 PRINT](htt://10print.org/), see: [10PRINT
  example](https://alpha.editor.p5js.org/projects/rkHKL962)). Make your
  interface element control the appearance or behavior of the algorithmic
  design.
* When working in teams, try working separately and then combining your work
  together. Overlay your sketches, or have the interface element you created
  control your partner's algorithmic design (and vice versa). Trade sketches
  and riff on your partner's work. Or, sit next to each other at one keyboard
  and take turns coding while looking over each other's shoulder.

### Inspiration

* [10 PRINT](https://www.youtube.com/watch?v=m9joBLOZVEo) ([Shiffman's sample
  implementations in
  p5.js](https://gist.github.com/shiffman/e683b93f5600dbb7495f)); ([video by
  Casey Reas](http://reas.com/yesno_s2/))
* [Casey Reas Process 6](http://reas.com/p6_images1_p/)
* [Gerhard Richter Color
  Charts](https://www.gerhard-richter.com/en/art/paintings/abstracts/colour-charts-12)
* [Taroko Gorge by Nick Montfort](http://nickm.com/taroko_gorge/)
* [Repetition with variation mood
 board](https://www.google.com/search?q=repetition+with+variation&safe=off&source=lnms&tbm=isch).

### Examples

* [bouncing ball](https://alpha.editor.p5js.org/projects/BJKWv5Tn)
* [10PRINT](https://alpha.editor.p5js.org/projects/rkHKL962)
* [circle rollover](https://alpha.editor.p5js.org/projects/H1kCSqah)
* [square rollover](https://alpha.editor.p5js.org/projects/rkLfL56h)
* [button hold down](https://alpha.editor.p5js.org/projects/S16*H9pn)
* [button switch](https://alpha.editor.p5js.org/projects/Sywrrqa2)
* [quadrant rollover](https://alpha.editor.p5js.org/projects/Hki1I5ah)
* [rollover with fade](https://alpha.editor.p5js.org/projects/SkPsHcph)
* [draggable](https://alpha.editor.p5js.org/projects/B13wH5T3)
* [knob](https://alpha.editor.p5js.org/projects/HkfFHcp2)
* [slider](https://alpha.editor.p5js.org/projects/H1LXU9ah)
* [Examples for Videos](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
* [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

### Quiz (optional)

[Try this quiz](https://itpnyu.github.io/ICM-Quizzes/week3-conditionals-loops/) if you want to test your knowledge.

### Read and watch for next week

* [Videos 5.1 through 5.4 on functions](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA).
* Getting Started with p5.js chapters 9-10

### Questions

* Put your questions here.
* Kripchak: The editor keeps suggesting that we change the "true" check from "==" to "===", por que? (+1 for Nate)
* Kripchak: Why can't we declare variable "bgcol" as a 3 item array using color() at the top of our code, but we can in setup? (+1 for Nate)
* Kripchak: How do I create a new text line in GitHub without making a bullet??
* Dols: In the slider example, what is the pint of offsetX()?
* Dols: If using a for loop, how do you control the translate/scale/rotate functions?
* Dimos: Backgrounds overlapping ? solution ? 
* David: How do we figure out the location of a button if the button is constantly moving on screen?


### Links

* Add a link to your blog post and sketch here.
* Yutong Zhang(Carlie) -- [Blog] (http://www.carlieyz.com/2016/09/28/transparency-slider/), [The transparency slider (individual work with test pattern)](https://alpha.editor.p5js.org/projects/H1n7rJFT)
* Nate + Kripchak -- [<3 Button] (https://alpha.editor.p5js.org/projects/H1r3Oyca)
* Nate -- [Blog] (http://www.natepadgett.com/2016/09/29/lofty-idea/)
* Kripchak -- [blog](http://www.kripchak.com/2016/10/24/icm-week-3/)
* Chester Dols + Dani Kim -- [Blog](http://www.chesterdols.com/2016/09/29/slider-grid-algorithm/), [GridyGridGrid](https://alpha.editor.p5js.org/projects/ry-kBycp)
* Carlie + Nanou -- [TeamWork] (https://alpha.editor.p5js.org/projects/r1gAICFT)
* Nanou Dimachki -- [blog] (http://www.nanoud.com/?p=185&preview=true), [red] (https://alpha.editor.p5js.org/projects/SkaN1Wda)
* Yuhan-- [Triangle](https://alpha.editor.p5js.org/projects/HJCWTR5p)
* Dimos and David -- [Moving Mountain] (https://alpha.editor.p5js.org/projects/B1Sr8kjT)

## Week 4

### Review

Allison's notes:

* [Transformations and functions](http://creative-coding.decontextualize.com/transformations-and-functions/)
* [Arrays and objects](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Functions](http://creative-coding.decontextualize.com/functions-continued/)

From Shiffman: [Videos 5.1-5.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) cover functions. ("Last year, I emphasized 'JavaScript object literals' over the 'JavaScript Constructor function' for making objects.  I think this was a mistake.  I'll discuss the distinction in class next week and might re-record these videos eventually, but keep that in mind as you watch.  [6.4: The Constructor Function](https://www.youtube.com/watch?v=F3GeM_KrGjI&list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA&index=23) might be the most useful."---Shiffman)

### Assignment

Re-work an existing assignment, using functions to compartmentalize your code. Write at least one function that takes parameters and one function that has a return value. If your existing assignments already make use of functions, or if you don't want to build on existing work, feel free to make a new experiment from scratch. Goals and things to try:

- Break code out of `setup()` and `draw()` into functions.
- Use a function to draw a complex design ([like this](https://alpha.editor.p5js.org/projects/rylf4S5K6)) multiple times with different arguments.
- Write a function to that returns the result of a mathematical operation that you need to do several times in your code.  
- Reorganize "groups of variables" into objects.
- If you are feeling ambitious, try embedding a function into an object.

### Examples

- [bouncing ball with functions example](https://alpha.editor.p5js.org/projects/H1Oq4qta)
- [dice no functions example](https://alpha.editor.p5js.org/projects/ryx70m5tT)
- [dice w/ functions example](https://alpha.editor.p5js.org/projects/S1R44qtT)
- [robots from Getting Started](https://alpha.editor.p5js.org/projects/rylf4S5K6)
- [implementing distance function example](https://alpha.editor.p5js.org/projects/HJgR7UcKa)
- [recursion](https://alpha.editor.p5js.org/projects/Hyevi8ct6)
- [bouncing ball object literal](https://alpha.editor.p5js.org/projects/HJlPnv9Ka)
- [bouncing ball constructor function](https://alpha.editor.p5js.org/projects/r15xwqt6)
- [examples from Getting Started with p5.js](https://github.com/lmccart/gswp5.js-code/tree/master/09_Functions)
- [Learning Processing examples ported to p5.js](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp07_functions)

### Quiz

[An optional quiz](https://itpnyu.github.io/ICM-Quizzes/week4-functions) to test your knowledge if you like.

### Read and watch for next week

Nothing required, read or watch what you find most helpful. Suggestions: 

* Videos 6.1 through 6.11
* Getting Started with p5.js chapters 9-10 (see e-mail re: PDF)

### Questions

* Dols: Can a function put out multiple returns?
* Dols: How do we have changing variables in a function?  Also related, how do we control the trans/rot/scale in a function?
* Dimos: How can we get different results through text on an interactive object? For example: Each time a bouncing ball hits a rail (and different values for each rail or specific point on rail) ?

### Links

Link to your homework assignments here.
* Yutong Zhang(Carlie) -- [AbstractPainting w/ functions(from last week)](https://alpha.editor.p5js.org/projects/SJ2LabAp)
* Dani Kim --- [Blog] (http://www.daniwhkim.com/category/intro-to-computational-media/), [Editor](https://alpha.editor.p5js.org/projects/HkgaCXQC)
* Nanou Dimachki -- [Blog] (http://www.nanoud.com/category/icm/),[Editor] (https://alpha.editor.p5js.org/projects/Sk14RE7R)
* Yuhan-- [Radio] (https://alpha.editor.p5js.org/projects/rypseQEC)
* Dols -- [Blog] (http://www.chesterdols.com/2016/10/10/harmonograph-elliptical-geometry/), [Harmonograph] (https://alpha.editor.p5js.org/projects/rJiVSKu0)
* David --- [Function w Mountains] (http://alpha.editor.p5js.org/projects/B1xKny9a)
* Dimos -- [Mastermind Game] (https://alpha.editor.p5js.org/projects/r1BlT161e)
* Kripchak -- [Trees!!!](http://alpha.editor.p5js.org/projects/ry_fEgoJg), [blog](http://www.kripchak.com/2016/10/24/icm-week-3-2/)
* Nate -- [The Expanse of Space](https://alpha.editor.p5js.org/full/HJer6Dtxx), [Blog] ( http://www.natepadgett.com/2016/10/08/the-expanse-of-space-icm-week-4/ ‎)

## Week 5

### Review

Allison's notes:

* [Arrays and objects](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Objects with methods](http://creative-coding.decontextualize.com/objects-with-methods/) 

See also:

* [Videos 6.1-6.11](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) cover more about objects, arrays, and the constructor function.
* Getting Started with p5.js, chapters 10 and 11.

### Assignment

Arrays and objects allow you to do something new with your programs: keep track
of user action over the course of your sketch's execution. For this week's
assignment, create a sketch that takes advantage of your new skills. The sketch
should allow the user to use clicks, keypresses, etc. to add new elements to
the scene (and potentially to remove them later). Your sketch should use (1) at
least one array and (2) a constructor function that creates objects.

Additionally, in your blog post this week, please include some thoughts on the
synthesis workshop, what you liked or didn't like about it, and any
documentation of what you made.

### Examples

* [Code from videos](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* [Learning Processing in p5.js](https://github.com/shiffman/LearningProcessing-p5.js): Chapters 8-9
* [Getting Started with p5.js](https://github.com/lmccart/gswp5.js-code): Chapters 10-11

Here's [an index of my sketches in the p5.js web
editor](http://alpha.editor.p5js.org/allison.parrish/sketches). Examples from
class can be found here.

### Read and watch for next week

* [Videos 7.1-7.16](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* p5.dom section of Chapter 13 in Getting Started with P5.js
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

### Questions

* Kripchak - Is there an easy way to draw a line pointing at the mouse but keeping it's own, unique length?
* Kripchak - Can you do a splice command within an object? Is that a frowned upon practice??
* Kripchak - Methods for doing delays, timers, etc.
* Carlie - When you save functions to other js files, some of them may cause problem. What kind of function is better to be in a different file? What should we avoid?(like using variables from other files maybe?)
* Carlie - Also more info about time, especially when you want to do the function in certain kind of condition and clear some earlier function at the same time.
* Dols - Can we review multiple .js files and how to reference functions from those files?
* Dols - What are the differences in prototype and constructor functions?  When is one used over another?
* David - How can we upload a different typeface to P5js and be rid of the "communist" Helvetica?  
* David- If I copy and paste code does that still mean I am coding?     
* Nate - How can I create a randomized condition for deleting (splicing?) an object? 
* Nate - Can we haz autosave?  

### Homework links

Add links to your homework (blog post and sketch) here.
* Yutong Zhang(Carlie) -- [Pacman Eating Game](https://alpha.editor.p5js.org/projects/H1jjFz50), [PacmanEatingGame blog](http://www.carlieyz.com/2016/10/13/w5-pacman-eating-game/), [ICM SYNTHESIS blog](http://www.carlieyz.com/2016/10/11/w5-icm-synthesis/)
* Michael Kripchak - [Alien Fuzz Attacks] (https://alpha.editor.p5js.org/projects/ByK7lEnA), [blog] (http://www.kripchak.com/2016/10/12/icm-week-5/)
* Chester Dols - [Blog] (http://www.chesterdols.com/category/icm/), [SimpleConstellation] (https://alpha.editor.p5js.org/projects/rkMQw92R), [Constellation] (https://alpha.editor.p5js.org/projects/SyQUCzTC)
* David Temchulla-- [Jail Break](https://alpha.editor.p5js.org/projects/rkXJXX6C)
* NateDog - [Blog] ( http://www.natepadgett.com/2016/10/13/dots/), [Dots] (http://alpha.editor.p5js.org/projects/H1wXcfaA)
* Yuhan - [shooting balls] (https://alpha.editor.p5js.org/projects/B1vVbMwR)
* dimos - [Deep Sea] (https://alpha.editor.p5js.org/projects/rk3b6IpC)
* Dani --- [Pop My Bubbles (Work in Progress!)] (https://alpha.editor.p5js.org/projects/rJ1igt30)
* Nanou-- [trump&Hillary] (https://alpha.editor.p5js.org/projects/rkQ4dSaR)

## Week 7

### Review

Allison's notes:

* [Browser controls](http://creative-coding.decontextualize.com/browser-controls/)
* [The Elements of HTML](http://hypertext.decontextualize.com/elementary/)
* [CSS with Style](http://hypertext.decontextualize.com/css-with-style/)
* [Your position is clear](http://hypertext.decontextualize.com/your-position-is-clear/)

See also:

* [Tutorial: Intro to HTML and CSS](https://github.com/processing/p5.js/wiki/Intro-to-HTML-and-CSS)
* [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)
* [p5.js DOM library videos](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
* Chapter 13 in Getting Started with P5.js
* [p5.js dom reference](http://p5js.org/reference/#/libraries/p5.dom)
* [CSS reference](http://www.blooberry.com/indexdot/css/propindex/all.htm)

### Assignment

Create a sketch that it uses HTML controls (like buttons, sliders, text input
fields) as a means of modifying the sketch's behavior in real time. (You can
adapt a previous homework assignment for this if you'd like.) BONUS:
Incorporate an HTML control from p5.dom that we didn't talk about in class.
Alternatively or in addition, use p5.dom to modify other elements on the page
(these elements could be added by hand in index.html or dynamically added by
your code.)

### Examples

* [DOM library videos accompanying code](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
* [GSWP5 Chapter 13](https://github.com/lmccart/gswp5.js-code/tree/master/13_Extend)

### Read and watch for next week

Please [watch the video
tutorials](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6a-SQiI4RtIwuOrLJGnel0r)
for working with APIs in p5.js. Review and [contribute to this wiki list of
data sources](https://github.com/ITPNYU/ICM-2016/wiki/Data-Sources) in
anticipation of in-class exercises next week.

To read:

* [p5.js tutorial on loading external data](https://github.com/processing/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
* [Art and the API](http://blog.blprnt.com/blog/blprnt/art-and-the-api), Jer Thorp 

### Questions

* Carlie - How can we upload font file, like ttf file, and use them in p5js instead of embed the google link?
* Carlie - What is the difference between using child() and parent()? Like I have div1 and div2, div1.child(div2) and div2.parent(div1) is the same thing right? Any example to show which one is better to be used in certain condition?
* Carlie - Can we select one of the attributes of an object, get its value, save it in a variable and change it with p5js so that we can controlling CSS animation?
* Carlie - How can we select with attributes like "name", "alt"?
* Dols- How do we customize buttons, sliders, fill box etc.?
* David-  I would like to control the background with a slider? Also I have the same question as Chester.
* Nate - how do we center buttons in CSS? Just with "style"?

### Homework links

Add links to your homework (blog post and sketch) here.
* Yutong Zhang(Carlie) -- [Advanced Pacman Eating Game](https://alpha.editor.p5js.org/projects/SJUUDvVyl)
* Michael Kripchak -- [Let it Snow!.. Nah for real, we didn't write an accumulation function so just let it snow](https://alpha.editor.p5js.org/projects/SJw7eev1g), [blog](http://www.kripchak.com/2016/10/21/icm-week-7/)
* CHESTER DOLS -- [somthing here](https://alpha.editor.p5js.org/projects/HyBBviLkl)
* Dani Kim --- [My To-Do List] (https://alpha.editor.p5js.org/projects/SkG7A0Iyg)
* Nate -- [Question] (http://alpha.editor.p5js.org/projects/HkUDXRvJe), [Blog] (http://www.natepadgett.com/2016/11/01/using-html-css/)
* Dimos -- [Disco People] (https://alpha.editor.p5js.org/projects/Hk_Jun8yl)
* Nanou -- [Trump/Hillary reworked] (http://localhost:3000/)
* Yuhan -- [shooting balls..] (https://alpha.editor.p5js.org/projects/B1vVbMwR)
* David --- [etch a sketch] (https://alpha.editor.p5js.org/projects/S17ZPaPyg) Hello from the West Coast!

## Week 8

### Review

Allison's notes:

* [Arrays, objects and working with data](http://creative-coding.decontextualize.com/arrays-and-objects/)
* [Getting data from the
  web](https://gist.github.com/aparrish/9ee0dcb3c9c74f4e3e90#Getting-data-from-the-web)
  (just this section, ignore stuff before and after, it's for Python, not
  Javascript!)

See also:

* [Loading external files](https://github.com/processing/p5.js/wiki/Loading-external-files:-AJAX,-XML,-JSON)
* [More about data and APIs](http://shiffman.net/a2z/data-apis/)

As always, all in-class examples can be browsed [here](https://alpha.editor.p5js.org/allison.parrish/sketches).

[Here's the CSV we used in
class.](http://creative-coding.decontextualize.com/sketches/teams_UTA_2015_games_teams_games.csv)

### Assignment

Create a sketch that loads external data (whether from an existing file or
through a web API). Interpret this data visually or interactively.

Look here for potential data sets:

* [Datasets Subreddit](https://www.reddit.com/r/datasets/)
* [NYC Open Data](https://nycopendata.socrata.com/)
* [Data.gov](http://www.data.gov/)
* [ProgrammableWeb](http://www.programmableweb.com/)
* [List of open APIs](http://en.wikipedia.org/wiki/List_of_open_APIs)
* OpenWeatherMap - http://openweathermap.org/API
* NYTimes - http://developer.nytimes.com/
* The Guardian - http://www.theguardian.com/open-platform
* flickr - https://www.flickr.com/services/api/
* MTA - http://web.mta.info/developers/developer-data-terms.html#data
* Foursquare - https://developer.foursquare.com/
* [Museum APIs list](http://museum-api.pbworks.com/w/page/21933420/Museum%C2%A0APIs)
* [Cornell bird data](https://confluence.cornell.edu/display/CLOISAPI/eBird-1.1-RecentNearbyObservations)
* [Corpora project](https://github.com/dariusk/corpora/)

### Read and watch for next week

* [Videos 10.1-10.8](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)
* [Videos 11.1-11.7](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW)
* Chapter 7 in Getting Started with P5.js

### Questions

* Carlie - More explanation about using XML?
* Carlie - how to get the i value in a loop if a element is clicked and use it to control another array?
* Carlie - The OpenWeatherMap json is not working ... And can we use variable to complete the json link?
* Nate - I want to take data from a particular block of JSON from a larger file and create a histogram of it without needing to separately call each block of the chart. Would this be done with a for loop that ends when the program runs through **only** the block I want to use?  
* Dols - How do we push values into an array?

### Homework links

Add links to your homework (blog post and sketch) here.
* Yutong Zhang(Carlie) -- [City Weather](http://alpha.editor.p5js.org/projects/rkbYCx1le), [Poem Generator](https://alpha.editor.p5js.org/projects/rJF0DTYke)
* Chester Dols -- [baby](https://alpha.editor.p5js.org/projects/HyzFG-1ee)
* Dani Kim --- [Blegh] (https://alpha.editor.p5js.org/projects/ByeKkgyel)
* Yuhan--- [GifSeeker] (https://alpha.editor.p5js.org/projects/ry82YnJxl)
* Kripchak -- [Game Review Data - GitHub](https://github.com/kripchak/Week08_HW_01), [blog](http://www.kripchak.com/2016/10/28/icm-week-08-data-analysis-and-vizualization/)
* Nate -- [Police Violence] (https://alpha.editor.p5js.org/NateP/sketches/r15HOJWVe), [Blog] ( http://www.natepadgett.com/2016/11/15/icm-csv-test-map…-police-violence/)

## Week 9

### Review

Allison's notes:

* [Media: Images and sound](http://creative-coding.decontextualize.com/media/)
* [Working with video](http://creative-coding.decontextualize.com/video/)

See also:

* Chapter 7 in Getting Started with p5.js.
* [p5.js sound tutorials](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aFcVjlDAkkGIixw70s7jpW)
* [p5.js video and pixels tutorials](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6aKKsDHZdDvN6oCJ2hRY_Ig)
* [p5.sound reference](http://p5js.org/reference/#/libraries/p5.sound)
* [Video/capture: p5.MediaElement reference](http://p5js.org/reference/#/p5.MediaElement)

As always, all in-class examples can be browsed [here](https://alpha.editor.p5js.org/allison.parrish/sketches).

Media used in class:

* ["I was wrong"](http://creative-coding.decontextualize.com/sketches/iwaswrong.mp4)
* Kitty: [JPEG version](http://creative-coding.decontextualize.com/sketches/kitty.jpg) and [PNG version](http://creative-coding.decontextualize.com/sketches/kitty_transparent.png) ([original, used under creative commons license](https://www.flickr.com/photos/makoto-suzuki/8750156403))
* [Filet-O-Fish](https://commons.wikimedia.org/wiki/File:Filet-O-Fish_transparent.png)
* [Meow](http://creative-coding.decontextualize.com/sketches/meow.mp3) ([source](https://freesound.org/people/Yoyodaman234/sounds/156643/))
* [Kick](http://creative-coding.decontextualize.com/sketches/kick.mp3), [snare](http://creative-coding.decontextualize.com/sketches/snare.mp3), [hihat](http://creative-coding.decontextualize.com/sketches/hihat.mp3)

### Assignment

Create a sketch that uses external media. Once you've mastered the basics by
making prototype sketches that play sounds, draw images to the screen, scrub
video, etc., think a bit more deeply about how the *data* in the media can be
used, beyond its most evident affordances. Interpret the media accordingly.
BONUS: *Don't* make a video mirror or a sound board.

Examples:

* [Slitscan](https://alpha.editor.p5js.org/projects/rJjgsFAJg)
* [Checkbox mirror](https://alpha.editor.p5js.org/projects/BJ0SYt01g)
* [Sound synthesis](https://alpha.editor.p5js.org/projects/BJpSZ9Cyg)
* [Major scale](https://alpha.editor.p5js.org/projects/rJ-yV90Jx)
* [Mic input](https://alpha.editor.p5js.org/projects/Hy5Ob90Jl)
* [FFT Spectrum](https://alpha.editor.p5js.org/projects/ryDPG9Ayl)

Further reading:

* [Learning Processing video tutorials](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp16_video)
* [Learning Processing sound tutorials](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp20_sound)

Inspiration

* [Camille Utterback](http://camilleutterback.com/category/projects/)
* [Mileece](https://vimeo.com/mileece)
* [Golan Levin](http://www.flong.com/projects/)
* [Zach Lieberman](http://thesystemis.com/projects/)
* [Danny Rozin](http://www.smoothware.com/danny/)
* [Nam June Paik](https://www.youtube.com/results?search_query=nam+june+paik)

### Questions

Add your questions here.
* DOLS: Can we use the MousePress function to change images used as textures?  I'm guessing this can be done by changing the name of the "string/file name" when the mouse is clicked with a callback function, but I couldn't get it to work...
* David: Is there a way we can call images from an API into a drawn object?
* Nate: Is it possible to play just audio from external embedded source? Like if I wanted to embed a youtube video but only play the audio.
* Carlie: When to use int?
* Carlie: How to use particle library?

### Homework links

Add links to your homework (blog post and sketch) here.
* Yutong Zhang(Carlie) -- [Particles Moving Painting w/ mic sound](https://alpha.editor.p5js.org/projects/ryIUuPuxe), [Particles Line Painting w/ mic sound](https://alpha.editor.p5js.org/projects/HyWWi_Oex)
* So cool CARLIE!!!!
* Chester Dols -- [GumbyCube] (https://alpha.editor.p5js.org/full/rkC9rlYel)
* David Temchulla --- [basketball] (https://alpha.editor.p5js.org/projects/rJTLAfLgl)
* Yuhan--- [dancinfg Shiffman] (https://alpha.editor.p5js.org/projects/r1irQxFex)
* Dani --- [Think Inside the Box] (https://alpha.editor.p5js.org/projects/rJcwTbYxl)
* Nate --- [Dot-matrix Webcam] (https://alpha.editor.p5js.org/projects/rJMQi6dxl), [Blog] ( http://www.natepadgett.com/2016/11/03/fun-with-webcams-icm-week-9/)

## Week 10

### Mobile notes

* [Allison's notes on
  mobile](http://creative-coding.decontextualize.com/mobile/) (note: somewhat
  out-of-date, includes unnecessary notes on remote development)

Examples from class:

* [touchIsDown](http://alpha.editor.p5js.org/projects/HyiehWOeg)
* [touchX and touchY](http://alpha.editor.p5js.org/projects/By0rRZ_xg)
* [Touch callbacks](http://alpha.editor.p5js.org/projects/BJ2E1fdll)
* [Multitouch](http://alpha.editor.p5js.org/projects/SkHh1zOlx)
* [Device rotation](http://alpha.editor.p5js.org/projects/Bk_HlMdgl)

Other examples and notes on [the class
syllabus](https://github.com/ITPNYU/ICM-2016).

### Review for next week

* [Text and type](http://creative-coding.decontextualize.com/text-and-type/)
* [Intro to RiTa.js](http://creative-coding.decontextualize.com/intro-to-ritajs/)

### Final project advice

Your final project should demonstrate mastery of the technical content of the
class. You should develop an idea that is of interest to you and serves to
advance your own research or artistic practice. Some advice:

* Make the smallest project possible (but no smaller). Be mindful of your own
  capabilities and the amount of time you can reasonably devote to the project. A
  smaller project that works well and clearly expresses an idea or proves a point
  is much better than an incomplete attempt at a larger project.
* Consider your audience. Who are you making the project for? How do you expect
  your audience to interact with your piece? What will their experience be like?
  Think about making a project intended just for you, or for a friend, or a small
  community. You don't have to make something intended for a general audience.

Keep in mind that you are encouraged to collaborate on your final project. You
can do this with anyone in any ICM section. You can also combine your project with
your final project for Physical Computing (or another class). In either case, make
sure it's clear from your documentation who your collaborators are and what other
classes you're targeting with the project.

### Final project proposal

For next week, create a proposal for your final project. Be prepared to present
for a few minutes on your idea, preferably with visual aid. Show us your
inspirations or make a prototype (even if it's just on paper). Have an idea for
a title in mind. Document your proposal on your blog and post a link to it below.

[Here are some sample final project proposals](https://github.com/ITPNYU/ICM-2016/wiki/Final-project-samples).

### Links to proposals

Add a link to your final project proposal below.
* Yutong Zhang(Carlie) -- [Final Proposal](http://www.carlieyz.com/2016/11/10/final-project-proposal/)
* Dimos -- [Dream Machine](http://www.dimosthenium.com/2016/11/10/final-project-icm/)
* Nate -- [Final Project Proposal] (http://www.slideshare.net/secret/xIPV6ng7VGVFMi)
* Nanou -- [Bad Mouth] (http://www.nanoud.com/category/icm/)
* Yuhan -- [Final Proposal] (http://www.yuhanzhang.space/icm/)
* David -- [Final Project] (http://www.davidtemchulla.com/commodities)
* Dols -- [Tamagotchi] (https://www.google.com/search?q=tamagotchi&biw=1280&bih=703&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjem-GHg5_QAhWK5IMKHTsCDhUQ_AUIBygC); [Boids](https://p5js.org/examples/simulate-flocking.html)
* Kripchak -- [Final Project Title: Indecisiveness (aka Too Many Proposals) ] (http://www.kripchak.com/2016/11/10/icm-final-project-proposals/)
* Dani --- [Final Project Proposal] (https://docs.google.com/presentation/d/16d6PtCCYJyAm5DISs71-wLMbjnGtj3Tl7j7oz8UT4r0/edit?usp=sharing)

## Final Project Documentation

* Final project presentations are **Thursday, December 8th**. In class presentations will be approximately 7 minutes each, I will be strict about the time.
* Please post your final project documentation to a web page (blog post is fine) and link next to your name below. This is due **Friday, December 16**.
* It's up to you to figure out how to best document your project, here are some loose guidelines if you aren't sure what to include.
    * Title
    * Brief written description
    * Visual Documentation: sketch running online, images, video, etc.
    * References: links to related projects, code samples, etc.
    * Source code (please cite your sources in the code comments)

*[Chester Dols](http://www.chesterdols.com/category/icm/) and [Carlie Zhang](carlieyz.com) || Social Media Sustained Ecology

*David Temchulla Final Project - Final Project (http://alpha.editor.p5js.org/davidtemchulla/sketches/H1xWUdVDXg)

*Dimos Markopoulos - Final Project (https://alpha.editor.p5js.org/dimosthenium1/sketches/B1_tUQvmg)

*[Nate Padgett] (http://www.natepadgett.com/2016/12/16/icm-final-project-slingshot/) and [Michael Kripchak] (http://www.kripchak.com/2016/12/16/icm-final-project-writeup/)- SlingShot

*Yuhan Zhang-[Final Project] (http://yuhanzhang.space/2016/09/22/icm-week-2/)

*Nanou -[Final Project] (http://www.nanoud.com/category/icm/)