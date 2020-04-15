Below are a number of examples of common and more complex preference formats which can be used as templates and best practices when creating new manifests or updating existing ones.

## Index

* [Boolean](#boolean)
  * [Boolean Checkbox](#boolean-checkbox) (default)
  * [Boolean Radio Button](#boolean-radio-button)
  * [Boolean Inverted](#boolean-inverted)
* [Strings](#strings)
  * [String Textbox](#string-textbox) (default)
  * [String Textbox with Placeholder](#string-textbox-with-placeholder)
  * [String Textbox with Format](#string-textbox-with-format)
  * [String Dropdown List](#string-dropdown-list)
  * [String with User-Friendly Dropdown List](#string-with-user-friendly-dropdown-list)
  * [String Checkbox](#string-checkbox)
* [Integers](#integers)
  * [Integer Textbox](#integer-textbox) (default)
  * [Integer Textbox with Range](#integer-textbox-with-range)
  * [Integer with Placeholder](#integer-with-placeholder)
  * [Integer Dropdown List](#integer-dropdown-list)
  * [Integer with User-Friendly Dropdown List](#integer-with-user-friendly-dropdown-list)
* [Real / Floating Point](#real--floating-point)
  * [Real Textbox](#real-textbox) (default)
  * [Real Textbox with Decimal Places](#real-textbox-with-decimal-places)
  * [Real Textbox with Range](#real-textbox-with-range)
  * [Real Slider](#real-slider)
* [Arrays](#arrays)
  * [Array of Strings Textbox](#array-of-strings-textbox) (default)
  * [Array of Strings Dropdown List](#array-of-strings-dropdown-list)
  * [Array of Strings Dropdown List Without Duplication](#array-of-strings-dropdown-list-without-duplication)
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

![Boolean Checkbox](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Boolean_Checkbox.png)

[Back to top](#index)

### Boolean Radio Button

Displays text options, rather than the actual `true | false` values. Requires the use of the `pfm_range_list_titles` array. The first option listed in the array is `false`, the second is `true`.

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

![Boolean Radio](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Boolean_Radio.png)

[Back to top](#index)

### Boolean Inverted

For specific scenarios where the preference wording requires the value supplied to be inverted. As a result, if `true` is selected ProfileCreator will instead list `false`, and vice versa.

```xml
<dict>
	<key>pfm_description</key>
	<string>Boolean pref description</string>
	<key>pfm_name</key>
	<string>BooleanPrefName</string>
	<key>pfm_type</key>
	<string>boolean</string>
	<key>pfm_value_inverted</key>
	<true/>
</dict>
```

![Boolean Inverted 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Boolean_Inverted1.png)

![Boolean Inverted 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Boolean_Inverted2.png)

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

![String Textbox](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Textbox.png)

[Back to top](#index)

### String Textbox with Placeholder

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

![String Textbox Placeholder](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Textbox_Placeholder.png)

[Back to top](#index)

### String Textbox with Format

When the supplied string requires specific formatting. Regular expression that marks text in red when the entered value does not match. Helpful when a placeholder is also included.

```xml
<dict>
	<key>pfm_description</key>
	<string>String pref description</string>
	<key>pfm_format</key>
	<string>^https?://.*$</string>
	<key>pfm_name</key>
	<string>StringPrefName</string>
	<key>pfm_type</key>
	<string>string</string>
	<key>pfm_value_placeholder</key>
	<string>https://example.com</string>
</dict>
```

![String Format 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Format1.png)

![String Format 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Format2.png)

![String Format 3](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Format3.png)

[Back to top](#index)

### String with Dropdown List

Default when `pfm_range_list` is used with string preferences.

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

![String Dropdown 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Dropdown1.png)

![String Dropdown 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Dropdown2.png)

[Back to top](#index)

### String with User-Friendly Dropdown List

Rather than display the actual string options themselves, display more user-friendly text corresponding to each value. Makes it clearer what each option means.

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

![String Friendly Dropdown 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Dropdown_Friendly1.png)

![String Friendly Dropdown 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_String_Dropdown_Friendly2.png)

[Back to top](#index)

### String Checkbox

Alternative to the default dropdown menu when `pfm_range_list` is used for strings.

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
	<key>pfm_title</key>
	<string>String Pref Name</string>
	<key>pfm_type</key>
	<string>string</string>
	<key>pfm_type_input</key>
	<string>boolean</string>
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

![Integer Textbox](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Textbox.png)

[Back to top](#index)

### Integer Textbox with Range

When there is a concrete minimum and/or maximum integer value. Permits any number in the range, including the number supplied (effectively ≥ and ≤).

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_range_max</key>
	<integer>100</integer>
	<key>pfm_range_min</key>
	<integer>1</integer>
	<key>pfm_type</key>
	<string>integer</string>
</dict>
```

![Integer Textbox Range](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Textbox_Range.png)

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

![Integer Textbox Placeholder](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Textbox_Placeholder.png)

[Back to top](#index)

### Integer Dropdown List

For when only certain integer values are permissible.

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_range_list</key>
	<array>
		<integer>0</integer>
		<integer>1</integer>
		<integer>2</integer>
	</array>
	<key>pfm_type</key>
	<string>integer</string>
</dict>
```

![Integer Dropdown 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Dropdown1.png)

![Integer Dropdown 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Dropdown2.png)

[Back to top](#index)

### Integer with User-Friendly Dropdown List

Rather than display the integer options themselves, display text corresponding to each value. Makes it clearer what each option means.

```xml
<dict>
	<key>pfm_description</key>
	<string>Integer pref description</string>
	<key>pfm_name</key>
	<string>IntegerPrefName</string>
	<key>pfm_range_list</key>
	<array>
		<integer>0</integer>
		<integer>1</integer>
		<integer>2</integer>
	</array>
	<key>pfm_range_list_titles</key>
	<array>
		<string>Option 1</string>
		<string>Option 2</string>
		<string>Option 3</string>
	</array>
	<key>pfm_type</key>
	<string>integer</string>
</dict>
```

![Integer Dropdown Friendly](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Integer_Dropdown_Friendly.png)

[Back to top](#index)

## Real / Floating Point

Preferences for real / floating point values can have a `pfm_type` of either `real` OR `float`.

### Real Textbox

```xml
<dict>
	<key>pfm_description</key>
	<string>Real pref description</string>
	<key>pfm_name</key>
	<string>RealPrefName</string>
	<key>pfm_type</key>
	<string>real</string>
</dict>
```

![Real Textbox](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Real_Textbox.png)

[Back to top](#index)

### Real Textbox with Decimal Places

Limit the decimal places used for the preference value. For example, entering `0.1` translates to a value of `0.10000000000000001`. Limiting to 2 decimal places instead becomes `0.10`.

```xml
<dict>
	<key>pfm_description</key>
	<string>Real pref description</string>
	<key>pfm_name</key>
	<string>RealPrefName</string>
	<key>pfm_type</key>
	<string>real</string>
	<key>pfm_value_decimal_places</key>
	<integer>2</integer>
</dict>
```

![Real Textbox Decimals 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Real_Textbox_Decimals1.png)

![Real Textbox Decimals 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Real_Textbox_Decimals2.png)

[Back to top](#index)

### Real Textbox with Range

```xml
<dict>
	<key>pfm_description</key>
	<string>Real pref description</string>
	<key>pfm_name</key>
	<string>RealPrefName</string>
	<key>pfm_range_max</key>
	<real>1</real>
	<key>pfm_range_min</key>
	<real>0</real>
	<key>pfm_type</key>
	<string>real</string>
</dict>
```

![Real Textbox Range](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Real_Textbox_Range.png)

[Back to top](#index)

### Real Slider

## Arrays

### Array of Strings Textbox

With this template, `pfm_title` is used in place of `pfm_value_placeholder` for the strings.

```xml
<dict>
	<key>pfm_description</key>
	<string>Array pref description</string>
	<key>pfm_name</key>
	<string>ArrayPrefName</string>
	<key>pfm_subkeys</key>
	<array>
		<dict>
			<key>pfm_title</key>
			<string>String Pref Name</string>
			<key>pfm_type</key>
			<string>string</string>
		</dict>
	</array>
	<key>pfm_type</key>
	<string>array</string>
</dict>
```

![Array of Strings Textbox](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Array_of_Strings_Textbox.png)

[Back to top](#index)

### Array of Strings Dropdown List

```xml
<dict>
	<key>pfm_description</key>
	<string>Array pref description</string>
	<key>pfm_name</key>
	<string>ArrayPrefName</string>
	<key>pfm_subkeys</key>
	<array>
		<dict>
			<key>pfm_range_list</key>
			<array>
				<string>String Option 1</string>
				<string>String Option 2</string>
				<string>String Option 3</string>
			</array>
			<key>pfm_title</key>
			<string>String Pref Name</string>
			<key>pfm_type</key>
			<string>string</string>
		</dict>
	</array>
	<key>pfm_type</key>
	<string>array</string>
</dict>
```

![Array of Strings Dropdown](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Array_of_Strings_Dropdown.png)

[Back to top](#index)

### Array of Strings Dropdown List Without Duplication

When a given string value can only be used once. `pfm_value_unique` prevents multiple use.

```xml
<dict>
	<key>pfm_description</key>
	<string>Array pref description</string>
	<key>pfm_name</key>
	<string>ArrayPrefName</string>
	<key>pfm_subkeys</key>
	<array>
		<dict>
			<key>pfm_range_list</key>
			<array>
				<string>String Option 1</string>
				<string>String Option 2</string>
				<string>String Option 3</string>
			</array>
			<key>pfm_title</key>
			<string>String Pref Name</string>
			<key>pfm_type</key>
			<string>string</string>
			<key>pfm_value_unique</key>
			<true/>
		</dict>
	</array>
	<key>pfm_type</key>
	<string>array</string>
</dict>
```

![Array of Strings Dropdown Unique 1](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Array_of_Strings_Dropdown_Unique1.png)

![Array of Strings Dropdown Unique 2](https://github.com/ProfileCreator/ProfileCreator/blob/master/resources/wiki/Pref_Templates_Array_of_Strings_Dropdown_Unique2.png)

[Back to top](#index)

### Array of Dictionaries

More detailed info can be found on [this wiki page](https://github.com/ProfileCreator/ProfileManifests/wiki/Array-of-Dictionaries).

```xml
<dict>
	<key>pfm_description</key>
	<string>ARRAY OF DICTIONARIES DESCRIPTION</string>
	<key>pfm_name</key>
	<string>ARRAY_OF_DICTIONARIES_KEY</string>
	<key>pfm_subkeys</key>
	<array>
		<dict>
			<key>pfm_hidden</key>
			<string>container</string>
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

[Back to top](#index)

## Dictionaries