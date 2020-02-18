When you have created a lot of KnowBrainer scripts, it can be hard to find and remember them all.

To this end I have created a form that can open a KnowBrainer scripts XML file.

Once opened it is possible to type a search term and have the results displayed below dynamically.

You can also browse the lists and view the actual code.

Please note it is all read only and does not save any changes to the XML file.

The following setup should install the application in the following location:

"C:\Program Files (x86)\MSP Systems\Speech Recognition Helpers\BrowseScripts.exe"

The installation should also put a shortcut on your desktop.

[Download Installation File (Setup.msi)](https://github.com/Mark-Phillipson/ProgrammingDictationBox/raw/master/Setup/Setup.msi)



[Example Video](https://www.screencast.com/t/LReujfAw)

The script browser can now be launched via a voice command which enables you to bring up a list of scripts that match your search term. It can be very useful when you forget the name of a voice command and can only remember one or two words of it.

The script name would be:

`Browse Scripts <dictation>`

The body of the script would be:

`Sub Main`

    `Shell "C:\Program Files (x86)\MSP Systems\Speech Recognition Helpers\BrowseScripts.exe" _`

 `& " /""" & ListVar1 & """",vbNormalFocus`

`End Sub`
