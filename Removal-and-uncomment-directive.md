todo<br/>
    La directive REMOVE doit être placée en fin de ligne  :
```Powershell
       Write-Debug 'Test' #<%REMOVE%>
```
    La directive UNCOMMENT doit être placée en début de ligne  :
```Powershell   
    #<%UNCOMMENT%>[FunctionalType('PathFile')]
       ...
       #<%UNCOMMENT%>Write-Debug 'Test'
```
    Ces lignes seront tranformées en :
```Powershell
       [FunctionalType('PathFile')]
       ...
       Write-Debug 'Test'
```