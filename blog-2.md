
---

## `blog-2.md`

```md
# How Generics Build Reusable and Strictly Typed Code in TypeScript

## Introduction

Generics are one of the most powerful features in TypeScript. They allow developers to create reusable components, functions, and classes while keeping full type safety.

Without generics, developers often duplicate logic for different data types. Generics solve this problem by making code flexible and strongly typed at the same time.

---

## What are Generics?

Generics allow a function or class to work with multiple data types without losing type information.

A generic type is usually written using angle brackets (`<>`).

```ts
function identity<T>(value: T): T {
  return value;
}