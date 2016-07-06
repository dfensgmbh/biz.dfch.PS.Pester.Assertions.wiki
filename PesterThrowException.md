NAME

    PesterThrowException

SYNOPSIS

    Tests the actual exception for a given exception.

SYNTAX

    PesterThrowException [[-Value] <Object>] [[-Expected] <Object>] [<CommonParameters>]


DESCRIPTION

    Tests the actual exception for a given exception.

    This Cmdlet is used inside a Pester test as a custom Pester assertion.


PARAMETERS

    -Value <Object>

        Required?                    false
        Position?                    1
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    -Expected <Object>

        Required?                    false
        Position?                    2
        Default value
        Accept pipeline input?       false
        Accept wildcard characters?  false

    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer, PipelineVariable, and OutVariable. For more information, see
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

INPUTS

    The inputs are defined by the Pester testing framework. See this link for
    details and explanation: http://d.evops.co/?p=468.




OUTPUTS

    The Cmdlet returns a Boolean.




NOTES


        See module manifest for required software versions and dependencies at:
        http://dfch.biz/biz/dfch/PS/Pester/Assertions/biz.dfch.PS.Pester.Assertions.psd1/


# EXAMPLE 1

``` powershell
    PS C:\># This script block will throw a 'System.DivideByZeroException'. The assertion


    # matches for 'System.DivideByZeroException' and will therefore succeed.

    PS > { 1 / 0 } | Should ThrowException System.DivideByZeroException;
```

# EXAMPLE 2

``` powershell

    PS C:\># This script block will throw a 'System.DivideByZeroException'. The assertion


    # matches for 'DivideByZeroException' (at the end of the exception type) and
    # will therefore succeed.

    PS > { 1 / 0 } | Should ThrowException 'DivideByZeroException$';
```


# EXAMPLE 3

``` powershell
    PS C:\># This script block will throw a 'System.DivideByZeroException'. The assertion


    # matches for 'DivideByZero' and will therefore succeed.

    PS > { 1 / 0 } | Should ThrowException DivideByZero;
```




# EXAMPLE 4

``` powershell
    PS C:\># This script block will throw a 'System.DivideByZeroException'. The assertion


    # matches for 'CommandNotFoundException' and will therefore fail.

    PS > { 1 / 0 } | Should ThrowException CommandNotFoundException;
```

RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Pester/Assertions/PesterThrowException/



