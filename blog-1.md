# Why `any` is a Type Safety Hole and `unknown` is Safer in TypeScript

## Introduction

TypeScript is designed to provide type safety for JavaScript applications. However, using the `any` type can completely bypass that safety. That is why developers often call `any` a “type safety hole.”

A better alternative for handling unpredictable data is `unknown`. It forces developers to check the data type before using it, making applications safer and easier to maintain.

---

## What is `any`?

The `any` type disables TypeScript checking for a variable.

```ts
let value: any = "Hello";

value.toUpperCase();
value.notExistingMethod();