Create Azure resources for storage

`Install-TooManySecret [[-KeyVault] <String>] [[-ResourceGroupName] <String>] [[-StorageAccountName] <String>]
[[-StorageAccountRG] <String>] [[-Table] <String>] [[-Location] <String>] [-PassThru] [<CommonParameters>]`

# Examples
## Example 1
`PS> Install-TooManySecret -VaultName TMSVault13671 -ResourceGroupName TMS-rg -TableName TMSMeta -StorageAccountName mycompsa2314 -StorageAccountRG Storage-rg`

If none of these resources exist in Azure, this will create the key vault **TMSVault13671** in the **TMS-rg** resource group.  Also, the storage account **mycompsa2314** will be created within the **Storage-rg** resource group.  The table **TMSMeta** will be created with the the storage account **mycompsa2314** and all metadata will be stored here.  If any of these resources already exist, no changes will be made to those resources, but TooManySecrets will be configured to use them.
# Related Links
[[Register-TooManySecret]]