<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

TEAM Number -4 |   |   |   |  
-- | -- | -- | -- | --
  |   |   |  
  |   |   |   |   |  
  | Questions | Answers | Objective | Function | Constraint
1 | What type of machine? | Semi Automatic | objective |   |  
2 | What is the budget limit? | <= Rs 4000 |   |   | constraint
3 | How should be the machine?(Portable/Non-portable) | Should be portable | objective |   |  
4 | What is the source of power? | Battery | objective |   |  
5 | Supports how many people at a time? | Not more than 1 |   |   | constraint
6 | What is the game duration? | 2  mins |   |   | constraint
7 | What is mode of control? | Joystick and Button controls |   | function |  
8 | Is there any age restriction? | no age restriction | objective |   |  
9 | What is the size of the machine? | 2 * 2 feet |   |   | constraint
10 | How many attempts  per person? | 3 |   |   | constraint
11 | What about the difficulty level? | Medium | objective |   |  
12 | Is the difficulty level allowed to ulter? | The difficulty level cannot be ulterd. |   |   | constraint
13 | How the result can be calculated? | Mannually |   | function |  

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Problem Definition
|  
Design a semi-automatic gaming machine, which is portable and user-friendly having both power and battery supply with no age restriction. It should have diffirent difficulty levels and modes. It should be durable and robust.                                                                                                                                                                                                                                                                                The overall budget is below RS 4000 and the size should be 2*2 feet. It should also have 2 minutes of game duration per person having 3 attempts.                                                                                  It should have button controls, accuracy in games and pay and use functionality. It should indicate the start win or lose and end of the game.

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Activity 1 |   |  
-- | -- | --
|TEAM 4 | Functions from User Perspective | Functions from Designer perspective |  
1 | THE DEVICE SHOULD BE PORTABLE | THE DEVICE SHOULD BE SEMI-AUTOMATIC |  
2 | IT SHOULD DISPLAY THE INSTRUCTIONS TO THE USER | IT SHOULD HAVE LED OR SOUND INDICATION |  
3 | THERE SHOULD BE SOME KIND OF INDICATIONS TO THE USER | IT SHOULD DISPLAY THE TIME REMAINING TO THE USER |  
4 | THERE SHOULD BE ATLEAST ONE TYPE OF INPUT METHOD TO THE GAME | IT SHOULD MEASURE ACCURATE RESULTS |  
5 |   | IT SHOULD HAVE BUTTON CONTROLS |  
6 |   | IT SHOULD DISPENSE THE REWARD AFTER WINNING THE GAME |  

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Activity - 3 : Morphological Chart
--
|Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4|
|-----------|--------------|---------|---------|---------|--------|
|1 | INDICATIONS | LED | SOUND | DIGITAL DISPLAY | VIBRATION FEEDBACK|
|2 | DISPLAY | HAND WRTTIEN INSTRUCTIONS | LED DISPLAY | DIGITAL DISPLAY |  
|3 | CONTROLLING | JOYSTICK | BUTTONS | TOUCH PAD | UPDOWN SWITCH|
|4 | COMPUTING | MANUAL | AUTOMATIC |   |  
<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

  | Activity 4 - Selection of means for each concepts
-- | --
Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4
1) LED INDICATION | USING STRIP LIGHTS | USING WALL MOUNTED LIGHT | BLINKING LIGHTS | LED MATRIX DISPLAY
2) SOUND INDICATION | BEEP | BUZZER | MUSIC | VOICE MESSAGE
3) DISPLAYING INSTRUCTIONS | HANDWRITTEN | DIGITAL |   |  
4) CONTROLS | JOYSTICK | BUTTON | TOUCHPAD | JACK
5) CALCULATION | MANUAL | AUTOMATIC |   |  

<!--EndFragment-->
</body>
</html>



FUNCTION TREE

![Screenshot (17)](https://github.com/P-div-2023-24-ODD/Repo-04/assets/146003631/2580ed70-0c15-4427-aa19-7587669deb38)

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Task 1- Assign weights to the objectives
--
  | Objectives | Weights |   |  
  | Safety | 9 |   |  
  | Ease of use | 6 |   |  
  | Portability | 4 |   |  
  | Use of standard parts | 3 |   |  
  | Cost | 2 |   |  

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Task 2 : Write Pugh chart for the 4 alternative designs shown in figures
--
Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4
Safety | 9 | ( - ) | ( - ) | datum | ( + )
Ease of use | 6 | ( + ) | ( + ) | datum | ( ++ )
Portability | 4 | ( + ) | ( ++ ) | datum | ( + )
Use of standard parts | 3 | ( + ) | ( + ) | datum | ( + )
Cost | 2 | ( + ) | ( + ) | datum | ( + )
Score(+) |   | 15 | 19 | 0 | 30
Score (-) |   | 9 | 9 | 0 | 0
Total |   | 6 | 10 | 0 | 30

<!--EndFragment-->
</body>
</html>


FUNCTION CLUSTERING

![Screenshot (19)](https://github.com/P-div-2023-24-ODD/Repo-04/assets/146003631/659b4a98-a223-42fc-acb8-67e86a6fd0d5)

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}-->

Activity 2.2  : Subsystem List
--
SL. No. | Subsystem
1 | Processing unit (arduino)
2 | controlling unit (joystick)
3 | playing board
4 | output unit

<!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #cccccc;}br {mso-data-placement:same-cell;}--></style>

Activity 3- 15 mins |   |   |   |   |  
-- | -- | -- | -- | -- | --
Activity 3  : Interaction Details
  |   |   |   |   |  
Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 |   |  
Spatial |   |   |   |   |  
Data | ✔️ | ✔️ | ✔️ |   |  
Material |   | ✔️ |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
Subsystem 2 | Subsystem 1 | Subsystem 3 | Subsystem 4 |   |  
Spatial |   |   |   |   |  
Data | ✔️ | ✔️ | ✔️ |   |  
Material |   |   |   |   |  
  |   |   |   |   |  
Subsystem 3 | Subsystem 1 | Subsystem 2 | Subsystem 4 |   |  
Spatial |   |   |   |   |  
Data | ✔️ | ✔️ | ✔️ |   |  
Material |   |   |   |   |  
  |   |   |   |   |  
Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 |   |  
Spatial |   |   |   |   |  
Data | ✔️ | ✔️ | ✔️ |   |  
Material |   |   |   |   |  

<!--EndFragment-->
</body>
</html>
