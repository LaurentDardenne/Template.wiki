The directive _ScriptBlock_ run Powershell code.

By example, under Powershell v5, this text is transformed :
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
To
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
And with Powershell v3, the text is transformed to :
```Powershell
Write 'Text before the directive'
Function New-ProcessLight{
param(
         [Parameter(Mandatory=$True,position=0)]
        $Name,
         [Parameter(Mandatory=$True,position=1)]
        $VirtualMemorySize
)

  [pscustomobject]@{
    PSTypeName='ProcessLight';
    Name=$Name;
    VirtualMemorySize=$VirtualMemorySize;
   }


}# New-ProcessLight
Write 'Text after the directive'
```
