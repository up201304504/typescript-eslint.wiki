## Issue Description and Requirements

The issue can be found [here](https://github.com/typescript-eslint/typescript-eslint/issues/4602). The current implementation of the sorting rule 'sort-type-constituents' lacks consistency with other sorting-related rules. To address this, a new feature is requested which introduces an additional option for case sensitive sorting. This new option aims to enhance the logic and usability of the sorting process, particularly in scenarios involving values composed of several words or case-sensitive languages like TypeScript.

.eslintrc.cjs: `{ "rules": {"@typescript-eslint/sort-type-constituents": "error"} }`



Considering the code:
`type T = "DeleteForever" | "DeletedAt";`

The expected result would be the same:
`type T = "DeleteForever" | "DeletedAt";`

However, in the current implementation, types are sorted case-insensitively and the result is:
`type T = "DeletedAt" | "DeleteForever";`


## Design of the Fix

.eslintrc.cjs: `{ "rules": { "@typescript-eslint/sort-type-constituents": [ "error", { "caseSensitiveSorting": true } ] } }`

## Changes to the source code files

## Submit the Fix

A pull request was submitted on the project's Github and can be found [here](https://github.com/typescript-eslint/typescript-eslint/pull/8760).