# About
PuppyBreath is an easy to use and robust game engine framework for use in Windows Forms applications.

# Walkthrough/Tutorial
A basic walkthrough of creating a simple game can be found in the MSDN Forums:
  [How To: Get Started with Video Game Development in Visual Basic .Net using the PuppyBreath framework](https://social.msdn.microsoft.com/Forums/en-US/2440752f-66e5-4995-93c4-e018ce43efc9/how-to-get-started-with-video-game-development-in-visual-basic-net-using-the-puppybreath?forum=vbgeneral)

# Getting Started
Install PuppyBreath from [NuGet](https://www.nuget.org/packages/ReedKimble.PuppyBreath/)

Build the application to ensure that the ToolBox is populated with custom controls and then drag an instance of RenderCanvas from the ToolBox onto the Form1 designer instance in the editor.

And just like that you're ready to start writing your game!

# Adding Assets (Image & Audio Resources)
Your application can generally handle image assets in any manner because Sprite objects take a reference to System.Drawing.Image instances, however, audio assets must be located in a "Resources" folder at the root of the executable.  Because of this it is best practice to store image assets in the same folder.  You may choose to use the project resources and embed the asset files in the executable, however, audio files must be set to Copy to Output Directory because the audio player can only load the file by file path.

Until/unless an asset pipeline is added to the engine, it will remain best practice to add files to a folder called Resources within the project and set all files therein to Copy to Output Directory = Copy If Newer.
