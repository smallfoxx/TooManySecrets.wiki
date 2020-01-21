Release date: Jan 20, 2020

## Description

Migration to custom classes and patch functions.

## Changes

### Depreciation

* _Property_ **SecretValueText** _removed_ - The default KeyVault Secret object from Azure includes a SecretValueText property (\[string\] type). This caused the value to displayed in plain text in multiple different outputs.  The value is still retrievable as a SecureString via SecretValue.

### Modifications

* Moved to custom Class (\[[[TMSSecret|TMSSecret Class]]\])
* Added Method [[CopyToClipboard]]\(\)
* Fixed issue with of miss updating keyvault value
* Fixed issue when creating new property

## SUPERSEDED

* Replaced by [[v0.5.0052.2109|Version-0.5.0052.2109]]