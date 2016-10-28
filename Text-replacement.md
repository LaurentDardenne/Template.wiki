The setting of the string replacement is based on a hashtable used by the Edit-String function :
```powershell
$TemplateDefaultSettings=@{}
```
A key contains a regex pattern or a simple text.<br/>
The value of the key contains a scriptblock or a simple text.
```powershell
 #Substitute a token by the variable content :
 # <%=$VariableName%> or <%=${VariableName}%>
$TemplateDefaultSettings.'(?ims)(<%=)(.*?)(%>)'= {
  param($match)
    $expr = $match.groups[2].value
    $ExecutionContext.InvokeCommand.ExpandString($Expr)
}
```
All Keys are executed for each received string by Edit-String.<br/>
The Scriptblock is a [MatchEvaluator](https://msdn.microsoft.com/en-us/library/system.text.regularexpressions.matchevaluator(v=vs.110).aspx).
```powershell
$String|Edit-String -Setting $TemplateDefaultSettings
```