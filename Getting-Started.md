A profile manifest is a configuration file that describes the available keys, their types, and different restrictions they must conform to for a specific preference domain.

There are two levels of configuration in a profile manifest:

* Root Level
* Key Level

### Root Level
At the root level in the manifest, you configure the domain itself.  
The settings at this level define things like the preference domain, title, description, the availability for a specific platform or scope etc.

### Key Level
At the key level in the manifest, you configure the individual preference keys available for the domain.  
The settings at this level are individual dictionaries for each preference key available for the domain. 

The key level includes all settings in the array `pfm_subkeys` that must exist at the root of the manifest.

### Key Reference

All available keys used to configure payload manifests are described on the [Manifest Format](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Format) page.

# Creating an application manifest

### 1. Download the manifest template

Start by downloading the [Manifest Template]() that includes all required keys for a minimum valid manifest.

Name your manifest with the domain you are working with and place it in the folder:

```shell
~/Library/Application Support/ProfilePayloads/Manifests/ManagedPreferencesApplications
```

### 2. Edit the manifest root keys

Open the manifest in your favorite text editor, preferably with support for XML highlighting like [TextMate](https://macromates.com), [Atom](https://atom.io) or [BBEdit](https://www.barebones.com/products/bbedit/) to name a few.

The root of the manifest means all keys contained within the first `<dict>` tag.

The following keys are **required** at the root of the manifest for it to be loaded by the framework:

| Key                  | Type    | Description |
|----------------------|---------|-------------|
| `pfm_description`    | String  ||
| `pfm_domain`         | String  ||
| `pfm_version`        | Integer ||
| `pfm_format_version` | Integer ||
| `pfm_last_modified`  | Date    ||
| `pfm_title`          | String  ||
| `pfm_unique`         | Boolean ||
| `pfm_subkeys`        | Array   ||

