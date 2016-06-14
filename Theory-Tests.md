## What is a theory test?
A theory test is a test where you can verify that a large number of inputs will always produce a known or determinable output.

The way that theory tests are implemented in _FeldSpar_ you can also use them to create parameterized tests.

## Note
All theory tests run each input as a different concrete test.

## Start
```fsharp
open FeldSpar.Framework
open FeldSpar.Framework.Verification
```

## Code
A theory test has 2 parts. The first is ``Data`` which is ``'a seq`` and represents the values being passed to the test. The second part is called a ``Base``. The base represents the test factory used to create a single test for each datum in ``Data``.

```fsharp
let ``This is a theory Test`` =
    Theory({
                Data = [
                            (1, "1");
                            (2, "2");
                            (3, "Fizz");
                            (5, "Buzz");
                            (6, "Fizz");
                            (10,"Buzz");
                            (15,"FizzBuzz")
                ] |> List.toSeq
                Base = 
                {
                    UnitDescription = (fun (n,s) -> sprintf "test converts %d into \"%s\"" n s)
                    UnitTest = 
                        (fun (n, expected) _ ->
                            let result = 
                                match n with
                                | v when v % 15 = 0 -> "FizzBuzz"
                                | v when v % 5 = 0 -> "Buzz"
                                | v when v % 3 = 0 -> "Fizz"
                                | v -> v.ToString()

                            result |> expectsToBe expected
                        )
                }
    })
        
let ``Division Theory`` = 
    {
        UnitDescription = (fun n -> sprintf " (%f * %f) / %f = %f" n n n n)
        UnitTest = (fun n _ ->
                        let v1 = n ** 2.0
                        let result = v1 / n

                        result |> expectsToBe n |> withFailComment "(%f <> %f)"
        )
    }
      
let ``Whole Doubles from 1.0 to 20.0`` = seq { 1.0..20.0 }  

let ``Here is a second theory test`` =
    Theory({
            Data = ``Whole Doubles from 1.0 to 20.0``
            Base = ``Division Theory``
    })
```