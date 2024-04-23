# Issue Description and Requirements

The issue is related to a bug that involves false negatives occurring when using assertions with TypeScript's ESLint [no-unused-expressions](https://typescript-eslint.io/rules/no-unused-expressions/) rule. The issue details can be found [here - #8654](https://github.com/typescript-eslint/typescript-eslint/issues/8654). 

**How the rule works**
 
The [**typescript-eslint/no-unused-expressions**](https://typescript-eslint.io/rules/no-unused-expressions/) rule in TypeScript ESLint extends the base [eslint/no-unused-expressions](https://eslint.org/docs/rules/no-unused-expressions) rule of Eslint and it basically checks for unused expressions in the source code.

An expression is considered unused when **has no side effects**, meaning it **doesn't affect the program's state** or **produce any visible effects**. For instance, the rule is:

* **Valid**: If an expression has side effects or if its result is used within the code, it won't trigger a warning.

* **Invalid**: If an expression is not used anywhere and doesn't have side effects, ESLint will trigger a warning.

**Description of the Bug Reported**

Considering the following scenario that was reproduced using the [typescript/eslint - playground](https://typescript-eslint.io/play#ts=5.4.2&fileType=.tsx&code=LAKCA&eslintrc=N4KABGBEBOCuA2BTAzpAXGYBfEWg&tsconfig=N4KABGBEDGD2C2AHAlgGwKYCcDyiAuysAdgM6QBcYoEEkJemy0eAcgK6qoDCAFutAGsylBm3TgwAXxCSgA&tokens=false.), with the following code snipet:

```
declare const foo: number | undefined;

foo; // error (expected)
foo as any; // no error (false positive)
<any>foo;  // no error (false positive)
foo!;  // no error (false positive)
```
And enabling the rule in the ESLint Config file as follows:

```
module.exports = {
  parser: "@typescript-eslint/parser",
  rules: {
    "@typescript-eslint/no-unused-expressions": "error",
  },
};
```

The following output was obtained:

![image](https://github.com/up201304504/typescript-eslint/assets/145563295/e0a2c5ee-aaa0-47a1-b642-2e8c369762c7)


As observed, the expressions `foo as any, <any>foo, and foo!` are not being used in the previous code and do not have side effects. However, an error is not being triggered for all the lines while enabling the no-unused-expressions rule. Basically, the problem arises because of the use assertions in TypeScript code, such as `as, <type>, or !`.

This happens due to specifications of the TypeScript's language. These type of constructs are specific to TypeScript and are only relevant during TypeScript compilation. Therefore, ESLint rules in JavaScript does not need to consider these particular cases. However, when ESLint is used with TypeScript, it needs to properly handle these TypeScript-specific.

# Design of the fix

The bug-fix implied to understand how the `no-unused-expressions.ts` rule is defined and implemented. This involves understanding how expressions are parsed and checked for usage. The following class diagram provides a visual overview of the classes involved and its dependencies, ensuring that the bug-fix don't inadvertently introduce new issues elsewhere in the project:

![class_diagram](https://github.com/up201304504/typescript-eslint/assets/145560260/527acc2f-e1d0-44b8-aa10-f6f09ab49f82)

To help illustrate the logic and conditions involved in determining whether an expression is considered used or unused, the following activity diagram shows how the rule currently works with a high level of abstraction:

![before_fixing](https://github.com/up201304504/typescript-eslint/assets/145560260/4a5c495e-626d-417e-b660-cfe1cd34f612)

The difference in the following activity diagrams lies on the AST node types being compared. In the original code it only checks for one specific AST node type, _TSInstantiationExpression_. With the fix, the expressionType checks four specified AST node types:

* TSInstantiationExpression;
* TSAsExpression; 
* TSNonNullExpression;
* TSTypeAssertion.

![afer_fix](https://github.com/up201304504/typescript-eslint/assets/145560260/3e84f695-5bab-418b-a6ea-3ed5fcf677bf)

# Changes to source code files

To address this bug the solution implied to add support for the _TSAsExpression, TSNonNullExpression and TSTypeAssertion_ constructor in the rule source code under the class `packages/eslint-plugin/src/rules/no-unused-expressions.ts`:

![source-code](https://github.com/up201304504/typescript-eslint/assets/145560260/63ce9619-0084-45a7-9676-700e16238da8)

Before the bug-fix, the code checked if the expression type was `TSInstantiationExpression` and if so, it applied the ESLint rule to the inner expression of the instantiation. After the fix, the rule now correctly handles these assertion expressions, ensuring that they are properly checked for unused expressions, fixing the false negatives scenarios, as observed when reproducing the code in the playground:

![after-fix](https://github.com/up201304504/typescript-eslint/assets/145560260/0f1fe615-ab76-46b9-ae14-86b60f5c354b)

# Submit the fix

A Pull Request was submitted on the project's Github and can be found [here - #8668](https://github.com/typescript-eslint/typescript-eslint/pull/8668). The Pull Request successfully merged and closed and incorporated in the release [v7.3.0](https://github.com/typescript-eslint/typescript-eslint/releases/tag/v7.3.0).