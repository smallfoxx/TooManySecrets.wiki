![TMS Design Essential](https://github.com/smallfoxx/TooManySecrets/raw/master/Documentation/TMS-Design_Basic.png)
### Loading
Once [[installed|Installation]], simply import the module to an active PowerShell session:

 ` Import-Module TooManySecrets `

### Configuration
If you have more than one Key Vault in your Azure Subscription, use the following command to set your default Key Vault for this and future sessions:

 ` Select-TooManyKeyVault -Name <KeyVaultName> `

To use the metadata, the module needs an Azure Table which exist inside a Storage Account.  To specify the default table, use this:

`$TMSStorageAccount = Get-AzStorageAccount -ResourceGroupName "TMS-RG" -Name "comptmsmeta2936";`

`Select-TooManyTable -StorageAccount $TMSStorageAccount -Name "TMSMetadata"`

> _Sets the default table to the one named "TMSMetadata" in the storage account "comptmsmeta2936" in the resource group "TMS-RG"_

### Custom Class Objects

The results for the get methods return objects with the custom [[TMSSecret Class]] type.

### Common [[commands|Commands]]:

 `Get-Password -Name <PasswordName>` 
 
>  _Returns a SecureString object of the password contained in the secret named "&lt;PasswordName&gt;"_
 
  
  `Get-Password -Name <Pass> -AsPlainText | Set-Clipboard`
  
>  _Copies the password kept in the secret named "&lt;Pass&gt;" directly to the clipboard as clear text_
 
 
   `Set-Password -Name <MyPassword> -Value "P@ssword1234"`
  
>  _Creates a secret or password named "&lt;MyPassword&gt;" with the text P@ssword1234_
 
 
   `$cred = Get-Credential MyUser ;` 
  `Set-Password -Name $cred.username -SecureValue $cred.password`
  
>  _Prompts the user for a username & password, and stores those values to the key vault with the username as the name as the secret and the password as the value_
 
 
 `$username = "MyUser" ;`
  `$cred = New-Object PSCredential ($username, (Get-Password -Name $username))`
  
>  _Gets a secret with the user's login name "MyUser" & passowrd, and stores it as a PSCredential called $cred_

