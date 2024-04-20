## Issue Description and Requirements

The issue is related to a feature request for  within TypeScript's ESLint [sort-type-constituents](https://typescript-eslint.io/rules/sort-type-constituents/) rule that is used to enforce tha elements within a type union or intersection are arranged in alphabetical order. The issue details can be found [here - 4602](https://github.com/typescript-eslint/typescript-eslint/issues/4602). 

The current implementation of the sorting rule [sort-type-constituents](https://typescript-eslint.io/rules/sort-type-constituents/) lacks consistency with other sorting-related rules. To address this, a new feature is requested which introduces an additional option for case sensitive sorting. This new option aims to enhance the logic and usability of the sorting process, particularly in scenarios involving values composed of several words or case-sensitive languages like TypeScript.

Considering the code:

`type T = "DeleteForever" | "DeletedAt";`

The expected result would be the same:

`type T = "DeleteForever" | "DeletedAt";`

However, in the current implementation, types are sorted alphabetically and case-insensitively and the result is:
`type T = "DeletedAt" | "DeleteForever";`

With the current implementation, the following image describes a case when...

![result_error](https://github.com/up201304504/typescript-eslint/assets/145563295/2f2fb543-9149-4e48-9f92-0b6279bae012)

With the current implementation, the following image describes a case when...


![result_error_fix](https://github.com/up201304504/typescript-eslint/assets/145563295/85387adb-c751-4ec8-9eb4-5400ee7614cf)

**How the rules works**

The [sort-type-constituents](https://typescript-eslint.io/rules/sort-type-constituents) rule enforce constituents of a type union/intersection to be sorted alphabetically. This rule reports on any types that aren't sorted alphabetically, sorting case-insensitively and treating numbers like a human would, falling back to character code sorting in case of ties.

Currenlty, users can activate a rule and its options by explicitly defining them in the `.eslintrc` file located within the project repository, as demonstrated in the playground:

![rule_old](https://github.com/up201304504/typescript-eslint/assets/145563295/38c6fb27-260b-45b7-a913-d6dcb91c1777)

Cope snipet:

```
{
   "rules":{
      "@typescript-eslint/sort-type-constituents":"error"
   }
}
```


## Design of the Fix

**The new rule option**

Introducing a new `caseSensitive` option offers the best solution to this issue, as it enables users to select between sorting case sensitively or case insensitively. The option should be set as **false** by default to comply with the original implementation. The user should be able to set this option to true, as it shows the following image:
TODO: change image
![new_rule](https://github.com/up201304504/typescript-eslint/assets/145563295/aa70c407-d169-45c1-a911-940e4ba2e970)

Cope snipet of .eslintrc.cjs: 

```
{
   "rules":{
      "@typescript-eslint/sort-type-constituents":[
         "error",
         {
            "caseSensitive":true
         }
      ]
   }
}
```

Considering the example described on the issue, the final result, after the implementation of the new option, should look like the following image:
![result_ok](https://github.com/up201304504/typescript-eslint/assets/145563295/663e843c-d11b-48b9-b692-6085984896c9)




The following activity diagram shows how the rules currently works:

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/80b34dfa-9ad6-4404-aa60-b92306f23a1f)

The following activity diagram shows the design for the how the rule will work with the new option:
![image](https://github.com/up201304504/typescript-eslint/assets/145563295/67cf717d-a80d-47ab-8e48-38f709f0db9f)




## Changes to the source code files

* **Implementation**:

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/2d0e851b-6e10-4ce3-ac2e-38ad60995129)

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/1d100809-eef5-4720-9be5-57547b18c4fa)


* **tests**:

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/76bf7848-46ce-4d0a-9434-c0443c23fcf3)
![image](https://github.com/up201304504/typescript-eslint/assets/145563295/e464fe08-6621-4860-ae20-e6b3d1ecba6f)

Finally, since it is mandatory to update the documentation to be able to raise a PR, the following files were updated:

* `sort-type-constituents.shot`

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/c9e72ac2-b0bc-4dbb-9794-355c0498abef)

* `sort-type-constituents.mdx`

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/93be660c-cffd-4a56-9bdc-41a377f33855)

## Submit the Fix

A pull request was submitted on the project's Github and can be found [here](https://github.com/typescript-eslint/typescript-eslint/pull/8760).