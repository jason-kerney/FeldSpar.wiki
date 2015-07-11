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
    Test((fun _ ->
            let x = 6
            let y = 4

            // Before version 0.5
            // (x + y) expectsToBe 10 "Addition failed 6 + 4 <> %d but did equal %d"

            // After version 0.5
            (x + y) expectsToBe 10
        ))
```