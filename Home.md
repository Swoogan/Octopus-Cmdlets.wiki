Usage
=====
After building the project using Psake, open a Powershell console and import the Octopus-Cmdlet (assuming you are in the root folder):

    Import-Module .\Octopus.Cmdlets\bin\Debug\Octopus.Cmdlets.dll -Prefix Octo

First you have to create a connection to the server. If you haven't already, create an ApiKey 
(see: http://docs.octopusdeploy.com/display/OD/How+to+create+an+API+key). Then connect with:

    Connect-OctoServer [-Server] <string> [-ApiKey] <string>  [<CommonParameters>]

List the project groups defined on the octopus server:

	Get-OctoProjectGroup [[-Name] <string[]>]  [<CommonParameters>]

List the environments defined on the octopus server:

    Get-OctoEnvironment [[-Name] <string[]>]  [<CommonParameters>]

Lists all the projects defined on the server:

    Get-OctoProject [[-Name] <string[]>]  [<CommonParameters>]

Add a new project to a project group:

	Add-OctoProject [-ProjectGroupId] <string> [-Name] <string>  [<CommonParameters>]

Lists all the variables in a given project

    Get-OctoVariable [-Project] <string> [[-Name] <string[]>]  [<CommonParameters>]v

Add a variable to a project's VariableSet:

    Add-OctoVariable [-Project] <string> [-Name] <string> [-Value] <string> 
    [[-Environments] <string[]>] [[-Sensitive] <bool>]  [<CommonParameters>]
    
    Add-OctoVariable [-Project] <string> [-InputObject] <VariableResource[]>  
    [<CommonParameters>]

Removes the first variable with a given name:

    Remove-OctoVariable [-Project] <string> [-Name] <string>  [<CommonParameters>]