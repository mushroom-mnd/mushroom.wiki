## Welcome to the mushroom wiki!

### Installation Requirement
  - Web camera installed for eye blinking detection
  - Any Windows OS

### Installation steps:
  1. Go to: https://github.com/mushroom-mnd/mushroom/releases/tag/mushroom
  2. Click 'mushroom.zip' to download to your PC
  3. Unzip mushroom.zip file
  4. Run mushroom.exe (Note: If your PC is slow, it might take less than a minute to start up this application as it is trying to start up the web camera at the beginning)

### High-level User guide:
  
  To minimize the application bar, blink your eyes when this icon <img width="40" alt="0" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/4cdafd85-9ff3-4e45-b9b4-9da13600bffd"> is highlighted. <br>
  To bring the application bar back to the screen, blink your eyes TWICE again. <br><br>

  
  To move your mouse cursor, blink your eyes when this icon <img width="34" alt="1" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/6657456f-c138-4aeb-a5ae-a667bf4e022b"> is highlighted <br>

  To open keyboard panel, blink your eyes when this icon 
<img width="36" alt="2" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/64b3c297-b147-4139-a374-6683a43552f7">
 is highlighted <br>

  To open your favorite applications/web links, blink your eyes when this icon 
<img width="32" alt="3" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/a8a2ff38-6895-4060-a7eb-4bbd530d1624">
 is highlighted <br> 

  To use popular key pads, blink your eyes when this icon 
<img width="32" alt="4" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/2b69e476-a324-4791-9222-ed6d66d082d1">
 is highlighted <br> 

  To close this application, blink your eyes when this icon 
<img width="36" alt="5" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/2be9c7d5-35aa-4665-b279-a8abad3bd341">
 is highlighted <br> 
<br>

## Quick Demo
https://github.com/mushroom-mnd/mushroom/assets/166742167/5b8de5de-77e8-47c9-8c0a-50f60dd38706
  
> ## Mouse Cursor icon:
> Once the mouse cursor icon is chosen, you have an option to choose which of the four sections (upper-left, upper-right, lower-left, lower-right) that the cursor should be on. If you made a mistake, you can choose this Go back to main menu icon <img width="36" alt="9" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/ae29a411-f87a-42dd-a0f6-9e91e7b9a3f1"> to start over again.

![Untitled](https://github.com/mushroom-mnd/mushroom/assets/166742167/ef519c4f-ef6f-4595-898a-c1c78d74576c)

> Next, choose the sub-section within the previously chosen area to narrow down the location of the cursor.
> Once the refined section is chosen, the mouse cursor will move horizontally, then vertically by itself. Blink your eye to pick your desired cursor location.   
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/fc4ef0ea-3ef6-4273-bf58-1427527d1efa)<br>

> Then, choose the click button option (left button click, double click, middle button click, right button click OR drag the mouse cursor over from one location to another).<br>
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/c0331d2a-cfa0-419f-a23d-506888ad3866)<br><br>
> ## Keyboard icon:
> Once the keyboard icon is chosen, wait for a bit to have the keyboard panel to show up as below: The available keys are highlighted two columns at a time, then one of the two columns and finally an individual key. <br>
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/9ef8d91a-f023-4d33-8fe9-f4e3a3334160)

If you need to pick an non-alphabet key, choose the numeric-symbol icon <img width="32" alt="33" src="https://github.com/mushroom-mnd/mushroom/assets/166742167/c9659729-2ad4-4f1a-a016-713888cf7d0d">. A different keyboard panel will shown. <br>
<br>
> ## Favorite icon:
> Once the favorite icon is chosen, you have an option to choose which favorite weblink or application to launch. <br>
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/5b80e363-f31a-445f-b6d4-a0fe1ef8429a)<br>
> You may edit the config.txt file to update the location of the web link nor application (i.e. wechat, line, whatsapp etc). You may also replace the png file under images folder (for favorite images, they are 24.png to 32.png). The image file is in png format of 64 x 64 pixels.<br>
> config.txt: <br>
> FAVOR_1 = https://facebook.com <br>
> FAVOR_2 = https://youtube.com <br>
> ...<br><br>

> ## Configuration:
> You may adjust the configuration in the config.txt file to meet your need. The following are the available options:
> In config.txt
> SCROLL_DELAY default value is 1 second. This is how long the icon will highlight until the next icon in seconds.<br>
> SCROLL_DELAY = 1<br><br>
> EYE_CLOSED_COUNTER default value is 2 seconds. This is how long your eyes needs to blinked (closed).<br>
> EYE_CLOSED_COUNTER = 2<br><br>
> CURSOR_MOVE_SPEED default value is 11 pixel per seconds. This is to defined how fast the cursor move at cursor location selection.<br>
> CURSOR_MOVE_SPEED = 11<br><br>
> ENABLE_KEYBOARD_OPTION default value is 1 (enabled). If this set to 0, the keyboard panel option will be disabled.<br>
> ENABLE_KEYBOARD_OPTION = 1<br><br>
> ENABLE_FAVOR_OPTION default value is 1 (enabled). If this set to 0, the favorite option will be disabled.<br>
> ENABLE_FAVOR_OPTION = 1<br><br>
> ENABLE_HOTKEY_OPTION default value is 1 (enabled). If this set to 0, the hotkey option will be disabled.<br>
> ENABLE_HOTKEY_OPTION = 1<br><br>
> ENABLE_CLOSE_APPLICATION_OPTION default value is 1 (enabled). If this set to 0, closing this application option will be disabled.<br>
> ENABLE_CLOSE_APPLICATION_OPTION = 0<br>
> FAVOR_1 = https://facebook.com<br>
> FAVOR_2 = https://youtube.com
<br><br>
 
## Troubleshooting:
  If you get an error of web camera not found, check the Camera privacy setting in Windows and make sure the web camera setting is enabled.
> To control your phone from the PC, you may use any existing built-in phone applications such for "screen mirroring" or other 3rd party software. 
> If you have Microsoft Defender SmartScreen enabled, you might see a warning box similar to below to prevent an unrecognized app from starting. You may click "More info" and then click "Run anyway"
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/935a661f-ac39-4fdc-9add-c133fa9c34f6)
![Capture](https://github.com/mushroom-mnd/mushroom/assets/166742167/a3fe43c7-eab1-4498-a5f7-26b5006ae53e)

## Contact:
  Source codes for this project is available at: https://github.com/mushroom-mnd/mushroom/. 
  Should you need any further support, you may email me at caodongbuddhist@gmail.com