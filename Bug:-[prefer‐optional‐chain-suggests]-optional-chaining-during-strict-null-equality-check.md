# Issue Description and Requirements

The issue reported is related to the replacement of traditional null checks with optional chaining (?.) during strict null equality check, which can lead to abd unexpected behaviour when using **fix** suggestion of the TypeScript's ESLint [prefer-optional-chain](https://typescript-eslint.io/rules/prefer-optional-chain/) rule. The issue details can be found [here - #7654](https://github.com/typescript-eslint/typescript-eslint/issues/7654). 

**How the rule works?**
 
**TODO**

**Decription of the bug reported**

Considering the following repro-code that was tested using [typescript/eslint - playground - repro code](https://typescript-eslint.io/play/#ts=5.2.2&fileType=.tsx&code=LAKAlgdgLgpgTgMwIYGMYAIAiSpPQb1HXQHoT0BJAWwAcB7OXaALnQAZ0wBndPANyQAbMABN0AwQFcYRcUOmsIkqgCN46AD7olgwQG5QAX1CgUdCFyjoROJK2y5N2ybvQBedAHMYUB0gAUAJQGIKBk6ADCABYwKADWkJ7oKnRQUehpOOgABja42Zw8UHCSaQCe6ACCAHKYGVFZubYAdBLSBdzaqc6u-mooSJJcGBydEqKBoGAI6P55eABkC9YtbRgAhG4eOoKBBLJmFnSCMM2CdJ7%2BAETVympwrFfoANQruK3yMMFG6DCCw-sQMRDlxjqdzpcrhQIOMxPNmldviBjKEQAhJBAUFAwOYvD4-EF7LYnDtAcQ4D5JHAIAQ5FIYKwAMzoQwhFGgIA&eslintrc=N4KABGBEBOCuA2BTAzpAXGUEKQAIBcBPABxQGNoBLY-AWhXkoDt8B6Y6RAM0WloHsalfkwCG8WmQAWo5uii9o-aJHBgAviHVA&tsconfig=N4KABGBEDGD2C2AHAlgGwKYCcDyiAuysAdgM6QBcYoEEkJemy0eAcgK6qoDCAFutAGsylBm3TgwAXxCSgA&tokens=false) 


```

interface Data {
  // Important: 0 is a valid value
  value: number | null;
}

const data: Data | null = getData();

// Checking both that `data` is truthy AND that `data.value` is not null (because 0 is valid)
if (data && data.value !== null) {
  console.log("Number: " + data.value);
} else {
  console.log("Invalid data.");
}

function getData(): Data | null {
  return { value: 3 };
}
```

The following error is triggered with the auto-fix feature enabled:

![playgroung-code](https://github.com/up201304504/typescript-eslint/assets/145560260/35a1556e-6a54-4bdd-96e6-c8dbed52f405)

The problem arises because the rule suggests using optional chaining (?.) as a preference over traditional null checks (&&) during strictly null equalities. The logic involves checking both the truthiness of an object and the non-nullness of a property simultaneously. However, the auto-fix feature provided by ESLint automatically applies the optional chaining fix, which introduces a bug as observed in the following screen-shot:

![auto-fix](https://github.com/up201304504/typescript-eslint/assets/145560260/656761b8-ac8c-419e-b7ed-6eed8a9d137e)


# Changes to source code files

To address this bug the solution implied...

After applying the changes, when reproducing the code in the playground the rule behaved as expected: 



# Submit the fix

A Pull Request was submitted on the project's Github and can be found [here - #8717](https://github.com/typescript-eslint/typescript-eslint/pull/8717). The Pull Request successfully merged and close and incorporated on release []();