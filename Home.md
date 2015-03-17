# Welcome to the PlaybackCapturePOC wiki!

This is made from the library [Screen Capturing SDK](https://visualstudiogallery.msdn.microsoft.com/573afbfb-9841-4d6c-bdf3-71818e630ab4) from the Visual Studio Gallery. Imported the _Interop.BytescoutScreenCapturingLib.dll_ file as this is the only thing you need.

This code simply demonstrates screen **recording** during the current session for 5 seconds. The code is manually coded to 5 seconds (but off course, the data can be dynamic). This is also implemented from the modern ASP.NET MVC 4 with Razor Syntax. You can modify the time, height and width on the properties portion (You can see them in the HomeController on the Index ActionResult. I guess no need for an explanation as its only common sense).

File will be saved at the _Videos_ folder inside your **solution** . If you can't see the video after recording, on the solution files, click on _Show All Files_ located on top. By the way, previous videos will be overwritten when you do another recording with the same file name.

For the **playback**, you'll be needing to download the Windows Media Player plugin for other browsers:
[http://www.interoperabilitybridges.com/windows-media-player-firefox-plugin-download](http://www.interoperabilitybridges.com/windows-media-player-firefox-plugin-download)

_Note that it also works on Chrome as the link deceives it for Firefox. Just make sure before installing to **close all browsers** . Once done, you may double check if its successfully installed by following the instructions [here](https://support.mozilla.org/en-US/kb/play-windows-media-files-in-firefox#w_checking-if-the-plugin-is-installed) but make sure to have [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/) installed first_


## Possible Errors you might encounter

* If you get an UnauthorizedAccessException due to Access Violation, make sure to have your visual studio running as admin.
* If you are having errors due to like "_Retrieving the COM class factory for component with CLSID {XXXX} failed due to the following error: 80040154_", you can do 2 solutions.

 1.) Go to the PROJECT > <PROJECT NAME> Properties... > Build > Set Platform Target to x86

 2.) Right-click on References (located on your solution explorer) > Add Reference > Browse > Search for **_Interop.BytescoutScreenCapturingLib.dll_** , **_SimpleCaptureCSharp_** , and **_SimpleCaptureCSharp.exe_** then click OK (You can find those files in the _bin _ folder within the solution).

_*Note that you'll need to dropdown to All Files in finding SimpleCapture. If .exe doesn't import that's fine._

Enjoy!