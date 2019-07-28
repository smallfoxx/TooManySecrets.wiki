# Too Many Secrets
Welcome to the TooManySecrets wiki!

This project is designed to utilize Azure's Key Vault resources to securely store passwords and other sensitive data in a secure managed & monitored system.

## Goals
Initially, we're trying to make an inexpensive, shared, open-source based solution to share and retrieve password with a select group of users that allows for a secure and reliable method of transportation and storage. Review our [[Plan]] for more of our goals and focus of efforts.

## Costs of Implementation
As this code is Open Source, your main costs is Azure consumption charges which is very inexpensive for most deployments and you are responsible for the usage, monitoring, and payment of those costs. There is an [[Azure Pricing Example]] to show you some example costs to expect with a deployment. As always, keep an eye on your own costs and consumption as Azure will charge you based on usage not just storage. If you're making thousands of calls daily, it may not be worth it to you so consider the options.

# Module usage

* [[Installation]]
* [[Usage]]
* [[Nested Modules|Nested]]

# Commands
Here is a list of the exported commands/functions:

| Function | Alias(es) | Description |
| --- | --- | --- |
| **[[New-TooManyPassword]]** | _New-Password_, _newpwd_ | Create a new secret with a randomized password value |
| **[[Get-TooManyPassword]]** | _Get-Password_, _gpwd_ | Retrieve the password/value of a secret from the Key Vault |
| **[[Set-TooManyPassword]]** | _Set-Password_, _spwd_ | Set the password/value of a secret from the Key Vault |
| **[[Select-TooManyKeyVault]]** | _Select-KeyVault_ | Specify the default Key Vault to use for all services |
| **[[Get-TooManySecret]]** | _Get-Secret_ | Get object for entry of Key Vault and Meta data |
| **[[Update-TooManySecret]]** | _Update-Secret_ | Take any settings of a Secret object and use it to update Vault entry |
| **[[Set-TooManySecret]]** | _Set-Secret_ | Set property or properties of a Secret object |
| **[[Test-TooManyKeyVault]]** |  |   |
| **[[Get-TooManyKeyVault]]** |  |   |
| **[[New-TooManyKeyVault]]** |  |   |
| **[[Convert-TooManyKey]]** | _Convert-Key_ |   |
| **[[Get-TooManyMeta]]** |  | Get the [[metabase|Metabase]] values from the table related to a Secret |
| **[[Set-TooManyMeta]]** |  | Set the metabase values from the table related to a Secret |

