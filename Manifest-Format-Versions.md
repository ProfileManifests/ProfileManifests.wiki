As new keys or values are introduced in the manifest format, the `pfm_format_version` must be set to reflect the version required to correctly read the manifest.

## Format Version: 1

This is the base version.

## Format Version: 2

#### New Keys

* _None_

#### New Values

* `pfm_require` - `always-nested`  
 The key is always required even if it is in a nested dictionary.