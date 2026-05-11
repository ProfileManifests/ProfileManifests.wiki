You can refer to the descriptions for `pfm_conditionals` `pfm_exclude` on the [Manifest Format wiki](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format).

Several [example conditions can be found here](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format#example-conditions--exclusions).

## Purpose

The `pfm_conditionals` and `pfm_exclude` keys allow you to incorporate logical rules with your preferences.  This creates relationships that tie one or more preferences together based on:

* The presence / absence of one or more preferences
* The desired or undesired value(s) of one or more preferences

## Target Keys

With either `pfm_conditionals` or `pfm_exclude`, there is always a `pfm_target` which identifies the key that the rule should be linked to. Typically, this is simply the same `pfm_name` value as the preference key to be linked. However, this is *NOT* the case for preferences that live within dictionaries.

When a `pfm_target` is for a preference that lives within a dictionary, both the dictionary *and* the preference key name need to be identified. This is accomplished by entering the following for `pfm_target`:

`<dictionary_pfm_name>.<preference_key_pfm_name>`

Refer to example #4 under [Example Conditions](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format#example-conditions--exclusions)

## Conditionals

The `pfm_conditionals` key allows you to define values that when met will forcibly add other preferences to your payload.

Whereas when a preference is added by clicking the adjacent + symbol and can be removed again by clicking the x symbol, when a preference is added that references others within `pfm_conditionals` these other preferences are added automatically and cannot be removed individually.  Only the preference which triggers the conditional rule(s) can remove other preferences added in this manner.

> [!IMPORTANT]
> Every dict inside `pfm_conditionals` must include `pfm_require`. Without it, the conditional does nothing.

## Exclusions

The `pfm_exclude` key allows you to define rules that will present warning(s) with the preferences and/or values that are causing the exclusion rule(s) to be met. If the payload is exported and the exclusion(s) are left unresolved, the offending preference(s) will be forcibly excluded from the created profile.

## Format

The format for conditionals and exclusions is nearly identical, with one key difference: `pfm_conditionals` dicts require a `pfm_require` sibling; `pfm_exclude` dicts do not. See [Manifest Format](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format#conditions) for full options and the [Example Conditions](https://github.com/ProfileCreator/ProfileManifests/wiki/Manifest-Format#example-conditions--exclusions).

## Logical AND, not OR

In both cases, conditional and exclusion rules are *additive*.  This means that when one or more rules are added to the same `pfm_conditionals` or `pfm_exclude` array of dictionaries, **all** rules must be satisfied.  You cannot, for example, have a preference be excluded based on the absence of one preference OR the value of another.

To express OR logic, use multiple separate dicts in the outer `pfm_conditionals` or `pfm_exclude` array (not inside the same `pfm_target_conditions` array). Each dict is evaluated independently, and if any one is satisfied the rule fires.

## Matching values: `pfm_range_list` vs `pfm_contains_any`

When writing target conditions, use the right key depending on what type of key you are evaluating:

| Target key type | Use |
|---|---|
| Scalar or boolean | `pfm_range_list` / `pfm_n_range_list` |
| Array | `pfm_contains_any` / `pfm_n_contains_any` |

`pfm_present: true` is redundant when `pfm_range_list` already constrains the value — omit it. Use `pfm_present: false` only when you need to test that a key is entirely absent from the payload.

## Additional Guidance

### Prefer `pfm_n_range_list` for desired-value conditions

When a condition should fire for a specific target value, prefer `pfm_n_range_list` (listing the values that should *not* trigger the condition) over `pfm_range_list` (listing all other possible values). This is more robust when new values are added to the target key in the future.

### Requirement vs. default

Do not combine `pfm_require` (or a requirement conditional) with `pfm_default` on the same key. If a key has a default value, requiring it is contradictory — the profile editor will always supply the default.

### Null / unset target values

When writing exclusion conditions that check for a specific target value, remember that the target key may have no value at all (null / unset). A condition using `pfm_range_list` to match a specific value will not fire when the target is absent. Use `pfm_n_range_list` to match the desired value instead, which correctly handles null targets.

### KVC path separator limitation

The dot (`.`) in `pfm_target` is interpreted as a KVC path separator (e.g., `DictName.KeyName`). If a key's actual `pfm_name` contains a period, conditions targeting it will fail because the profile editor will split on the dot and look for a nested path that doesn't exist. There is currently no workaround for this.

## Limitations

There are some complex preference behaviors that simply aren't possible to replicate with `pfm_conditionals` and `pfm_exclude`.

If you run into a roadblock, reach out in the [#profilemanifests](https://macadmins.slack.com/archives/CH9LT65U6) MacAdmins Slack channel.

In some cases, you may be able to only partially accomplish the desired behavior and will need to illustrate the rest in the `pfm_description`.