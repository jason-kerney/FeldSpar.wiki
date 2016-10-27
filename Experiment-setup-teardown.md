```fsharp
namespace Experimental
open FeldSpar.Framework
open FeldSpar.Framework.Verification
open System

module NewStuff =
    open NewFeature

    let ``A test with setup and tear down`` =
        beforeTheTest 
            (fun (env : TestEnvironment) ->
                // Here you can change the environment
                // Give item you are working on
                // fail the test before it starts.

                env, "Jason001", Success
            )
        |> theTest
            (fun env fromSetup ->
                fromSetup |> expectsToBe "Jason001"
            )
        |> afterTheTest
            (fun _environmentFromBeforeTheTest _testResult _fromBeforeTheTest ->
                // Here you can do any clean up that is necessary
                // Adjust for failures
                // And fail the test if the cleanup fails.

                Success
            )

    let ``A test with tear down only`` =
        startWithTheTest 
            (fun _ ->
                5 |> expectsToBe 5 
            )
        |> afterTheTest
            (fun _envronment _testResult () (*Unit becuase no setup*) ->
                // Here you can do any clean up that is necessary
                // Adjust for failures
                // And fail the test if the cleanup fails.

                Success
            )


module MultipleTestNewStuff =
    open NewFeature

    let someThingToExecuteFirst = 
        (fun env ->
            // Here you can change the environment
            // Give item you are working on
            // fail the test before it starts.

            env, Random(42), Success
        )

    let someThingToExecuteAfter = 
        (fun env _testResult (fromBeforeTheTest : Random) ->
            // Here you can do any clean up that is necessary
            // Adjust for failures
            // And fail the test if the cleanup fails.

            printfn "%A" (fromBeforeTheTest.Next ())
            Success
        )

    let ``First test that uses a pre setup random`` =
        beforeTheTest someThingToExecuteFirst
        |> theTest
            (fun environmentFromBeforeTheTest fromBeforeTheTest ->
                fromBeforeTheTest.Next () |> expectsToBe 1434747710
            )
        |> afterTheTest someThingToExecuteAfter

    let ``The before is isolated`` = 
        beforeTheTest someThingToExecuteFirst
        |> theTest
            (fun environmentFromBeforeTheTest fromBeforeTheTest ->
                fromBeforeTheTest.Next () |> expectsToBe 1434747710
            )
        |> afterTheTest someThingToExecuteAfter

```