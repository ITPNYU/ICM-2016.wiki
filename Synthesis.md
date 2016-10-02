# Key information

* Friday, Oct 7th
* 11am-2pm
* Meet in the ITP Lounge
* Bring your arduino!

## Introduction, 11am - 11:30am

The focus for today is a design challenge: **Physical Variable**.

Create an experience using p5 that responds to a single physical interaction.  Think creatively about your physical interaction -- is it a switch, a sensor, attached to your body, invisible?  

You can create something new or build off of a previous sketch you or your partner made.  The approach we suggest is to take a single variable in the sketch and control its value with a physical sensor.

You are randomly assigned a partner and should work together on this challenge (list below is not final, still testing the randomizer): 

### [Partners and Room Assignments](http://shiffman.github.io/randomizer/groups/?id=ljNsIAAQH7&seed=6)

## Get the Examples Working, 11:30am - 12:15pm

1. Download the [P5 Serial Control](https://github.com/vanevery/p5.serialcontrol/releases) application.  This application serves as a bridge between your arduino and your p5 sketch.

2. Open the following example, connect your arduino, and get it running.  (You can "duplicate" it in the p5 editor to save it into your account.)   Make sure the editor is using **http** and not **https**. 
   * [p5.js code for reading analog value](http://alpha.editor.p5js.org/projects/BJidS43T).  Works with AnalogReadSerial Arduino sketch, found in the Arduino IDE, File menu, Examples-> Basics —> AnalogReadSerial. Turn a potentiometer from 0 - 1023, the ball moves from 0-255 on the screen.
   * [p5.js code for reading digital value](http://alpha.editor.p5js.org/projects/Bk1eBI2a).  Works with DigitalReadSerial Arduino sketch, found in the Arduino IDE, File menu, Examples -> Basics —> DigitalReadSerial. Push a button, ball appears or disappears.


## 12:15 Pizza

Take a break and eat!

## 12:45 - 1:45pm. Make your own "physical variable" sketch.

You can divide the project into two parts (screen and physical) and split up the work or simply work on both aspects together however you like.  You can create something new or build off of a previous sketch you or your partner made.  The approach we suggest is to take a single variable in the sketch and control its value with a physical sensor.

If you are adapting a previous sketch made in the p5 editor, you'll need to upload [p5.serialport.js](https://raw.githubusercontent.com/vanevery/p5.serialport/master/lib/p5.serialport.js) to your sketch as well as add the following line to the `index.html` file.

```html
<script src="p5.serialport.js"></script>
```

## 1:45pm - 2:00pm

User test the project with your neighbor.  Document your work with some photos and a short video.  You should include a discussion of Synthesis on your ICM blog post for this week's homework.

Set up your project in your [room assignment].  For the first half hour, one of you will present your project and the other will float around other rooms and the lounge trying out other projects for 1-2 minutes each.  For the second half hour, you will switch.


