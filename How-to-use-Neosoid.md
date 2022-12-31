To use Neosoid you'll need to first download the latest version from [Releases](https://github.com/JanoschABR/neosoid/releases/).  
At the time of writing this the newest version is `2.0.0`.  
Make sure to choose the `neosoid_X-X-X.zip` and not the `Source Code`.

After downloading the zip file, extract all of it's contents into a folder.  
The location of the folder does not matter.  

Neosoid is configured using command-line arguments.  
That means, before you can run Neosoid, you will need to specify your options in a command.

One way of opening an application using command-line arguments is to use the CMD.  
But, since this is quite tedious, you can also alternatively create a script that will do this for you.

Simply create a .TXT file with the command inside of it, change the file extension to .BAT and then double click it every time you want to run Neosoid with your options.  
To change the file extension of a file, you need to enable "File name extensions" in your File Explorer's "View" tab.  


The first command-line argument will always be the port that Neosoid uses to send information to NeosVR.
The second argument is the service identifier, which will choose what service to use.
All following arguments are the options for the service, which are described on their respective pages.

For Pulsoid, see the [Pulsoid (RPC)](https://github.com/JanoschABR/neosoid/wiki/Pulsoid-Launch-Options) or [Pulsoid (Token)](https://github.com/JanoschABR/neosoid/wiki/Pulsoid-(Token)-Launch-Options) page.  
For HypeRate, see the [HypeRate](https://github.com/JanoschABR/neosoid/wiki/HypeRate-Launch-Options) page.  

Considering all this, a command to launch Neosoid on port 4444 and connect it to a Pulsoid Widget would be:  
`Neosoid.exe 4444 pulsoid <Widget URL>`