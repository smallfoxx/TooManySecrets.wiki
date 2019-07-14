# Azure Pricing Example
This solution utilizes Azure's Key Vault & Azure AD and plans to utilize Storage Account, and possibly App Configuration. Like most cloud providers, Azure charges you for what you use. However, the intent of this code is to be minimal usage/needs and ideally little usage.

Azure provides a [Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) you can use to help estimate your costs of consumption. This is a small example of usage you could expect with a few users retrieving less than 10,000 secrets per month:
[Azure Pricing Calculator - Basic TSM Costs](https://azure.com/e/6f974c5575cc475dbbee8245f87be0c4)

## Multi-factor Authentication
If you already have Azure AD, as with Office 365 or other resources, TMS can utilize those accounts at no additional costs.  However, it is highly recommended you look at utilizing the [Multi-Factor Authentication (MFA)](https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-howitworks) for these accounts to protect better access to these secrets. At the time of this writing, the average cost is about $1.40 (US) per user per month which can be used across all Azure AD supported services.