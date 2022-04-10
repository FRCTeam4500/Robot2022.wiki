# Limelight

## [Input](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html)

### [Resolution](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#resolution-zoom)
High Resolution = 960 x 720 @ 22 fps  
Low Resolution  = 320 x 240 @ 90 fps  
  
High Resolution is reserved for small targets and slow-moving robots/objects. Because of the low framerate, fast objects or a fast-moving camera will create large amounts of motion blur and cause large inconsistencies in tracking.  

Low Resolution is reserved for detectable "large" targets. The advantage of a lower resolution is a higher framerate. This higher framerate eliminates a large amount of motion blur. The minimal amount of motion blur is useful for fast-moving applications such as turrets.
  
### [Exposure](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#exposure)
Exposure should be **Low** in order to reduce the amount of shutter on the camera. This means that the camera is taking in light for a shorter amount of time in order to reduce **blur** and **noise**.  
  
**Blur** is when the camera is taking in light but the light that is coming in changes colors before the end of the shutter. The pixel that is being detected changes colors before it is locked in as an image. Bringing exposure down reduces the amount of time that the sensor is exposed to the light which reduces the amount of time that the color being detected by the sensor could change.  
  
**Noise** is when the frame is exposed for too long and prevalent(bright) colors overtake the image. The bright lights begin to "bleed" into the sensors around the object.

<img height="400" src="https://thumbs.gfycat.com/IlliterateRemoteIberianmole-size_restricted.gif">  

### [Black Level Offset](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#black-level-offset)  
BLO (Black Level Offset) darkens the image. This feature exists in order to attempt to eliminate interference from bright arena lights. This setting darkens the bright parts of the image.  
  
<img height="400" src="https://thumbs.gfycat.com/SeparateFatHedgehog-size_restricted.gif">  
  
### [Red Balance & Blue Balance](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#red-balance-blue-balance)
Don't mess with these... You can, all it does is change the intensity of red or blue in the image. It is recommended that you leave this on default.
  


## [Threshold](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#thresholding-tab)  
Limelight uses **HSV** thresholding:
 * **H**ue
   * Color
 * **S**aturation
   * Purity, how close to pure Red, Green, or Blue
 * **V**alue
   * Darkness
  
### [Hue Threshold](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#hue)
The threshold of Hues the limelight will include. 60 being pure green, 0 being pure red, and 180 being pure red on the other side of the spectrum.  
Reflective tape reflects the green limelight LED's but the reflection is a bright green or teal (60-90)

### [Saturation](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#saturation)
Describes how "Pure" a color is. Ex: a neon green shirt would be a very **high** saturation, but dark grass would be a **low** saturation

### [Value](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#value)
Describes how bright or dark a pixel is. **High** being dark, **Low** being bright.

### [Erosion and Dilation](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#erosion-and-dilation)
**Erosion:** Removes pixels from the edges of the detected areas.  
This can help **separate** many small objects.

**Dilation:** Adds pixels to the edges of the detected areas.  
This can help **combine** many small objects. 
  
<img height="400" src="https://thumbs.gfycat.com/PastBouncyGnat-size_restricted.gif">  

### [Sort Mode](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html#sort-mode)
Defines which target will be prioritized look into if this has anything to do with smart grouping

## Resources:
* [Limelight Tuning Documentation](https://docs.limelightvision.io/en/latest/vision_pipeline_tuning.html)  

<!-- these are random comments not on the page -->
<!-- https://frc4500.slack.com/archives/C7R6BCGAY/p1645565812701549 just a link to the message I need for reference -->

# Autonomous specific lines of code

## Routines

Routines are the entire autonomous path for a game.

### ConsoleAuto is the auto path where the robot goes to the console (the area where the human player is)

ConsoleAuto extends SequentialCommandGroup because the ConsoleAuto path is just a sequential command group.

All of the ConsoleAuto code is in a constructor because we don't want to have to call a method in order to run the code. By using a constructor, the code can be run as soon as an instance of the class is made.

ConsoleAuto will take in all the subsystems of the robot that it needs to run the autonomous routine which are taken in through the parameters of the constructor.

TODO: Add note about what the initialRotationOffset does.

Within the ConsoleAuto constructor, a bunch of commands are added in order to run the sub-routines FirstBall, TriangleSecondPart, ConsoleThirdPart, and ResetRobot. These sub-routines take in all the subsystems needed for auto.

### TODO: After looking at sub-routines, state what FirstBallAuto does.

FirstBallAuto.java and all the other routines are structured the exact same way as ConsoleAuto.java except with different commands. The commands it has are FirstBall and ResetRobot.

### TODO: State what SecondBallAuto does.

SecondBallAuto has the commands of SecondBallDirect and ResetRobot.

### TODO: State what SecondBallConsole does.

SecondBallConsole has the commands of SecondBallDirect, ConsoleThirdPart, and ResetRobot.

### TODO: State what ThirdBallAuto does.

ThirdBallAuto has the commands of ThirdBall and ResetRobot.

### TODO: State what TriangleAuto does.

TriangleAuto has the commands of FirstBall, TriangleSecondPart, and ResetRobot.

## Sub-routines

A sub-routine is a portion of a routine (ex: moving from one point to another).

### ConsoleThirdPart

ConsoleThirdPart extends SequentialCommandGroup because all of the sub-routines are a group of commands that happen in sequence. Therefore, all of the sub-routines will extend SequentialCommandGroup. 

In the constructor, we are going to continue to put the subsystems as parameters in order to be able to use them in the sub-routine. This will also happen in all of the sub-routines.

