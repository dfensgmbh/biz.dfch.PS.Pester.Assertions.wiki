# biz.dfch.PS.Pester.Assertions

This wiki describes the several assertions in this PowerShell module.

## Usage
You can install this module as any other regular PowerShell module. [`Pester`](https://github.com/pester/Pester) will automaticall load and detect the module, so you can use the assertions as described in the examples and wiki. Have a look at the tests as well to see the assertions in action.

## Note
Currently the Pester `Not` operator will **NOT** work with the `ThrowException` assertion as the logic in Pester does not seem to handle a *not aoccurring* exception and the Pester defined message templates cannot handle that. 

Have a look at the test `ThrowExceptionWithoutExceptionShouldSucceedButActuallyFails` to see such a scenario.

## Assertions

* [[PesterThrowException]]
