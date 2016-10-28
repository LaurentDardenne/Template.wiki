The INCLUDE directive insert the content of a file.

For the file 'C:\Temp\Test.ps1': 
```
"Inserting the file contents 'C:\Temp\Test.ps1'"
```
This statements :
```Powershell
(Get-Content -path 'C:\Temp\Main.ps1')|Edit-Template -Include
```
Transform the main.ps1 file :
```powershell
 Write-Host 'Before the directive'
 #<INCLUDE %'C:\Temp\Test.ps1'%>"
 Write-Host 'After the directive'
```
to :
```powershell
Write-Host 'Before the directive'
Write-Host "Insertion du contenus du fichier 'C:\Temp\Test.ps1'"
Write-Host 'After the directive'
```
```powershell
