Loading and Connecting
======================
After building the project using Psake (`psake install`), open a Powershell console and import the module:

    Import-Module Octopus.Cmdlets

First you have to create a connection to the server. If you have not already, create an ApiKey 
(see: http://docs.octopusdeploy.com/display/OD/How+to+create+an+API+key). Then connect with:

    Connect-OctoServer [-Server] <string> [-ApiKey] <string>  [<CommonParameters>]

For example,

    Connect-OctoServer http://localhost:8080/ API-ABCDEFGHIJKLMNOPQRSTUVWXYZ

Usage
=====
* [Basic Usage](Basic-Usage)
* [Advanced Usage](Advanced-Usage)