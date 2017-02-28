The directive _ScriptBlock_ run Powershell code.

By example this text :
```Powershell
Cd .\Demos
$File="$env:temp\Code.T.PS1"
@'
Write 'Text before the directive'
<#%ScriptBlock%
    #<DEFINE %V5%>
        . .\Convert-ObjectToClass.ps1
        #Class PS >= v5
        Convert-ObjectToClass -InputObject (Get-Process|Select Name,VirtualMemorySize -First 1)
    #<UNDEF %V5%>

    #<DEFINE %V3%>
        . .\New-PSCustomObjectFunction.ps1
        #PSCustomObject >= v3
        New-PSCustomObjectFunction -Noun ProcessLight -Parameters Name,VirtualMemorySize -AsFunction
    #<UNDEF %V3%>
#>
Write 'Text after the directive'
'@ > $File
```
with this statements : 
```Powershell
#code generation for Powershell version 5
Get-Content -Path $File  -ReadCount 0 -Encoding UTF8|
 Edit-Template -ConditionnalsKeyWord  "V3"|
 Edit-Template -Clean|
 Out-string|
 Edit-String -Setting  $TemplateDefaultSettings
```
is transformed to :
```Powershell
Write 'Text before the directive'
class ProcessLight
{
        [string] $Name;
        [int] $VirtualMemorySize;

        ProcessLight([System.Diagnostics.Process] $Process) {
                $this.Name = $Process.Name
                $this.VirtualMemorySize = $Process.VirtualMemorySize

        }
} #ProcessLight
Write 'Text after the directive'
```
**Unlike the conditional directives of the programming languages, this function reverses the behavior, we specify the names of directives that we want to delete.**

