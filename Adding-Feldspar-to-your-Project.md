## There are a Couple of Nuget Packages

FeldSpar is designed so that you can use it a lot of different ways. As such there are a number of packages.

_The Packages:_
[The Nuget Packages](http://www.nuget.org/packages?q=FeldSpar)

**The base package you will need is:**
* [FeldSpar Test Framework for F#](http://www.nuget.org/packages/FeldSparFramework/)

## Using a command line test execution (or post build task)

If you plan to run your tests from a command line then you will need:
* [FeldSpar Console Test Runner](http://www.nuget.org/packages/FeldSpar.ContinuousIntegration/)

This adds `FeldSpar.ContinuousIntegration.exe` to the project, and sets it to always copy during build. Because of that you may have to restart Visual Studio.
