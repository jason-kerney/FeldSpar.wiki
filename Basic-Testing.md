## To Start

You will need these ``open`` statements in each test file.

```fsharp
open FeldSpar.Framework
open FeldSpar.Framework.Verification
```

## The Basics

Every Test needs to return a TestResult.

The primary way to call verify a result is the ``expectsToBe`` function. which has the signature of ``'a->'a->TestResult``

```fsharp
let ``Adding 6 and 4 equals 10`` = 
    Test(fun _ ->
            let x = 6
            let y = 4

            (x + y) |> expectsToBe 10
        )
```

***

You can use ``withFailComment`` to add additional comment to the result. It has the signature ``String -> TestResult -> TestResult`` :

```fsharp
let ``Adding 6 and 4 equals 10`` = 
    Test(fun _ ->
            let x = 6
            let y = 4

            (x + y) |> expectsToBe 10 |> withFailComment "6 + 4 did not equal 10"
         )
```

***

You can do multiple checks by using a ``verify`` block. The verify stops execution at the first failure.

```fsharp
let ``A test with multiple checks to determine a good result`` =
    Test(fun _ ->
            let x = 6
            let y = 4
            let z = x + y
            
            verify
                {
                    let! goodX = x |> expectsToBe 6 |> withFailComment "x was wrong"
                    let! goodY = y |> expectsToBe 4 |> withFailComment "y was wrong"
                    let! goodZ = z |> expectsToBe 10 |> withFailComment "z was wrong"
                    return Success
                }
        )
```

***

You can quickly ignore a test by using ``ITest`` instead of ``Test``.
> **An ignored test is a FAILED test. As such this causes a failure with type of ``Ignored``**

```fsharp
(*This is how you quickly ignore a test*)
let ``This test is not ready yet and therefore is ignored`` =
    ITest(fun env -> Success)
```