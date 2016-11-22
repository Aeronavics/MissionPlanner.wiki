I have updated the theme manager of mission planner so that it is more versatile and can more completely theme mission planner. The theme should now be applied to every form in mission planner where as previously many forms did not get themed completely. New themes can now easily be added by copying the ApplyBurntKermitTheme function and renaming the function. In order to customize the colours of a new theme the RGB values of the variables at the start of the ApplyTheme*themenamehere* function inside the ThemeManager.cs file can be changed (the variables have comments that state what they will affect). Also, need to add theme name to public enum Themes and add a case to apply theme under ApplyThemeTo() using the same format as the other themes.

**Main Background Colour**
To change the main background colour the value of  the BGColor variable in the ThemeManager.cs file can be changed to the desired color using ARGB formatting.

**Menu Background Colour**
To change the background colour of the menu items the variable ControlBGColor in ThemeManager.cs file can be changed to the desired color using ARGB formatting.

**Text Colour**
The variable TextColor is used to set the text colour. This is found in the ThemeManager.cs file.

**Button Background Colour**
The background colour of the buttons is set using the variable ButBG found in the ThemeManager.cs file.

**Other Button Background Colours**
Under the "Initial Setup" and in some other windows, the button colour when either mouseover, buttondown or buttondisabled was true, did not change with the Theme. I added the ability to change this with the theme by creating the variables ColorNotEnabled, ColorMouseOver and ColorMouseDown to set the colour of the background for these situations.

**Progress Bar Colours**
In ThemeManager.cs the program runs through each control and modifies the appropriate variables to get the desired colours. However, for the progress bar there was no way of changing the colour. Now updated so that to change the colour of the progress bar the variables ProgressBarColorTop, ProgressBarColorBot and ProgressBarOutlineColor can be modified.

**Banner Colours**
BannerColor1 and BannerColor2 change the colour of the menu banners on the left hand side of the screen under the initial setup and config/tuning menu screens.

**MyButton Colours**
MyButton has an extra variable compared to an ordinary button that allows for a fade of colour. The variable ButBGBot is used to change the colour of the bottom of the button that the top colour fades to. MyButton's also use different textcolour, this is set using ButtonTextColor.

**TextBox Background Colour**
The background colour of textboxes can be set using BGColorTextBox.

**Selected PPM Colour**
Under the flightmodes tab the current PPM signal is indicated using a diffent colour background for the corresponding combobox. The colour of this is set using CurrentPPMBackground.

**Zed Graphs**
The colours of Zed Graphs can be customised using the variables ZedGraphChartFill, ZedGraphPaneFill and ZedGraphLegendFill.

**RichTextBox Text Colour**
The colour fo the text for a RichTextBox can be set using RTBForeColor.

**BackStageView Colours**
The Colour of the background of a backstageview button is set using BSVButtonAreaBGColor. The colour of unselected text for a BSV control is set using UnselectedTextColour.

**Horizontal/Vertical Progressbars**
The Value Color of a horintal/vertical progress bar is set using HorizontalPBValueColor

**Panel Colours** 
Does not seem to be a way to change panel colour in code. In order to change the colour of the "Action" panel and the "Waypoints" panel under the flight plan menu need to first find the FlightPlanner.cs design file in the GCSViews folder. Once found each panel must be changed individually. Click on the panel, under properties tab navigate to Properties > Appearance > Custom Colors. In this menu the Banner colour can be changed using CaptionGradientBegin and CaptionGradientEnd.

**Actions On Theme Change updated**
When the theme is changed the background of the MainMenu banner and the icon images are updated without the need for restarting Mission Planner. This was done by modifying the file ConfigPlanner.cs and adding to the functionality of CMB_theme_SelectedIndexChanged().

**Layout ComboBox**
Have changed Advanced View checkbox to a ComboBox called layout. This allows users the ability to add their own custom layout view and to hide/show different features.

  

