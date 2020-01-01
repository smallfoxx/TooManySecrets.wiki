Saves default settings to local machine

`Register-TooManySecret
    [[-VaultName] <string>] [[-TableName] <string>] [[-ResourceGroupName] <string>]
    [[-StorageAccountName] <string>] [[-StorageAccountRG] <string>] [[-AADTenantID] <string>] [[-SubscriptionID]
    <string>]  [<CommonParameters>]`
# Description
Sets the local settings for the Azure key vault and storage account to use by default as well as the subscription and Azure AD tenant.
# Examples
## Example 1
`PS> Register-TooManySecret -VaultName TMSVault -ResourceGroupName TMS-rg -TableName TMSMeta -StorageAccountName mycompsa2314 -StorageAccountRG Storage-rg -AADTenantID 12345678-abcd-4321-fedc-123456789012 -SubscriptionID 87654321-1234-dcba-4321-cba987654321`

This will set it so you will you use the key vault **TMSVault** in the **TMS-rg** resource group in the subscription `87654321-1234-dcba-4321-cba987654321` under Azure AD `12345678-abcd-4321-fedc-123456789012`.  Also, all metadata will be stored in the table **TMSMeta** within the storage account **mycompsa2314** within the **Storage-rg** resource group of that subscription.
# Related Links
[[Install-TooManySecret]]

[[Connect-TooManySecret]]