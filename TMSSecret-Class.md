   TypeName: TMSSecret

|Name           | MemberType | Description |
|-------------- | ---------- | ----------- |
|Created        | Property   |  datetime secret was created
|Credential     | Property   |  PSCredential of username/loginname/upn and SecretValue as the password
|Enabled        | Property   |  boolean if this version is enabled
|Id             | Property   |  URL to key vault secret
|**Name**           | **Property**   |  **Name of the secret entry**
|**SecretValue**    | **Property**   |  **SecureString of the secrets value**
|Updated        | Property   |  datetime secret was last updated
|VaultName      | Property   |  Name of the Azure Key Vault holding the secret
|Version        | Property   |  Current version ID of the secret
|AddProp        | Method     |  Add a custom property as metadata to the secret AddProp(string Name, System.Object Value)
|CopyToClipboard| Method     |  Copy the secret as plain text to the clipboard
|ToString       | Method     |  Return string value of the name

In addition, any metadata values added to the secret will appear as properties to the object as well.  These can be any name or value desired.  Common metadata values used are:

|Name            | MemberType | Description
|----            | ---------- | ----------
| URL            | Property   |  URL of the site the username is used on
| Username       | Property   |  Username used to login with
| LoginName      | Property   |  Login name used for authentication
| UPN            | Property   |  User principal name used for auth (ie: name@domain.tld)

 