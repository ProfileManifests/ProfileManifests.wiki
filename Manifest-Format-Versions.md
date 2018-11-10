As new keys or values are introduced in the manifest format, the `pfm_format_version` must be set to reflect the version required to correctly read the manifest.

**IMPORTANT**  
**These versions will be reset to 1 when the first non-beta release will be available. This is for testing the version system, and on release, the first version will include all keys available at that time.**

# Index

* [Format Version: 1](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Format-Versions/#format-version-1)
* [Format Version: 2](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Format-Versions/#format-version-2)

# Format Versions

## Format Version: 1

This is the base version.

## Format Version: 2

#### New Keys

* `pfm_value_info_processor`  
 Name of the value info processor to use when displaying the information for a `Data` value.

* `pfm_value_import_processor`  
 Name of the value import processor to use when converting an item dropped on the cellview to valid settings.

#### New Values

* `pfm_require` - `always-nested`  
 The key is always required even if it is in a nested dictionary.

* `pfm_interaction`- `undefined`  
 When the interaction is not known or not defined.

## Format Version: 3

#### New Keys

* ``  
 Name of the value info processor to use when displaying the information for a `Data` value.

#### New Values

* `` - `always-nested`  
 The key is always required even if it is in a nested dictionary.