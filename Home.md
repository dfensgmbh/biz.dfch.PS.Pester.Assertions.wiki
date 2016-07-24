# biz.dfch.PS.Pester.Assertions

The `biz.dch.PS.Pester.Assertions` PowerShell module is an add-on to [`Pester`](https://github.com/pester/Pester) and defines custom assertions you can use in your regular Pester scripts.

For a brief description on how to create custom assertions have a look at [Extending Pester for fun and profit](http://d.evops.co/?p=468).

For a quick introduction and the rationale behind it, have a look at [Improving Pester and Exception Assertion](https://d-fens.ch/2016/07/06/improving-pester-and-exception-assertion/).

## Usage
You can install this module as any other regular PowerShell module. [`Pester`](https://github.com/pester/Pester) will automatically load and detect the module, so you can use the assertions as described in the examples and wiki. Have a look at the tests as well to see the assertions in action.

As we at d-fens use this module along with our other PowerShell modules it has some dependencies, such as:

* [`biz.dfch.PS.System.Logging`](https://github.com/dfch/biz.dfch.PS.System.Logging)
* [`biz.dfch.PS.System.Utilties`](https://github.com/dfch/biz.dfch.PS.System.Utilities)

You can easily modify and remove the dependencies if you prefer to have a stand-alone version.

## Note
Currently the Pester `Not` operator will **NOT** work with the `ThrowException` assertion as the logic in Pester does not seem to handle a *not occurring* exception and the Pester defined message templates cannot handle that. 

Have a look at the test [`ThrowExceptionWithoutExceptionShouldSucceedButActuallyFails`](https://github.com/dfensgmbh/biz.dfch.PS.Pester.Assertions/blob/develop/src/ThrowException.Tests.ps1#L86) to see such a scenario.

In general you should avoid testing for a not occurring exception. You should better use `Should Not Throw` or use a custom `try/catch` block if you have to check for a specific exception that should *NOT* have been thrown.

Also have a look at this [Pester discussion](https://github.com/pester/Pester/pull/514#issuecomment-230788134) for more information.

## Assertions

* [[PesterThrowException]]

  This assertion lets you test for a specific exception by its type or partial type name.

  See [ThrowException.Tests](https://github.com/dfensgmbh/biz.dfch.PS.Pester.Assertions/blob/develop/src/ThrowException.Tests.ps1) for examples.

* [[PesterThrowDataServiceClientException]]

  This assertion lets you test for a `DataServiceClientException` that may be nested inside another `Exception`. Within the exception you can test for a combination of `StatusCode` and/or `Message` (which is parsed as a regex).

  See [ThrowDataServiceClientException.Tests](https://github.com/dfensgmbh/biz.dfch.PS.Pester.Assertions/blob/develop/src/ThrowDataServiceClientException.Tests.ps1) for examples.

* [[PesterThrowErrorId]]

  This assertion lets you test for a specific `FullyQualifiedErrorId` inside an `ErrorRecord` that may contain a regular expression. Among others it can be used in conjunction with [`Contract-Requires`](https://github.com/dfch/biz.dfch.PS.System.Logging/blob/master/src/Assert-IsTrue.ps1) and [`Contract-Assert`](https://github.com/dfch/biz.dfch.PS.System.Logging/blob/master/src/Assert-IsTrue.ps1) from the [biz.dfch.PS.System.Logging](https://github.com/dfch/biz.dfch.PS.System.Logging) module.
  For more information on 'Code Contracts' for PowerShell see [Assert and Exception Logging made easy in PowerShell](https://d-fens.ch/2015/12/26/assert-and-exception-logging-made-easy-in-powershell/)

  See [ThrowErrorId.Tests](https://github.com/dfensgmbh/biz.dfch.PS.Pester.Assertions/blob/develop/src/ThrowErrorId.Tests.ps1) for examples.

* [[PesterThrowCategory]]

  This assertion lets you test for a specific `CategoryInfo` inside an `ErrorRecord` that may contain a regular expression. Among others it can be used in conjunction with [`New-CustomErrorRecord`](https://github.com/dfch/biz.dfch.PS.System.Utilities/blob/master/src/New-CustomErrorRecord.ps1) from the [biz.dfch.PS.System.Utilities](https://github.com/dfch/biz.dfch.PS.System.Utilities) module.

  See [ThrowCategory.Tests](https://github.com/dfensgmbh/biz.dfch.PS.Pester.Assertions/blob/develop/src/ThrowCategory.Tests.ps1) for examples.

