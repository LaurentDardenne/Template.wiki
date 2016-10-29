todo<br/>
The REMOVE directive must added to the end of a line :
```Powershell
  Write-Debug 'Test' #<%REMOVE%>
```
The UNCOMMENT directive must added to the beginning of a line :
```Powershell   
  #<%UNCOMMENT%>[FunctionalType('PathFile')]
   ...
 #<%UNCOMMENT%>Write-Debug 'Test'
```
This  statements transform the previous lines 
```Powershell
 Get-Content -Path '.\Test.ps1' -ReadCount 0|
   Edit-Template -Remove -UnComment
```
to :
```Powershell
 [FunctionalType('PathFile')]
  ...
 Write-Debug 'Test'
```