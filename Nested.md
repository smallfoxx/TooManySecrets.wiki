The **TooManySecrets** module is composed of several different Nested Modules contained in .PSM1 files.  These are linked via the manifest of the PowerShell Data file TooManySecrets.psd1.

# Modules
| Name | File | Purpose |
| --- | --- | --- |
| **[[Mother]]** | Mother.psm1 | Connection and management to Azure and its Resources (ie: Key Vault,  Storage Account, etc.) |
| **[[Whistler]]** | Whistler.psm1 | Manage and manipulate secure data such as Secrets, Passwords, Keys, and encryption |
| **[[Carl]]** | Carl.psm1 | Manages and manipulates [[Metadata]] detail as well as pulling & adding data to Tables in Storage Accounts |
| **[[Liz]]** | Liz.psm1 | Manages and accesses local data such as Registries, Configuration files, etc. |
| **[[Bishop]]** | Bishop.psm1 | Central Aliases, Classes, Variables, and String tables |
| **[[Brice]]** | Brice.psm1 | Central control and management |
| **[[Crease]]** | Crease.psm1 | Graphical user interface controls and view |
| **[[Cosmo]]** | Cosmo.psm1 | Web browser plug-ins and interfaces |


