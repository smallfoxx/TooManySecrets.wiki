# Azure Pricing Example
This solution utilizes Azure's Key Vault & Azure AD and plans to utilize Storage Account, and possibly App Configuration. Like most cloud providers, Azure charges you for what you use. However, the intent of this code is to be minimal usage/needs and ideally little usage.

Azure provides a [Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) you can use to help estimate your costs of consumption. This is a small example of usage you could expect with a few users retrieving less than 10,000 secrets per month:

[Azure Pricing Calculator - Basic TSM Costs](https://azure.com/e/6f974c5575cc475dbbee8245f87be0c4)
### Microsoft Azure Estimate					
### TooManySecrets small example					
| Service type | Custom name | Region | Description | SKU(s) | Estimated Cost | 
| --- | --- | --- | --- | --- | --- |
| Key Vault	 | 	 | South Central US | 	10000 operations/mo, 0 advanced operations/mo, 0 renewals/mo, 0 protected keys/mo 0 advanced protected keys/mo	 | 3Q7-00088, AAA-21964, AAA-16178, 3Q7-00090, AAA-21965 | 	$0.03 |
| Storage Accounts	 | 	 | South Central US	 | Block Blob Storage, General Purpose V2, GRS Redundancy, Hot Access Tier, 10 GB Capacity, 10,000 Write operations, 100,000 List and Create Container Operations, 100,000 Read operations, 10,000 Other operations. 10 GB Data Retrieval, 10 GB Data Write, 20 GB Geo-replication data transfer	 | N9H-01023, N9H-01180, AAD-37086, N9H-01258, AAA-70088, N9H-00984	 | $1.91 |
| App Configuration	 | 	 | 	 | App Configuration is free during Public Preview.	 | 	 | $0.00 |
| Azure Active Directory	 | 	 | West US	 | Free tier, per-user MFA billing model, 0 MFA user(s), 25001-100000 directory objects, 0 Hours	 | U4X-00028, U4X-00004	 | $0.00 |
| Support	 | 	 | 	 | Free level	 | Support	 | $0.00 | 
|	 | 	 | 	 | 	 | Licensing Program	 | Microsoft Online Services Agreement |
|	 | 	 | 	 | 	 | Monthly Total | 	$1.94 |
|	 | 	 | 	 | 	 | Annual Total | 	$23.30 |
					
> Disclaimer					
> All prices shown are in US Dollar ($). This is a summary estimate, not a quote. For up to date pricing information please visit https://azure.microsoft.com/pricing/calculator/

_This estimate was created at 7/14/2019 8:58:50 PM UTC._				


## Multi-factor Authentication
If you already have Azure AD, as with Office 365 or other resources, TMS can utilize those accounts at no additional costs.  However, it is highly recommended you look at utilizing the [Multi-Factor Authentication (MFA)](https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-howitworks) for these accounts to protect better access to these secrets. At the time of this writing, the average cost is about $1.40 (US) per user per month which can be used across all Azure AD supported services.