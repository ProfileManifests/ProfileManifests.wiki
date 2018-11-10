A profile manifest is a configuration file that describes the available keys, their types, and different restrictions they must conform to for a specific preference domain.

There are two levels of configuration in a profile manifest:

* Root Level
* Key Level

### Root Level
The settings at this level define things like the preference domain, payload title and description, the availability for a specific platform or scope etc.

### Key Level
At the key level you configure the individual preference keys available for the domain.

Each preference key is defined in a dictionary where it must set the key name, type and then all other settings to make it easier for the user to enter a correct value like a title, description, limit available values available etc.

The key level are all settings in the array `pfm_subkeys` that must exist at the root of the manifest.

### Key Reference

All available keys used to configure payload manifests are described on the [Manifest Format](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Format) page.

# Creating an application manifest

### 1. Download the manifest template

Start by downloading the manifest [template]() that includes all required keys for a valid manifest.

Name your manifest with the domain you are working with and place it in the folder:

```shell
~/Library/Application Support/ProfilePayloads/Manifests/ManagedPreferencesApplications
```

### 2. Edit the manifest root keys

Open the manifest in your favorite text editor, preferably with support for XML highlighting like [TextMate](https://macromates.com), [Atom](https://atom.io) or [BBEdit](https://www.barebones.com/products/bbedit/) to name a few.

The root of the manifest means all keys contained within the first `<dict>` tag. (Everyting outside the first `pfm_subkeys` key.)

The following keys are **required** at the root of the manifest for it to be loaded by the framework:

* `pfm_description`
* `pfm_domain`
* `pfm_format_version`
* `pfm_last_modified`
* `pfm_title`
* `pfm_unique`
* `pfm_version`
* `pfm_subkeys`
