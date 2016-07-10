NAME

    PesterThrowCategory

SYNOPSIS

    Tests the actual ErrorRecord for a given ErrorId.

SYNTAX

    PesterThrowCategory [[-Value] <Object>] [[-Expected] <Object>] [<CommonParameters>]


DESCRIPTION

    Tests the actual ErrorRecord for a given ErrorId.

    This Cmdlet is used inside a Pester test as a custom Pester assertion.
    You can use a fully qualified error id or parts of it. All ErrorIds will
    be matched as a regular expression against the actual ErrorId.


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

EXAMPLE 1

    PS C:\># This assertion will check if the ScriptBlock threw an ErrorRecord with


    # a Category of 'NotSpecified'.
    PS > { 1 / 0; } | Should ThrowCategory NotSpecified





EXAMPLE 2

    PS C:\># This assertion will check if the ScriptBlock threw an ErrorRecord with


    # a Category of 'ObjectNotFound'.
    PS > { Invoke-InexistentCmdlet -InputObject $Host } | Should ThrowCategory ObjectNotFound





EXAMPLE 3

    PS C:\># This assertion will check if the ScriptBlock threw an ErrorRecord with


    # a Category that starts with 'ObjectNotFound' (via RegEx).
    PS > { Invoke-InexistentCmdlet -InputObject $Host } | Should ThrowCategory '^ObjectNotFound';





EXAMPLE 4

    PS C:\># This assertion will check if the ScriptBlock threw an ErrorRecord with


    # a Category that contains 'NotFound' (via RegEx).
    PS > { Invoke-InexistentCmdlet -InputObject $Host } | Should ThrowCategory 'NotFound';






RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Pester/Assertions/PesterThrowCategory/

