This module is also published to PowerShell Gallery and can be installed with the simple command:

`Install-Module TooManySecrets`

You can also download this module and copy the folder to either of these two locations:
* %SystemRoot%\System32\WindowsPowerShell\v1.0\Modules\
* C:\Users\%Username%\Documents\WindowsPowerShell\Modules\

# Setup
No additional setup is required as the module will work with specifying Azure resources used on each call, but defaults can be stored and preserved on Windows systems in the Registry.  The below optional steps will prepare those setting.

## Register
To ensure that general settings (such as subscription, key vault, storage account, etc.) are available, use the [[Register-TooManySecret]] cmdlet to configure defaults and values.

`Register-TooManySecret`

## Create Reseources
If there are not currently resources deployed to your Azure Subscription, you can run the [[Install-TooManySecret]] cmdlet to have it create the resources needed.

`Install-TooManySecret`

You can specify existing resources and with will use those.  Any resources not found it will create.  The resources it requires are:
* Resource Group - contains all the resources
** Key Vault - contains secured secrets
** Storage Account - contains the table for metadata
*** Table - contains metadata

## Next Steps

Once the module is installed, review [[Usage]] for how to load and use the module.
