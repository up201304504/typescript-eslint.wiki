# Issue Description and Requirements

The issue is related to a bug that involves false negatives occurring when using assertions with TypeScript's ESLint [no-unused-expressions(https://typescript-eslint.io/rules/no-unused-expressions/) rule. The issue details can be found [here - #8654](https://github.com/typescript-eslint/typescript-eslint/issues/8654). 

**How the rule works?**
 
The [**typescript-eslint/no-unused-expressions**](https://typescript-eslint.io/rules/no-unused-expressions/) rule in TypeScript ESLint extends the base [eslint/no-unused-expressions](https://eslint.org/docs/rules/no-unused-expressions) rule of Eslint and, in summary, it checks for unused expressions.

An expression is considered unused when **has no side effects**, meaning it **doesn't affect the program's state** or **produce any visible effects**. For instance:

* **Valid**: If an expression has side effects or if its result is used within the code, it won't trigger a warning.

* **Invalid**: If an expression is not used anywhere and doesn't have side effects, ESLint will trigger a warning.

**Decription of the bug reported**

The bug involves cases of false negatives, failing to identify expressions as unused. 

Considering the following repro-code that was produced using the [playground](https://typescript-eslint.io/play#ts=5.4.2&fileType=.tsx&code=LAKCA&eslintrc=N4KABGBEBOCuA2BTAzpAXGYBfEWg&tsconfig=N4KABGBEDGD2C2AHAlgGwKYCcDyiAuysAdgM6QBcYoEEkJemy0eAcgK6qoDCAFutAGsylBm3TgwAXxCSgA&tokens=false.) 

```
declare const foo: number | undefined;

foo; // error (expected)
foo as any; // no error (false positive)
<any>foo;  // no error (false positive)
foo!;  // no error (false positive)
```

The problem arises when using assertions in TypeScript code, such as `as, <type>, or !`, that are transalted to the following [node base types](https://use-form.netlify.app/interfaces/_node_modules__babel_types_lib_index_d_.tsasexpression.html)

* TSAsExpression
* TSNonNullExpression
* TSTypeAssertion

The expressions `foo as any, <any>foo, and foo!`  are not being used in the previous code and do not have side effects. However, ESLint does not report them as unused expressions, which is the bug reported in issue. This happens due to specifications of the TypeScript's language. 

These type of constructs are specific to TypeScript and are only relevant during TypeScript compilation. Therefore, ESLint rules in JavaScript wouldn't need to consider these particular cases. However, when ESLint is used with TypeScript, it needs to properly handle these TypeScript-specific.

# Changes to source code files

To address this bug the solution implied to add support for the TSAsExpression, TSNonNullExpression and TSTypeAssertion in rule source code:

![source-code](https://github.com/up201304504/typescript-eslint/assets/145560260/63ce9619-0084-45a7-9676-700e16238da8)
# Submit the fix

A Pull Request was submitted on the project's Github and can be found [here - #8668](https://github.com/typescript-eslint/typescript-eslint/pull/8668). The Pull Request successfully merged and closed and incorporated in the release [v7.3.0](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v7.3.0).