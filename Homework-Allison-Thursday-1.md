## Guidelines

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

* Jacquelyn Zen - Can textAlign() be explained a little more?

> So if you write textAlign(LEFT), you are aligning the left edge of your text to the x value you give in text(). If you write textAlign(RIGHT, TOP), you are aligning the right edge of your text to the x value and the top of edge of the text to the y value.

* Jeff Park - If you have drawn a group of shapes that are supposed to work together, is there a function in which you can edit them all at once, say to move them all together from point A to point B?

> I'm not sure if you've gotten to variables or not, but I created a variable for position X and position Y. I then drew my sketch based off of these positions by adding or subtracting from position X or position Y. For example, if  var positionX = 3; then when I draw ellipse(positionX, positionY, 50, 50); but I want the ellipse's position to be at 7 on the x axis, I write ellipse(positionX + 4, positionY, 50, 50);. That way, you can move your sketch anywhere and everything moves relative to your positionX and positionY. 

> You could also use translate(x, y); but understand that this translates the coordinates and not the pixels of the sketch- Steven Simon 

* Dominic Barrett - In the tutorial videos, an example of using fill() is given. Shiffman shows that if you call fill() after the rect() is made, the rect() will not get that fill() color. (Tutorial 1.3, ~@9:30 mark) However, I've seem some behavior that doesn't seem consistent. When I call strokeWeight(), it seems to retroactively assign it's properties to the shapes before it. I've made an example here:
https://alpha.editor.p5js.org/projects/ryluZomh
Based on the fill() usage, I would expect only the shapes after the strokeWeight() to receive those qualities in a similar way. But that doesn't seem to be the case. Any reason why that is?

> I think it is because you never state in your program that you don't want a stroke on particular shapes. By default, it gives everything a stroke because you've stated that you want a stroke. Try adding noStroke(); at the beginning of your program before background(210); and see if that does it. - Steven Simon

* Bryan Hsu - Is there an easier way to rotate objects without having to rotate, translate, de-translate, de-rotate? I had trouble trying to make some of my objects dynamically rotate based off of the initial size of the canvas, so I ended up trial and erroring the rotate/translate values until I got what I wanted. 

* Pilar Gomez- This is a bit embarrassing. But, are there any geometry resources/cheatsheets 101/for dummies or/and drawing on a cartesian plane tutorials that go beyond squared illustrations that I can have in handy for this class?

* Laura - Why does the call createCanvas( ) live in the initial setup function? The drawing appears unchanged if createCanvas( ) is moved to the draw function, but does its location in the initial function serve an actual purpose? Or is it more a matter of organization and syntax? 

* Siman - How to get ride of the extra line that connected two curve when using bezierVertex()? 

* Lindsey Piscitell - Is there a looping mechanism that I can implement so that I can run my code without having to manually put the coordinates of, for instance, 50 different circles (asking for a friend :-)

* Chris Hall — Is there an easy way to mirror an image programmatically along an axis on the canvas? What I have been doing is the following: If I'm wanting to mirror a triangle on the y-axis I would take each x-axis point on the shape and subtract that value from the entire length of the canvas to get the mirrored x-axis points. For example if x = 20 for point 1 on triangle 1 and the canvas is 200, point 1 on triangle 2 would equal 180.  When many shapes are to be mirrored, this can start to get very tedious :)

* Lindsey Daniels - When working with vector objects in illustrator you can merge and subtract them, is there a way to do this here? Say to create a hole in something?

* Hayeon (Mona) Kim - def curious about looping mechanism since I created so many dots.

### Add Your Homework
* Allison Parrish -- [documentation](http://example.com), [Elegant Composition](https://alpha.editor.p5js.org/projects/SyzYISCi) -- any other comments

* Steven Simon -- [Blog] (http://stevenraysimon.com/itp/compMedia.html), [Mickey Mouse](https://alpha.editor.p5js.org/projects/Sy_4KXk3)

* Dominic Barrett -- [icm 2016 blog] (http://www.dominicbarrett.com/itpblog/?cat=icm), [Morrocan Tile Sketch](https://alpha.editor.p5js.org/projects/rJb0SDQn)

* Jeff Park - [ICM Blog] (http://www.jeff-park.com/2016/09/13/drawing-with-code/), [Space scene #1] (https://alpha.editor.p5js.org/projects/ryUdcgf2) 

* Bryan Hsu - [documentation] (http://www.bryanhsu.com/blog?category=Intro+to+Comp+Media), [Tetrigo] (https://alpha.editor.p5js.org/projects/SybNJPI3) 

* Jacquelyn Zen -- [Documentation] (http://jackiezen.com/ICM/#week1), [Hot Dog Cart] (https://alpha.editor.p5js.org/projects/SkgtDoXyn)

* Laura Kerry - [Blog] (http://www.laurakerry.com/category/icm/), [Rubin Vase] (https://alpha.editor.p5js.org/projects/ByBIpLDn)

* Siman Li - [Blog] (http://www.simanly.com/category/computational-media/), [Little Monster] (https://alpha.editor.p5js.org/projects/HkqOAaWn)

* Richard Lapham - [my blog post] (http://www.richardlaphamblog.com/?p=125), [Riley Moster] (https://alpha.editor.p5js.org/projects/Bk0c54On)

* Lindsey Piscitell - [my blog post] (http://www.lindseypiscitell.com/category/icm/), [City Cat City Mouse] (https://alpha.editor.p5js.org/full/ryuH3LD3)

* Lindsey Daniels - [Blog Post] (http://www.lindseydoes.com/2016/09/15/welcome-to-p5-js/), [Cheese Face] (https://alpha.editor.p5js.org/projects/HyRYFH_2) 

* Chris Hall - [Computation] (http://www.chrissyelie.com/2016/09/15/computation-first-attempt-at-p5-js/), [Fire Fox] (https://alpha.editor.p5js.org/projects/BkdecqN3)

* Pilar Gomez [Blog post] (http://pilargomezruiz.com/2016/09/13/coding-to-reveal-the-complex), [mexican doll sketch](https://alpha.editor.p5js.org/projects/r1hbi_61l)

* Hayeon (Mona) Kim -[blog]( http://www.hayeonkimdesigns.com/icm-blog/ ), [pacman] (https://alpha.editor.p5js.org/projects/SJ6zONw2)

* Grau Puche - [ICM is Coming](http://graupuche.info/itp.blog/2016/09/15/3-icm-is-coming/), [Not so different](https://alpha.editor.p5js.org/full/HkHelBd3)

* Anne-Michelle Gallero - [Blog] (http://www.a-m-gallero.com/2016/09/09/icm-week-1-9-8/), [Sol](https://alpha.editor.p5js.org/full/SJxdyN_h), [Sol a week later] (https://alpha.editor.p5js.org/projects/ByxLCRqgT)

* Yueping Wang - [Blog] (https://yuepingwang.wordpress.com/2016/09/14/week-1-drawings/)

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
* Steven Simon - Is there a way to have a random color background every time the page loads without the draw function redrawing the background color every second? I've tired accomplishing this several ways already and have even played with the randomSeed function but nothing seems to work. I cannot use noLoop(); or kill the frameRate because it kills the code running below it. I need the background to continuously draw since I have objects moving, but I want the background to be only one color per page load.
I have this, and right now it picks the same background every time I run the code:

        var RandomBackground = function(){
	         this.rNum = random(0, 255);
	         this.r = random(0, 255);
	         this.g = random(0, 255);
	         this.b = random(0, 255);
	
	        this.drawBackground = function(){
		      randomSeed(this.rNum); // Without this, a new background color is drawn every frame
		      background(this.r, this.g, this.b);
	        }
         }

        function draw() {
	        var myRandomBackground = new RandomBackground();
	        myRandomBackground.drawBackground();
	        var mickey = new MickeyMouse(335, 261);
	        mickey.drawMickey();
        }
* Bryan Hsu - I noticed that after leaving my sketch on for a long time in the background, it would use up a lot of processing power (most likely due to loops running over and over again and drawing bigger and bigger objects) and slow down my computer. Is there any way to efficiently create a sketch with loops without causing these slow downs?

* Jacquelyn Zen - Why is it that colors cannot be declared as global variables as seen in [this example](https://p5js.org/examples/examples/Color_Color_Variables.php)? 

* Siman Li - Can I  constantly draw more and more one shape on X axis and let them all move on the X axis at the same time?

*Pilar Gomez- If I have a set of given objects and I want to change them to other shapes each time I run the program, how can I achieve this (example, I have two flowers with a certain behavior–turning in their own axis, and the next time I run the program I want it to be two apples, at the same location, with the same behavior). 

* Richard Lapham - I had trouble making RGB values interactive without making a grey scale (which happens when all three values are the same). 

### Homework Links
   * Your Name -- [Title of Blog Post](Link to Blog Post), [Title of Sketch](Link to Sketch) -- any other comments

* Bryan Hsu [Animated p5.js](http://www.bryanhsu.com/blog/2016/9/21/intro-to-comp-media-animated-p5js), [Tetrigoooooo](https://alpha.editor.p5js.org/projects/HJZ3Evla)

* Dominic Barrett [ICM Homework 2: Movement](http://www.dominicbarrett.com/itpblog/?p=55), [Circles-Lines-Size-Time](https://alpha.editor.p5js.org/projects/HkTF0Khh)

* Jacquelyn Zen --  [Documentation](http://jackiezen.com/ICM/#week2), [Animated Hot Dog Cart](https://alpha.editor.p5js.org/projects/SkgtDoXyn)

* Jeff Park - [Documentation](http://www.jeff-park.com/2016/09/21/animation-with-variables/), [UFO crash] (https://alpha.editor.p5js.org/projects/r1f5d8lp)

* Siman Li - [Documentation](http://www.simanly.com/2016/09/20/class-2-fishes/), [Fishes] (https://alpha.editor.p5js.org/projects/SJKyKa32)

* Steven Simon -- [Blog] (http://stevenraysimon.com/itp/compMedia.html), [Mickey Mouse Random Background](https://alpha.editor.p5js.org/projects/SyY272ga)

* Laura Kerry - [Blog] (http://www.laurakerry.com/category/icm/), [Plastic Bag] (https://alpha.editor.p5js.org/projects/H1WcAOla)

* Richard Lapham - [Blog](http://www.richardlaphamblog.com/2016/09/22/interactive-p5-sketch/), [Rando] (https://alpha.editor.p5js.org/projects/BkwSc3gT) 

* Lindsey Daniels - [Blog](http://www.lindseydoes.com/2016/09/22/making-things-move-with-p5/), [I am Not a Fish] (https://alpha.editor.p5js.org/projects/rJnIaBnn)

* Hayeon (Mona) Kim - [blog](http://www.hayeonkimdesigns.com/2016/09/22/week3-icm-pacman/),[pacman!](https://alpha.editor.p5js.org/projects/B1m-cpla)

* Yueping Wang - [Blog] (https://yuepingwang.wordpress.com/2016/09/22/week-2-kill-the-bugs-in-p5-js/); [Kill the Bugs (1)] (https://alpha.editor.p5js.org/projects/Sy3SkQZa), [Kill the Bugs (2)] (https://alpha.editor.p5js.org/projects/BkPbeMW6)

* Anne-Michelle Gallero - [ blog ] (http://www.a-m-gallero.com/2016/09/22/icm-week-2-variables/), [ Wonka ] (https://alpha.editor.p5js.org/projects/Hyi8PJbp)

* Pilar Gomez [blog](http://pilargomezruiz.com/2016/09/22/a-simple-sketch-to-practice-some-behaviors/), [sketch] (https://alpha.editor.p5js.org/projects/rJn9kvbT)

* Chris Hall [Blog] (http://www.chrissyelie.com/2016/09/22/movement-in-sketch/), [Horus] (https://alpha.editor.p5js.org/projects/rJ1KsDWp)

* Lindsey Piscitell [Blog] (http://www.lindseypiscitell.com/category/icm/), [Kitty Has A Nightmare] (https://alpha.editor.p5js.org/projects/rkHlu--p)

* Grau Puche [Blog] (http://www.graupuche.info/blog/blog5_nsd2.html), [NSDv2] (https://alpha.editor.p5js.org/projects/H1YoORYT)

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

* Richard Lapham - In a nested array, how does the division of two complex variables happen? I came across an array (distances[x][y]) that was equal to (distance/maxDistance). Each of these are a variable that when expanded looks like: dist(width/2, height/2, width, height); / dist(width/2, height/2, x, y). Do each of these variables turn out one value that is then used in the division, or are similar arguments divided by each other? [(image for clarification)](http://www.richardlaphamblog.com/2016/09/24/icm-question/)

* Richard Lapham - sorry one more question. I used a tool called "Focused", that determines if your sketch can receive keyboard and mouse input. My sketch does not - maybe because it uses a nested array. Is there anyway to allow for interaction? 

* Jeff Park - why do we want to add functions to our objects? In the Shiffman video, he adds the move() and display() functions into the bubble object. Does this free up move() and display() for other objects as well? For example, if I have move() and display() as functions of the bubble object, can I also have a move() and display() as functions of, say, a ball object() in the same sketch? Can I have a move() and display() function on their own as well? 

* Siman Li - Can variables be used as the translate parameters?

* Jacquelyn Zen & Chris Hall - Is it possible to manipulate the individual elements within for loops?

* Laura Kerry & Lindsey Daniels - Is there a way to reference each elements in a loop after it has been drawn, even though the loop has continued on?

*Pilar Gómez- can you define constants instead of variables as in the Arduino IDE?


### Links

* Add a link to your blog post and sketch here.

* Yueping Wang and Pilar Gomez - [Bauhaus Patterns] (https://alpha.editor.p5js.org/projects/SJmA92r6);[Pilar's post](http://pilargomezruiz.com/2016/09/29/first-collaborative-project-at-icm-bauhaus-pattern/);

* Bryan Hsu and Grau Puche Recarens - [Breathe In and Out] (https://alpha.editor.p5js.org/projects/SyZG0BV6);[Grau's post] (http://www.graupuche.info/blog/blog9_team.html);

* Jacquelyn Zen & Chris Hall - [Cats Galore] (https://alpha.editor.p5js.org/projects/HJWFwcKa), [Jackie's Documentation] (http://jackiezen.com/ICM/#week3), [Chris' Blog Post] (http://www.chrissyelie.com/category/intro-to-computational-media/)

* Laura Kerry & Lindsey Daniels - [Button Factory] (https://alpha.editor.p5js.org/projects/HJvinnt6), [Lindsey's Blog] (http://www.lindseydoes.com/2016/09/29/buttons-on-buttons/) 

* Lindsey Piscitell & Dominic Barrett - [Mouse Cheese Trap] (https://alpha.editor.p5js.org/projects/HyymhZqT) , [Dominic's Blog Post] (http://www.dominicbarrett.com/itpblog/?p=83),[Lindsey's Blog Post] ( http://www.lindseypiscitell.com/2016/09/29/icm-interactive-artwork/)

* Siman Li & Mona Kim - [Clocks] (https://alpha.editor.p5js.org/projects/Sk-_-gq6) , [Siman's Blog Post] (http://www.simanly.com/2016/09/29/class-3-clocks/)

* Jeff Park & Richard Lapham - [Color-changing fish tackles] (https://alpha.editor.p5js.org/projects/S1nkGo_p), [Jeff's blog post] (http://www.jeff-park.com/2016/09/28/playing-with-loops/), [Richard's blog](http://www.richardlaphamblog.com/2016/09/29/funky-ellipses/)

* Steven Simon & Anne-Michelle Gallero - [Window Shades] (https://alpha.editor.p5js.org/projects/HJ_-2icp), [Michelle's blog post] (http://www.a-m-gallero.com/2016/09/29/icm-week-3-repetition-with-variation/), [Steven's blog post] (http://www.stevenraysimon.com/itp/compMedia.html)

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

Add your questions here.

Working with objects, it seems like "this." gets used a lot. It seems repetitive, which Allison says should remind us of our inner "lazy programmer". Should we be using "this." frequently, or are there ways around it?
-Dominic

* Grau Puche - I trying to vary color gradually of the contents of a for loop by creating a new one, but it does not work, and I don't see where the problem is. [THIS!] (https://alpha.editor.p5js.org/projects/HJBNaa9a)

* Jacquelyn Zen - Can push() and pop() within nested for loops be explained a bit?

* +1 Also frame rates within nested for loops. -Lindsey P.

* Lindsey D - I'm having trouble storing color as a variable and I'm not sure why.... Example in hw

* Pilar- Can we try embedding an image to a sketch in class? I haven't been able to do this, and I have tried both loading from a local server and from a url :( 

* Bryan - I'm having some trouble initializing arrays and objects as global variables. They only work if I declare them globally and then init them in setup().

### Links

Link to your homework assignments here.

* Jeff Park - [Burger munch] (https://alpha.editor.p5js.org/projects/HkrDjTAp), [Blog post] (http://www.jeff-park.com/2016/10/04/making-a-game-with-functions/)

* Dominic Barrett - [Re-worked Circles and Lines sketch](http://alpha.editor.p5js.org/projects/rJw1Igja), [Blog Post](http://www.dominicbarrett.com/itpblog/?p=101) 

* Steven Simon -- [Blog] (http://stevenraysimon.com/itp/compMedia.html), [iPod](https://alpha.editor.p5js.org/projects/Sy_4KXk3)

* Bryan Hsu -- [Blog] (http://www.bryanhsu.com/blog/2016/10/6/intro-to-comp-media-kissboy), [Kissboy](https://alpha.editor.p5js.org/projects/rJWa49hp)

* Lindsey Piscitell -- [Blog] (http://www.lindseypiscitell.com/2016/10/06/week-4-city-cat-city-mouse-revisited/) , [CityCat CityMouse Refined] (https://alpha.editor.p5js.org/projects/rJehYYQ7R)

* Hayeon (Mona) Kim - [festive pacman](https://alpha.editor.p5js.org/projects/SJi_1uXA)

* Siman Li - [fishes](https://alpha.editor.p5js.org/projects/HkdXGuQ0)   [Blog] (http://www.simanly.com/2016/10/06/class-4-re-code-the-fishes/)

* Laura Kerry - [Rubin Vase, Take 2] (https://alpha.editor.p5js.org/projects/HJufs5lA)

* Lindsey Daniels - [Still Cheese Face] (https://alpha.editor.p5js.org/projects/ry8Ht8m0)

* Richard Lapham - [golden flower] (https://alpha.editor.p5js.org/projects/BJT2-JNA), [blog] (http://www.richardlaphamblog.com/2016/10/06/not-quite-nature-of-code/)

* Anne-Michelle Gallero - [clocks] (https://alpha.editor.p5js.org/projects/r1f7EJ4R), [blog] (http://www.a-m-gallero.com/2016/10/06/icm-session-4-functions/)

* Pilar Gómez- [bouncing ball-rework with functions](https://alpha.editor.p5js.org/projects/HkGvlJ4A)
* Chris Hall - [fire fox version 2] (https://alpha.editor.p5js.org/projects/SyJtrCmR), [blog] (http://www.chrissyelie.com/2016/10/06/reworking-the-fire-fox/)

* Jacquelyn Zen - [I TRIED] (https://alpha.editor.p5js.org/projects/B1uAsPd3), [Documentation](http://jackiezen.com/ICM/#week4)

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

* Can we go over the code for video capture as laid out in the p5.js book? My camera turns on but no image turns up...
* Jacquelyn Zen - How can I give varying random speeds to each new object that is created? +1 for this comment - Chris Hall
* Can we time how long an action has been happening? if the user has been doing this specific thing for x amount of time, do this...

### Homework links

Add links to your homework (blog post and sketch) here.

* Jacquelyn Zen - [Camping in the Woods](https://alpha.editor.p5js.org/projects/Byvb_UuA), [Documentation](http://jackiezen.com/ICM/#week5)

* Steven Simon - [Pop the Balloons](https://alpha.editor.p5js.org/projects/rJsZYSoC), [Documentation](http://stevenraysimon.com/itp/compMedia.html)

* Dominic Barrett - [Sound Balls](http://alpha.editor.p5js.org/projects/SkcYoLKR), [Blog Post](http://www.dominicbarrett.com/itpblog/?p=112)

* Jeff Park - [Snowflakes] (https://alpha.editor.p5js.org/full/rJe5ToIn0), [Blog post] (http://www.jeff-park.com/2016/10/13/snowflakes-and-synthesis/)

* Chris Hall - [Autumn in New York] (https://alpha.editor.p5js.org/projects/SyHISvhC), [Blog Post] (http://www.chrissyelie.com/2016/10/13/arrays-objects/?preview_id=332&preview_nonce=d6266f9607&_thumbnail_id=-1&preview=true)

* Bryan Hsu - [Kissboy 2] (https://alpha.editor.p5js.org/projects/BJltko3R), [Blog] (http://www.bryanhsu.com/blog/2016/10/13/intro-to-comp-media-kissboy-2)

* Mona Kim - [moving pattern] (https://alpha.editor.p5js.org/projects/rk0WP23A), [Blog] (http://www.hayeonkimdesigns.com/2016/10/13/icm/)

* Laura Kerry - [Tree-ish] (http://alpha.editor.p5js.org/projects/r1qgkO2R), [Blog] (http://www.laurakerry.com/2016/10/13/tree-ish/)

* Pilar Gomez- [Synthesis blog post] (http://itp.pilargomezruiz.com/2016/10/12/synthesis-etch-a-sketch-potentiometers/), [HALP] (https://alpha.editor.p5js.org/projects/B1v8EmpA)

* Anne-Michelle Gallero - [Election 2016] (https://alpha.editor.p5js.org/projects/r1dxVfaC), [Blog] (http://www.a-m-gallero.com/2016/10/13/icm-week-5-arrays-and-objects/), [Synthesis] (http://www.a-m-gallero.com/2016/10/12/icm-pcom-synthesis-week-5/)

* Grau Puche - [I think I know how it works...] (http://alpha.editor.p5js.org/projects/HyPNb7TC), [blogpost] (graupuche.info/blog/blog14_object.html)

* Lindsey Daniels- [Non-working Drop Flowers :(] (https://alpha.editor.p5js.org/projects/r1B_i-aA)

* Richard Lapham - [Spinny Flower](https://alpha.editor.p5js.org/projects/B17Z9LSR), [blog](http://www.richardlaphamblog.com/?p=392)

* Siman Li - [Smash that Mac](https://alpha.editor.p5js.org/projects/r1HefecR), [blog](http://www.simanly.com/2016/10/13/class-5-smash-that-mac/)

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

* How can you make the p5.dom elements to stay in the assigned position in the sketch even if you move it, my homework is an example of what I want to avoid - Grau

* If you have an array of p5 objects (like Triangles, Rects, Ellipses), how do you iterate through these arrays and show these shapes? - Jeff P

* I'm creating HTML elements and would like to center them within their line. When trying to center a textInput DOM element, I create it in p5 and then do textInput.style('margin','auto'); It doesn't seem to work, and I looked up a bunch of other ways to center elements with CSS styles but I haven't found one that works (that isn't absolute positioning). Any way to accomplish this? - Dom B

* How do you add already created elements (buttons/text fields) into a created div? I also want to center these elements on the page. - Bryan

* For some reason, I could not drag and drop using the select('#myDiv'); tag. The code worked, as seen in [Shiffman's video] (https://www.youtube.com/watch?v=o4UmGrPst_c) but I had to use the entire canvas as my drag and drop area, and use regular JavaScript for my form elements. Can this be discussed on how to make this work? - Steven

* Can we please go over how to separate the css properties in a css sheet (versus using css in a .js or html document)? - Richard 

### Homework links

Add links to your homework (blog post and sketch) here.

* Bryan Hsu - [Morso](https://alpha.editor.p5js.org/full/r1Cno2HJg), [blog](http://www.bryanhsu.com/blog/2016/10/19/intro-to-comp-media-morso)

* Grau Puche - [wave](http://graupuche.info/musVis/)

* Steven Simon - [Custom Driver's License](https://alpha.editor.p5js.org/projects/By-p16Syg), [Documentation](http://stevenraysimon.com/itp/compMedia.html)

* Anne-Michelle Gallero - [Sherlock] (http://alpha.editor.p5js.org/projects/rJh1Gwv1e), [Blog] (http://www.a-m-gallero.com/2016/10/21/icm-week-6-html-css-and-holmes/)

* Jeff Park - [shape GUI] (https://alpha.editor.p5js.org/full/HycT8IIye)

* Lindsey Piscitell - [Cat Attack! With Browser Controls] (https://alpha.editor.p5js.org/projects/S17ppbwke), [Blog] (http://www.lindseypiscitell.com/2016/10/21/cat-attack-with-browser-controls/)

* Yueping Wang - [Roland Barthes by Roland Barthes] (https://alpha.editor.p5js.org/projects/SkrX-hDkg)

* Chris Hall [instacopy] (https://alpha.editor.p5js.org/full/HJP_twIJg), [Blog] (http://www.chrissyelie.com/2016/10/21/dom-elements-in-p5-js/)

* Lindsey D. - [Color Blocking] (https://alpha.editor.p5js.org/projects/BJkEp0Dyg)

* SIMAN LI. - [Smash that Mac] (https://alpha.editor.p5js.org/projects/SJiWd4BJe)

* Dominic Barrett - [Music Player](http://alpha.editor.p5js.org/projects/rkk0bvS1e) [Blog](http://www.dominicbarrett.com/itpblog/?p=129)

* Pilar Gómez - [Slider Timeline, HELP :( ](https://alpha.editor.p5js.org/projects/Hks7L2v1x)

* Richard Lapham - [blog] (http://www.richardlaphamblog.com/2016/10/21/the-hopeful-fractal/)

* Laura Kerry - [Sunrise, Sunset] (http://alpha.editor.p5js.org/projects/BJeeDqLkx)

* Jacquelyn Zen - [This doesn't quite work yet - check back later] (https://alpha.editor.p5js.org/projects/B1dC57bn), [Documentation](http://jackiezen.com/ICM/#week6)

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

Add your questions here.

The specific scenario might be a little too complicated to explain. But I found myself making an API call using a callback, but wanting to halt the progress of the program until the call was completed and resources loaded. Example being making multiple requests that search for images, but wanting to make sure the first image fully loads and displays before the second image does. I wasn't sure the best way to organize this. -Dominic

The NYTimes API has a limit of 10 items per page. Is there a good way to access a larger data set in one query? I tried a for loop for a variable "page" to read pages 1 through 10 for the loadJSON function, but I couldn't get that to work. -Laura

### Homework links


Add links to your homework (blog post and sketch) here.
* Dominic Barrett - [NY Time GIF Headlines](https://alpha.editor.p5js.org/projects/rykND901x), [Blog Post](http://www.dominicbarrett.com/itpblog/?p=159)
* Bryan Hsu - [ITPness (NSFWish)](https://alpha.editor.p5js.org/projects/r1S6AF0ye), [Blog Post](http://www.bryanhsu.com/blog/2016/10/26/intro-to-comp-media-itpness)
* Jeff Park - [Wells Fargo Complaints 2013-2016] (https://alpha.editor.p5js.org/projects/SJ7X5xyeg)
* Laura Kerry - [Guardian API: News Prevalence] (https://alpha.editor.p5js.org/projects/B1AESnAye)
* Anne-Michelle Gallero - [Blog Post] (http://www.a-m-gallero.com/2016/10/27/icm-week-7-api-and-json/)
* Pilar Gómez - [Municipios] (https://alpha.editor.p5js.org/projects/ry0Wockeg)
* Chris Hall - [Blog Post] (http://www.chrissyelie.com/2016/10/27/data-visualization/), [Atmospheric CO2] (https://alpha.editor.p5js.org/projects/SJwyUShJe)
* Siman Li - [Weather Bag] (http://alpha.editor.p5js.org/full/r1fN1yhJg)
* Lindsey D - [Make Me A Sandwich] (https://alpha.editor.p5js.org/projects/S1-bRwkle)
* Grau Puche - [jifi] (http://graupuche.info/jifi/)
* Steven Simon - [Enthusiasm](http://stevenraysimon.com/itp/compMedia.html)
* Richard Lapham - [blog](http://www.richardlaphamblog.com/2016/10/27/temperature-fractal/)
* Jacquelyn Zen - [Films] (http://alpha.editor.p5js.org/projects/H14ZC9kgl), [Documentation](http://jackiezen.com/ICM/#week7)
* Mona Kim [Student ID card] (https://alpha.editor.p5js.org/projects/SyEnBLbWl)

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

I'm reading pixels, performing logic, and drawing shapes on running video. When I try to run something that works successfully on my desktop computer on my laptop computer, it doesn't seem to go. Is it likely I'm just asking p5 to do too much? -Dominic

I'm wondering how saveFrames actually works? How should the callback be structured to access the array that it creates? https://p5js.org/reference/#/p5/saveFrames

### Homework links

Add links to your homework (blog post and sketch) here.

* Dominic Barrett, [Blog Post](http://www.dominicbarrett.com/itpblog/?p=211), [Cloud Scan](http://alpha.editor.p5js.org/projects/rJ1peULee), [*plus* bonus meme!](http://alpha.editor.p5js.org/projects/rktNzvLge)
* Bryan Hsu, [Blog Post](http://www.bryanhsu.com/blog/2016/11/2/intro-to-comp-media-drivr-prototype), [driVR prototype](https://alpha.editor.p5js.org/projects/HkvSGxPll)
* Jacquelyn Zen - [Snow Scene] (https://alpha.editor.p5js.org/projects/rkHBJXEgg)
* Jeff Park - [visualizerz - warning: prob real slow] (https://alpha.editor.p5js.org/full/r10H_aPle) Might need a reload if it doesnt work the first time. 
* Siman Li - [Drawing Vincent] (https://alpha.editor.p5js.org/arielee/sketches/BkPz0Ezmg)
* Chris Hall - [Brightness Theremin] (https://alpha.editor.p5js.org/projects/Skz8F7_gg) - Using your webcam brightness to change theremin sound, [Blog Post] (http://www.chrissyelie.com/2016/11/03/brightness-theremin/)
* Mona Kim - [Flag mirror] (https://alpha.editor.p5js.org/projects/By9E3__ex)
* Laura Kerry - [Musical Triangles] (https://alpha.editor.p5js.org/projects/B1etJHLex)
* Anne-Michelle Gallero - [Film Noir] (https://alpha.editor.p5js.org/projects/HJLT0L_xg), [Blog] (http://www.a-m-gallero.com/2016/11/03/icm-week-8-sound-and-film-noir/)
* Lindsey Piscitell, [Blog Post] (http://www.lindseypiscitell.com/2016/11/03/icm-week-8-working-with-media/), [Zen Drumph] (https://alpha.editor.p5js.org/projects/BkqX4ulx)
* Lindsey Daniels, [Exquisite Corpses](https://alpha.editor.p5js.org/projects/B16rwnueg)
* Steven Simon - [Interactive Comic Book](http://stevenraysimon.com/itp/compMedia.html)
* Yueping Wang - [RGB Tracker] (https://alpha.editor.p5js.org/embed/rJKOcJKxx)
* Richard Lapham - [blog] (http://www.richardlaphamblog.com/2016/11/03/space-odyssey/)
* Pilar Gómez [Conversaciones](https://alpha.editor.p5js.org/projects/rJbbdyKle)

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

#### Group 1: November 10th

* Steven [Final proposal](http://www.stevenraysimon.com/itp/compMedia.html)
* Mona [Final proposal](http://www.hayeonkimdesigns.com/2016/11/10/icm-final-proposal/)
* Bryan 
* Pilar [Proposal](http://itp.pilargomezruiz.com/2016/11/10/icm-final-project-the-makers-log/)
* Chris [Final Proposal] (http://www.chrissyelie.com/2016/11/10/icm-pcomp-final-proposal/)
* Grau [Final Proposal] (http://graupuche.info/blog/blog24_runner00.html)
* Jeff [Final proposal] (http://www.jeff-park.com/2016/11/10/icm-final-project-proposal/)
* Dominic [Final proposal](http://www.dominicbarrett.com/itpblog/?p=332)

#### Group 2: November 17th

* Richard [final] (http://www.richardlaphamblog.com/2016/11/17/recursive-assignments/)
* Anne-Michelle [Final Proposal] (http://www.a-m-gallero.com/2016/11/17/icm-week-10-final-proposal-the-protest-time-machine/)
* Lindsey P. [Final Proposal] (http://www.lindseypiscitell.com/2016/11/17/its-finals-time-making-sense-of-work-in-a-post-trump-america/)
* Jacquelyn [final Proposal] (http://alpha.editor.p5js.org/projects/ryTyEGNZl) [blog] (http://jackiezen.com/PComp/)
* Yueping
* Siman [final Proposal] (http://www.simanly.com/2016/11/17/final-proposal/)
* Laura [Final Proposal] (http://www.laurakerry.com/2016/11/17/final-project-proposal/)
* Lindsey D. [Final] (http://www.lindseydoes.com/2016/11/17/icm-final-project-proposal/)

## Week 11

Text and type notes:

* [Text and type](http://creative-coding.decontextualize.com/text-and-type/)
* [How to use a font from Google Fonts](https://alpha.editor.p5js.org/projects/ByyxP7Gbe)
* [Intro to RiTa.js](http://creative-coding.decontextualize.com/intro-to-ritajs/)

We'll likely continue on these topics next week.  As always, in-class examples
can be accessed [here](https://alpha.editor.p5js.org/allison.parrish/sketches).

Review for next week: [Javascript at the command
line](http://creative-coding.decontextualize.com/node/). Prepare by downloading
[NodeJS](https://nodejs.org/en/) and [Brackets](http://brackets.io/).

## Final Project Documentation

* Final project presentations are **Thursday, December 8th**. In class presentations will be approximately 7 minutes each, I will be strict about the time.
* Please post your final project documentation to a web page (blog post is fine) and link next to your name below. This is due **Friday, December 16**.
* It's up to you to figure out how to best document your project, here are some loose guidelines if you aren't sure what to include.
    * Title
    * Brief written description
    * Visual Documentation: sketch running online, images, video, etc.
    * References: links to related projects, code samples, etc.
    * Source code (please cite your sources in the code comments)


## Final Links

* Dominic Barrett [Final: The Impulse and The Response](https://alpha.editor.p5js.org/full/rynpqSe4e), [Blog Post](http://www.dominicbarrett.com/itpblog/?p=611)
* Chris Hall [Final Documentation] (http://www.chrissyelie.com/2016/12/17/final-project-icm/)
* Anne-Michelle Gallero - [Final] (http://www.a-m-gallero.com/2016/12/08/icm-week-14-final-project-the-protest-time-machine-in-lyrics/), [Code](https://alpha.editor.p5js.org/amgalnyu/sketches/ByFNMhU7x)
* Yueping [Slides] (https://yuepingwang.wordpress.com/2016/12/08/atomu-final-presentation-intro-to-computational-media/)
* Steven [Final](http://www.stevenraysimon.com/itp/compMedia.html)
* Laura [Final] (http://familytrees.laurakerry.com/)
* Jeff -  [Code] (https://github.com/jpark11/communicationdebt) [Blog] (http://www.jeff-park.com/2016/12/09/exploring-communication-debt-icm-final-project/) 
* Pilar-Cova's Closet: a computational thinking toy for kids [P5 Sketch](https://alpha.editor.p5js.org/spacesloth/sketches/r1OgPf07x), [Blog post](http://itp.pilargomezruiz.com/2016/12/08/final-project-proposal-physical-computational-thinking-toy-for-kids/)
* Jacquelyn Zen - [Turntable] (http://jackiezen.com/ICM/#final)
* Bryan Hsu - [Drivr] (http://bryanhsu.com/drivr) Please go to the CODE portion of the Drivr page to view ICM documentation.
* Mona Kim [Final] (http://www.hayeonkimdesigns.com/2016/12/16/icm-final-fungus/)
* Lindsey D - [Code](https://alpha.editor.p5js.org/loulli/sketches/SJZrj-zXx) [Blog]
* Lindsey P - [Code] (https://alpha.editor.p5js.org/Lindsey.Piscitell/sketches/ryFpfFIQe) [Slides] (https://drive.google.com/drive/folders/0B4AmWDDckPM1WkpEVlZrQ0R0VFE?usp=sharing)
* Grau Puche - [Final] (http://www.graupuche.info/blog/blog25_runner01)
* Richard Lapham [Final] (http://www.richardlaphamblog.com/2016/12/08/360-in-2d/)