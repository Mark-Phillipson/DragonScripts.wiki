I find that the built-in Dragon Mouse Movement commands are not 100% reliable all the time.

For instance sometimes they will move the mouse just a single pixel or not at all as if the voice command had been ignored. It can take up to 3 or 4 goes to get them to be recognised.

To get around this I have created a Mouse Control program.

It requires a list, which then sends as commandline arguments to the EXE as follows:

`right-click`
`left`
`right`
`down`
`up`
`click`
`stop`
`double-click`
`upper-left`
`lower-left`
`upper-right`
`lower-right`

I have a KnowBrainer Script called Arrow with the above list called MouseControl and the script is as follows:

`Sub Main`

  `Shell "C:\Program Files (x86)\MSP Systems\Speech Recognition Helpers\MouseControl.exe"
  & " /" & ListVar1,vbHide`

`End Sub`

![Arrow Mouse Control](https://raw.githubusercontent.com/Mark-Phillipson/DragonScripts/master/Images/ArrowMouseControl.png)

To change the speed of the mouse, this can be changed in by specifying a delay number. It is done by sending the amount of delay. For example 2 would be moving very fast and 500 would be moving very slow.

The command can be issued while the mouse is moving, the system should remember the new setting and change the speed dynamically. Also the next time a mouse movement command is issued it will use this setting.

To do this I have another KnowBrainer Command, also called Arrow but with a number list 0to500 instead of the list above.

[Download Installation File (Setup.msi)](https://github.com/Mark-Phillipson/ProgrammingDictationBox/raw/master/Setup/Setup.msi)