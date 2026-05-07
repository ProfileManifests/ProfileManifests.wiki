Preferences that involve an `array of dictionaries` require a specific format in order to display properly.

There are several important components to making this display properly:

1. The base preference has a `pfm_type` of **`array`**
2. The base preference has a single subkey with a `pfm_type` of **`dictionary`**. A `pfm_name` key is optional on this wrapper dict
3. All preferences are subkeys of the single dictionary subkey
4. Each item subkey **must** include a `pfm_name`. By convention, append `Item` to the parent key name (e.g. a parent key named `ServerList` uses `ServerListItem` for its item subkeys)

Note: when a subkey of the dictionary is itself also a dictionary, it must have a `pfm_hidden` key with a value of **`container`** for proper display in ProfileCreator.

An example of this format is below.

```xml
<dict>
	<key>pfm_description</key>
	<string>ARRAY OF DICTIONARIES DESCRIPTION</string>
	<key>pfm_name</key>
	<string>ARRAY_OF_DICTIONARIES_KEY</string>
	<key>pfm_subkeys</key>
	<array>
		<dict>
			<key>pfm_subkeys</key>
			<array>
				<dict>
					<key>pfm_description</key>
					<string>PREF 1 KEY DESCRIPTION</string>
					<key>pfm_name</key>
					<string>PREF_1_KEY</string>
					<key>pfm_title</key>
					<string>PREF 1 FRIENDLY NAME</string>
					<key>pfm_type</key>
					<string>string</string>
				</dict>
				<dict>
					<key>pfm_description</key>
					<string>PREF 2 KEY DESCRIPTION</string>
					<key>pfm_name</key>
					<string>PREF_2_KEY</string>
					<key>pfm_title</key>
					<string>PREF 2 FRIENDLY NAME</string>
					<key>pfm_type</key>
					<string>string</string>
				</dict>
				<dict>
					<key>pfm_hidden</key>
					<string>container</string>
					<key>pfm_name</key>
					<string>PREF_3_KEY</string>
					<key>pfm_subkeys</key>
					<array>
						<dict>
							<key>pfm_description</key>
							<string>PREF 3-1 KEY DESCRIPTION</string>
							<key>pfm_name</key>
							<string>PREF_3-1_KEY</string>
							<key>pfm_title</key>
							<string>PREF 3-1 FRIENDLY NAME</string>
							<key>pfm_type</key>
							<string>string</string>
						</dict>
					</array>
					<key>pfm_type</key>
					<string>dictionary</string>
				</dict>
			</array>
			<key>pfm_type</key>
			<string>dictionary</string>
		</dict>
	</array>
	<key>pfm_title</key>
	<string>NAME OF ARRAY OF DICTIONARIES</string>
	<key>pfm_type</key>
	<string>array</string>
</dict>
```