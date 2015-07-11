## Nuget

Add the [FeldSpar Console Test Runner](http://www.nuget.org/packages/FeldSpar.Console/) Nuget package to your test project. This adds ``FeldSpar.Console.exe`` to your project as a copy always resource.

> This may require you to restart Visual Studio

## Running the Tests

1. Build your test project
1. Navigate to the bin folder
1. Open a Command Prompt
1. Run ``FeldSpar.Console.exe`` using ``--a`` and the path to the test dll

    > If you are running this from the ``bin`` folder your path should look like ``.\MyTests.dll``

    > You can use ``--al`` to have the tests execute on every build

    > **If using Gold Master testing remember to use** ``--ur`` **to see the results reported via a reporter**