All of the relevant commands and functions are exported from the [[nested modules|Nested]] and available once this module is [[imported|Usage]].


| Function | Alias(es) | [[Nested]] Module | Description |
| --- | --- | --- | --- |
| **[[Register-TooManySecret]]** | _Register-TooManySecrets_ | [[Mother]] | Register module with local system and set default values of services.
| **[[Install-TooManySecret]]** | _Install-TooManySecrets_ | [[Mother]] | Create Azure resources for storing information and register settings & default values on the local system.
| **[[New-TooManyPassword]]** | _New-Password_, _newpwd_ | [[Whistler]] | Create a new secret with a randomized password value |
| **[[Get-TooManyPassword]]** | _Get-Password_, _gpwd_ | [[Whistler]]  | Retrieve the password/value of a secret from the Key Vault |
| **[[Set-TooManyPassword]]** | _Set-Password_, _spwd_ | [[Whistler]]  | Set the password/value of a secret from the Key Vault |
| **[[Select-TooManyKeyVault]]** | _Select-KeyVault_ | [[Mother]]  | Specify the default Key Vault to use for all services |
| **[[Get-TooManySecret]]** | _Get-Secret_ | [[Whistler]]  | Get object for entry of Key Vault and Meta data |
| **[[Update-TooManySecret]]** | _Update-Secret_ | [[Whistler]]  | Take any settings of a Secret object and use it to update Vault entry |
| **[[Set-TooManySecret]]** | _Set-Secret_ | [[Whistler]]  | Set property or properties of a Secret object |
| **[[Test-TooManyKeyVault]]** |  | [[Mother]]  |   |
| **[[Get-TooManyKeyVault]]** |  | [[Mother]]  |   |
| **[[New-TooManyKeyVault]]** |  | [[Mother]]  |   |
| **[[Select-TooManyTable]]** |   | [[Mother]]  | Specify the default Table in Storage Account to use for all Metadata |
| **[[Test-TooManyTable]]** |  | [[Mother]]  |   |
| **[[Convert-TooManyKey]]** | _Convert-Key_ | [[Whistler]]  |   |
| **[[Get-TooManyMeta]]** |  | [[Carl]]  | Get the [[Metabase]] values from the table related to a Secret  |
| **[[Set-TooManyMeta]]** |  | [[Carl]]  | Set the Metabase values from the table related to a Secret |
| **[[Add-TooManyMeta]]** |  | [[Carl]]  | Add a Metabase value to a Secret object |
| **[[Get-TooManySetting]]** |  | [[Liz]]  | Get a configuration setting  |
| **[[Set-TooManySetting]]** |  | [[Liz]]  | Set a configuration setting |
| **[[Test-TooManySetting]]** |  | [[Liz]]  |   |
| **[[Register-TooManySetting]]** |  | [[Liz]]  |   |
| **[[Import-TooManySetting]]** |  | [[Liz]]  |   |
| **[[Export-TooManySetting]]** |  | [[Liz]]  |   |
| **[[Get-Variables]]** |  | [[Liz]]  |   |
