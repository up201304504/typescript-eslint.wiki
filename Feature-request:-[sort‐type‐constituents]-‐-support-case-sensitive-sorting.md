## Issue Description and Requirements

The issue can be found [here](https://github.com/typescript-eslint/typescript-eslint/issues/4602). The current implementation of the sorting rule 'sort-type-constituents' lacks consistency with other sorting-related rules. To address this, a new feature is requested which introduces an additional option for case sensitive sorting. This new option aims to enhance the logic and usability of the sorting process, particularly in scenarios involving values composed of several words or case-sensitive languages like TypeScript.

Considering the code:
`type T = "DeleteForever" | "DeletedAt";`

The expected result would be the same:
`type T = "DeleteForever" | "DeletedAt";`

However, in the current implementation, types are sorted alphabetically and case-insensitively and the result is:
`type T = "DeletedAt" | "DeleteForever";`

![result_error](https://github.com/up201304504/typescript-eslint/assets/145563295/2f2fb543-9149-4e48-9f92-0b6279bae012)
![result_error_fix](https://github.com/up201304504/typescript-eslint/assets/145563295/85387adb-c751-4ec8-9eb4-5400ee7614cf)

**How the rules works**

The [sort-type-constituents](https://typescript-eslint.io/rules/sort-type-constituents) rule enforce constituents of a type union/intersection to be sorted alphabetically. This rule reports on any types that aren't sorted alphabetically, sorting case-insensitively and treating numbers like a human would, falling back to character code sorting in case of ties.

![rule_old](https://github.com/up201304504/typescript-eslint/assets/145563295/38c6fb27-260b-45b7-a913-d6dcb91c1777)

.eslintrc.cjs: `{ "rules": {"@typescript-eslint/sort-type-constituents": "error"} }`


## Design of the Fix

**The new rule option**

Introducing a new `caseSensitiveSorting` option offers the best solution to this issue, as it enables users to select between sorting case sensitively or case insensitively. The option should be set as false by default to comply with the original implementation. The user should be able to set this option to true, as it shows the following image:

![new_rule](https://github.com/up201304504/typescript-eslint/assets/145563295/aa70c407-d169-45c1-a911-940e4ba2e970)

.eslintrc.cjs: `{ "rules": { "@typescript-eslint/sort-type-constituents": [ "error", { "caseSensitiveSorting": true } ] } }`

Considering the example described on the issue, the final result, after the implementation of the new option, should look like the following image:
![result_ok](https://github.com/up201304504/typescript-eslint/assets/145563295/663e843c-d11b-48b9-b692-6085984896c9)





## Changes to the source code files

## Submit the Fix

A pull request was submitted on the project's Github and can be found [here](https://github.com/typescript-eslint/typescript-eslint/pull/8760).