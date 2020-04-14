Below are a number of examples of common and more complex preference formats which can be used as templates when creating new manifests or updating existing ones.

## Index

* [Boolean](#boolean)
  * [Boolean Checkbox](#boolean-checkbox)
  * [Boolean Radio Button](#boolean-radio-button)
* [Strings](#strings)
* [Integers](#integers)
* [Real / Floating Point](#real--floating-point)
* [Arrays](#arrays)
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

## Integers

## Real / Floating Point

## Arrays

## Dictionaries