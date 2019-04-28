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

[Download Installation File (Setup.msi)](https://github.com/Mark-Phillipson/ProgrammingDictationBox/raw/master/Setup/Setup.msi)