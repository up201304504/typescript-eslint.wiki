# Issue Description and Requirements

The issue is related to a bug that involves false negatives occurring when using assertions with TypeScript's ESLint [no-unused-expressions(https://typescript-eslint.io/rules/no-unused-expressions/) rule. The issue details can be found [here - #8654](https://github.com/typescript-eslint/typescript-eslint/issues/8654). 

**How the rule works?**
 
The [**typescript-eslint/no-unused-expressions**](https://typescript-eslint.io/rules/no-unused-expressions/) rule in TypeScript ESLint extends the base [eslint/no-unused-expressions](https://eslint.org/docs/rules/no-unused-expressions) rule of Eslint and, in summary, it checks for unused expressions.

An expression is considered unused when **has no side effects**, meaning it **doesn't affect the program's state** or **produce any visible effects**. For instance:

* **Valid**: If an expression has side effects or if its result is used within the code, it won't trigger a warning.

* **Invalid**: If an expression is not used anywhere and doesn't have side effects, ESLint will trigger a warning.

**Decription of the bug reported**

The bug involves cases of false negatives, failing to identify expressions as unused. The issue arises when using assertions in TypeScript code, such as as, <type>, or !. Despite these assertions not having any side effects or being used anywhere in the code, ESLint does not flag them as unused expressions, which deviates from the expected behavior of the no-unused-expressions rule.

Considering the following repro-code:

```
declare const foo: number | undefined;
foo; // error (expected)
foo as any; // no error
<any>foo;  // no error
foo!;  // no error
```

The expressions `foo as any, <any>foo, and foo!`  are not being used in the previous code and do not have side effects. However, ESLint does not report them as unused expressions, which is the bug reported in issue.

In technical aspects, the no-unused-expressions rule was producing false negatives when assertions are used within TypeScript code:

* TSAsExpression
* TSNonNullExpression
* TSTypeAssertion

To address this bug the following solution was followed:

# Changes to source code files

# Submit the fix

A Pull Request was submitted on the project's Github and can be found [here - #8668](https://github.com/typescript-eslint/typescript-eslint/pull/8668). The Pull Request successfully merged and closed and incorporated in the release [v7.3.0](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v7.3.0).