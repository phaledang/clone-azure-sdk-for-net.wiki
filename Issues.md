### sh rest-test.sh
The term 'sh' is not recognized as the name of a cmdlet, 
function, script file, or operable program. Check the spelling of the 
name, or if a path was included, verify that the path is correct and 
try again

=> Should run sh on linux environment and .\rest-test.cmd on Windows environment

### az' is not recognized
The term 'az' is not recognized as the name of a cmdlet, function, script file, or 
operable program. Check the spelling of the name, or if a path was included, verify that the 
path is correct and try again

https://learn.microsoft.com/en-us/powershell/azure/install-azure-powershell?view=azps-11.1.0 
https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows?view=azps-11.1.0&tabs=powershell&pivots=windows-psgallery


#### Install on windows (run powershell as admin)
Install-Module -Name Az -Repository PSGallery -Force

#### Update on windows
Update-Module -Name Az -Force

#### Connect-AzAccount
