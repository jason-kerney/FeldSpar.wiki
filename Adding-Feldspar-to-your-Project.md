## There are a lot of Nuget Packages

FeldSpar is designed so that you can use it a lot of different ways. As such there are a number of packages.

_The Packages:_
[The Nuget Packages](http://www.nuget.org/packages?q=FeldSpar)

**The base package you will need is:**
* [FeldSpar Test Framework for F#](http://www.nuget.org/packages/FeldSparFramework/)

## Using a command line test execution (or post build task)

If you plan to run your tests from a command line then you will need:
* [FeldSpar Console Test Runner](http://www.nuget.org/packages/FeldSpar.Console/)

This adds `FeldSpar.Console.exe` to the project, and sets it to always copy during build. Because of that you may have to restart Visual Studio.

## Using the GUI to run tests

If you plan to use the GUI to run your tests then you need:
* [FeldSpar Test Runner](http://www.nuget.org/packages/FeldSparGui/)

This adds `FeldSparGui.exe` to the project, and sets it to always copy during build. Because of that you may have to restart Visual Studio.

## Making a GUI to run tests

If you plan to make your own GUI to run tests (Brave Person):
* [API for FeldSpar GUI Test Runner](http://www.nuget.org/packages/FeldSpar.GuiApi.Engine/)