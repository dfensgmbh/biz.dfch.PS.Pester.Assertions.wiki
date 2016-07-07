NAME

    PesterThrowDataServiceClientException

SYNOPSIS

    Tests the actual exception for a DataServiceClientException.

SYNTAX

    PesterThrowDataServiceClientException [[-Value] <Object>] [[-Expected] <Object>] [<CommonParameters>]


DESCRIPTION

    Tests the actual exception for a DataServiceClientException.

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

    The Cmdlet returns a Boolean (or throw).




NOTES


        See module manifest for required software versions and dependencies at:
        http://dfch.biz/biz/dfch/PS/Pester/Assertions/biz.dfch.PS.Pester.Assertions.psd1/

    -------------------------- EXAMPLE 1 --------------------------

    PS C:\># This script block will throw a DataServiceClientException with a


    # StatusCode of 500. The assertion tests for this StatusCode and will
    # therefore succeed.

    PS > { $svc.Core.Nodes.AddQueryOption('$top', -1) } | Should ThrowDataServiceClientException @{StatusCode = 500}





    -------------------------- EXAMPLE 2 --------------------------

    PS C:\># This script block will throw a DataServiceClientException with a


    # Message containing 'Limit must have a non-negative value'. The
    # assertion tests for this Message as a regular expression and will
    # therefore succeed.

    PS > { $svc.Core.Nodes.AddQueryOption('$top', -1) } | Should ThrowDataServiceClientException @{Message = 'Limit.must.have.a.non\-negative.value'}

RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Pester/Assertions/PesterThrowDataServiceClientException/
