## What is Gold Master Testing

_Gold Master Testing_ is a process where the expected result is an artifact that a human understands and acknowledges as correct. This artifact is the "Gold Standard" or "Gold Master". It usually lives in a separate file from the unit tests.

### Benefits
* Humans are great at pattern recognition. This type of testing takes advantage of that.
* Increases understandably of a failure by showing a full picture of the differences.
* Enforces Single Responsibility of test code, since expected result and test code are in different files.

## Writing Tests