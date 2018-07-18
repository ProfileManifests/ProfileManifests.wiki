A profile manifest is a configuration file that describes the available keys, their types, and different restrictions they must conform to for a specific preference domain.

There are two levels of configuration in a profile manifest:

* Root Level
* Key Level

### Root Level
At the root level in the manifest, you configure the domain itself.  
The settings at this level define things like the preference domain, title, description, the availability for a specific platform or scope etc.

### Key Level
At the key level in the manifest, you configure the individual preference keys available for the domain.  
The settings at this level are individual dictionaries for each preference available for the domain. 

The key level includes all settings in the array `pfm_subkeys` that must exist at the root of the manifest.

### Available Keys

All available keys used to configure manifests can be found on the [Manifest Format](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Format) page.

### Manifest Template

To create a manifest for a domain you should start by downloading the [Manifest Template]() that includes all required keys for a valid manifest.

