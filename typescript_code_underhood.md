
# TypeScript Compilation and the Role of tsconfig.json

## Introduction

TypeScript is a programming language built on JavaScript. It provides extra features like types and interfaces to help developers find mistakes in their code. However, browsers cannot directly run TypeScript code. We need a compiler called `tsc` to convert TypeScript into JavaScript. This process is called compilation.

## Detailed Explanation with Code Examples

### 1. What Happens During Compilation?

When we run the `tsc` command, the TypeScript compiler performs several tasks.

First, it reads the TypeScript code. Then, it checks the code for syntax and type errors. After checking, it removes TypeScript-specific features like type annotations and interfaces. Finally, it generates JavaScript code.

For example, TypeScript code:

```ts
let age: number = 20;

function greet(name: string): string {
  return "Hello " + name;
}
```

After compilation, JavaScript code looks like this:

```js
let age = 20;

function greet(name) {
  return "Hello " + name;
}
```

We can see that type information is removed. The generated JavaScript can run in a browser or Node.js.

### 2. What is tsconfig.json?

The `tsconfig.json` file is a configuration file for a TypeScript project. It tells the compiler how to compile the code. It controls settings like the JavaScript version, error checking, and output folder.

Example:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "strict": true,
    "outDir": "dist"
  }
}
```

Here, `target` selects the JavaScript version, `strict` enables strict type checking, and `outDir` sets the output folder.

## Conclusion

The `tsc` compiler checks TypeScript code and converts it into JavaScript. The `tsconfig.json` file controls the compilation settings. Both are important for managing a TypeScript project properly.

