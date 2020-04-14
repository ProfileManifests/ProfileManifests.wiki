Below are a number of examples of common and more complex preference formats which can be used as templates when creating new manifests or updating existing ones.

## Index

* [Boolean](#boolean)
  * [Boolean Checkbox](#boolean-checkbox)
  * [Boolean Radio Button](#boolean-radio-button)
* [Strings](#strings)
  * [String Textbox](#string-textbox)
  * [String with Placeholder](#string-with-placeholder)
  * [String with Defined Options](#string-with-defined-options)
  * [String with User-Friendly Defined Options](#string-with-user--friendly-defined-options)
* [Integers](#integers)
  * [Integer Textbox](#integer-textbox)
  * [Integer with Defined Options](#integer-with-defined-options)
* [Real / Floating Point](#real--floating-point)
* [Arrays](#arrays)
  * [Array of Strings](#array-of-strings)
  * [Array of Dictionaries](#array-of-dictionaries)
* [Dictionaries](#dictionaries)

## Boolean

### Boolean Checkbox

The default boolean format. :ballot_box_with_check: = true ; :black_square_button: = false

```xml
<dict>
	<key>pfm_description</key>
	<string>Boolean pref description</string>
	<key>pfm_name</key>
	<string>BooleanPrefName</string>
	<key>pfm_type</key>
	<string>boolean</string>
</dict>
```

[Back to top](#index)

### Boolean Radio Button

Requires the use of the `pfm_range_list_titles` array. The first option listed in the array is `false`, the second is `true`.

```xml
<dict>
	<key>pfm_description</key>
	<string>Boolean pref description</string>
	<key>pfm_name</key>
	<string>BooleanPrefName</string>
	<key>pfm_range_list_titles</key>
	<array>
		<string>Boolean False Option Text</string>
		<string>Boolean True Option Text</string>
	</array>
	<key>pfm_type</key>
	<string>boolean</string>
</dict>
```

[Back to top](#index)

## Strings

### String Textbox

The default string format.

```xml
<dict>
	<key>pfm_description</key>
	<string>String pref description</string>
	<key>pfm_name</key>
	<string>StringPrefName</string>
	<key>pfm_type</key>
	<string>string</string>
</dict>
```

[Back to top](#index)

### String with Placeholder

Unlike `pfm_default` which inputs the default value without user interaction, `pfm_value_placeholder` shows a suggested or example value that is not supplied as the preference value.

```xml
<dict>
	<key>pfm_description</key>
	<string>String pref description</string>
	<key>pfm_name</key>
	<string>StringPrefName</string>
	<key>pfm_type</key>
	<string>string</string>
	<key>pfm_value_placeholder</key>
	<string>Suggested or example placeholder value</string>
</dict>
```

[Back to top](#index)

### String with Defined Options

```xml
<dict>
	<key>pfm_description</key>
	<string>String pref description</string>
	<key>pfm_name</key>
	<string>StringPrefName</string>
	<key>pfm_range_list</key>
	<array>
		<string>StringOption1</string>
		<string>StringOption2</string>
		<string>StringOption3</string>
	</array>
	<key>pfm_type</key>
	<string>string</string>
</dict>
```

[Back to top](#index)

### String with User-Friendly Defined Options

```xml
<dict>
	<key>pfm_description</key>
	<string>String pref description</string>
	<key>pfm_name</key>
	<string>StringPrefName</string>
	<key>pfm_range_list</key>
	<array>
		<string>StringOption1</string>
		<string>StringOption2</string>
		<string>StringOption3</string>
	</array>
	<key>pfm_range_list_titles</key>
	<array>
		<string>String Option 1</string>
		<string>String Option 2</string>
		<string>String Option 3</string>
	</array>
	<key>pfm_type</key>
	<string>string</string>
</dict>
```

[Back to top](#index)

## Integers

### Integer Textbox

The default integer format.

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_type</key>
	<string>integer</string>
</dict>
```

[Back to top](#index)

### Integer with Placeholder

Unlike `pfm_default` which inputs the default value without user interaction, `pfm_value_placeholder` shows a suggested or example value that is not supplied as the preference value.

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_type</key>
	<string>integer</string>
	<key>pfm_value_placeholder</key>
	<integer>5</integer>
</dict>
```

[Back to top](#index)

### Integer with Defined Options

For when only certain integer values are permissible.

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_type</key>
	<string>integer</string>
</dict>
```

[Back to top](#index)

### Integer with Range

For when there is concrete minimum and/or maximum value.

```xml

```

[Back to top](#index)

## Real / Floating Point

## Arrays

### Array of Strings

### Array of Dictionaries

## Dictionaries