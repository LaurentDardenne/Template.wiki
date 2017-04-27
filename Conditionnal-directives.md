Unlike the conditional directives of programming languages the function _Edit-Template _reverses the behavior, the directives specify the code to be deleted.

To set a directive    : \#&lt;DEFINE %Directive_Name%&gt;<br/>
To cancel a directive : \#&lt;UNDEF %Directive_Name%&gt;<br/>
<br/>
You can choose any word for a directive name, except : 'Remove','Include' et 'Uncomment'<br/>

Each of these directives must be placed at the start line and may be preceded by one or more spaces or tab characters.<br/>
The directive name should not contain spaces or tabs.<br/>
<br/>
Directives may nested beings :
```Powershell
  #<DEFINE %Directive_Name_A%>

  #<DEFINE %Directive_Name_B%>
  #<UNDEF %Directive_Name_B%>

  #<UNDEF %Directive_Name_A%>
```
This in not allowed :
```Powershell
 #<DEFINE %Directive_Name_A%>

 #<DEFINE %Directive_Name_B%>
 #<UNDEF %Directive_Name_A%>  #End of directive erroneous

 #<UNDEF %Directive_Name_B%>
```
Nor it :
```Powershell
 #<DEFINE %Directive_Name_A%>

 #<UNDEF %Directive_Name_B%>
 #<DEFINE %Directive_Name_B%>

 #<UNDEF %Directive_Name_A%>
```
The presence of orphan directives DEFINE or UNDEF generate an error.<br/>
```Powershell
@'
 Function Test-Directive {
  Write-Host "Test"
  #<DEFINE %DEBUG%>
   Write-Debug "$DebugPreference"
  #<UNDEF %DEBUG%>
 }
'@ > C:\Temp\Test1.PS1

Get-Content C:\Temp\Test1.PS1 -ReadCount 0|
 Edit-Template -Clean
```
The '-Clean' parameter will filter all lines containing a statement of a directive (DEFINE or UNDEF), so configured the transformed code will match this:
```Powershell
 Function Test-Directive {
   Write-Host "Test"
   Write-Debug "$ErrorActionPreference"
 }
```
