I have added a Theme called Aeronavics by modifying the high contrast theme.

**Main Background Colour**
To change the background colour the value of  the BGColor variable in the ThemeManager.cs file can be changed to the desired color using ARGB formatting.

**Menu Background Colour**
To change the background colour of the menu items the variable ControlBGColor in ThemeManager.cs file can be changed to the desired color using ARGB formatting.

**Text Colour**
The variable TextColor is used to set the text colour. This is found in the ThemeManager.cs file.

**Button Background Colour**
The background colour of the buttons is set using the variable ButBG found in the ThemeManager.cs file.

**Other Button Background Colours**
Under the "Initial Setup" and in some other windows, the button colour when either mouseover, buttondown or buttondisabled was true, did not change with the Theme. I added the ability to change this with the theme by creating the variables ColorNotEnabled, ColorMouseOver and ColorMouseDown to set the colour of the background for these situations.

**Progress Bar Colours**
In ThemeManager.cs the program runs through each control and modifies the appropriate variables to get the desired colours. However, for the progress bar there was no way of changing the colour. Now updated so that to change the colour of the progress bar the variable ProgressBarColor can be modified. ProgressBarColor is found in ThemeManager.cs

**Banner Colours**


**Panel Colours** 
Does not seem to be a way to change panel colour in code. In order to change the colour of the "Action" panel and the "Waypoints" panel under the flight plan menu need to first find the FlightPlanner.cs design file in the GCSViews folder. Once found each panel must be changed individually. Click on the panel, under properties tab navigate to Properties > Appearance > Custom Colors. In this menu the Banner colour can be changed using CaptionGradientBegin and CaptionGradientEnd.

**CTRL+F Menu colors (temp)**
The temp menu which is accessed using CTRL+F gives access to many buttons for different features. The windows that these buttons direct to did not use the theme settings. I have update this for each of the buttons in the menu so that it will now apply the themes to the windows that are opened via the buttons of this menu.

**CTRL+Z (GenOTP)**