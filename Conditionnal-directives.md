todo <br/>
To set a directive    : \#&lt;DEFINE %Directive_Name%&gt;<br/>
To cancel a directive : \#&lt;UNDEF %Directive_Name%&gt;<br/>
<br/>
You can choose any word for a directive name, except : 'Remove','Include' et 'Uncomment'<br/>

Each of these directives must be placed at the start line and may be preceded by one or more spaces or tab characters.<br/>
The directive name should not contain spaces or tabs.<br/>
Directives may nested beings :
```Powershell
  #<DEFINE %Nom_De_Directive_A%>

  #<DEFINE %Nom_De_Directive_B%>
  #<UNDEF %Nom_De_Directive_B%>

 #<UNDEF %Nom_De_Directive_A%>
```
This in not allowed :
```Powershell
 #<DEFINE %Nom_De_Directive_A%>

 #<DEFINE %Nom_De_Directive_B%>
 #<UNDEF %Nom_De_Directive_A%>  #End of directive erroneous

 #<UNDEF %Nom_De_Directive_B%>
```
Nor it :
```Powershell
 #<DEFINE %Nom_De_Directive_A%>

 #<UNDEF %Nom_De_Directive_B%>
 #<DEFINE %Nom_De_Directive_B%>

 #<UNDEF %Nom_De_Directive_A%>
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
Le paramètre Clean filtrera toutes les lignes contenant une directive, ainsi configuré le code transformé correspondra à ceci :
```Powershell
 Function Test-Directive {
   Write-Host "Test"
   Write-Debug "$ErrorActionPreference"
 }
```
