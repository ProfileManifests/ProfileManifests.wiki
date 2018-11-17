_This page only describes the steps required to update the hashes and indexes used by the framework to check for newer versions of a manifest. If you need help creating the manifest itself, start at the [Getting Started](https://github.com/erikberglund/ProfileManifests/wiki/Getting-Started) page._

## Manifest Keys

The framework will read all files available in its defined locations and add them as available payloads. If multiple files define the same `pfm_domain` at the root level the framework will try to figure out which file is the most current version by using the steps outlined in the [Manifest Collision](https://github.com/erikberglund/ProfileManifests/wiki/Manifest-Collision) page.