# About
PuppyBreath is an easy to use and robust game engine framework for use in Windows Forms applications.

# Getting Started
All you need to get started is a new Windows Forms project with three references added:
   1. PresentationCore
   2. WindowsBase
   3. PuppyBreath

Build the application to ensure that the ToolBox is populated with custom controls and then drag an instance of RenderCanvas from the ToolBox onto the Form1 designer instance in the editor.

And just like that you're ready to start writing your game!

# Adding Assets (Image & Audio Resources)
Your application can generally handle image assets in any manner because Sprite objects take a reference to System.Drawing.Image instances, however, audio assets must be located in a "Resources" folder at the root of the executable.  Because of this it is best practice to store image assets in the same folder.  You may choose to use the project resources and embed the asset files in the executable, however, audio files must be set to Copy to Output Directory because the audio player can only load the file by file path.

Until/unless an asset pipeline is added to the engine, it will remain best practice to add files to a folder called Resources within the project and set all files therein to Copy to Output Directory = Copy If Newer.
