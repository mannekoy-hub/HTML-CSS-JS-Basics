# TypeScript Basics: A Complete Step-by-Step Guide

TypeScript (TS) is JavaScript with **static types**. You write TS, the compiler checks it for mistakes, then it outputs plain JavaScript. If you know JavaScript, you already know most of TypeScript. See `JavaScript-Basics.md` first if you need a refresher.

## Table of Contents

1. [What is TypeScript?](#1-what-is-typescript)
2. [Setup & Running TypeScript](#2-setup--running-typescript)
3. [Basic Types](#3-basic-types)
4. [Type Annotations & Inference](#4-type-annotations--inference)
5. [Arrays & Tuples](#5-arrays--tuples)
6. [Objects, Interfaces & Type Aliases](#6-objects-interfaces--type-aliases)
7. [Union & Intersection Types](#7-union--intersection-types)
8. [Literal Types & Enums](#8-literal-types--enums)
9. [Functions](#9-functions)
10. [Type Narrowing](#10-type-narrowing)
11. [Classes](#11-classes)
12. [Generics](#12-generics)
13. [Utility Types](#13-utility-types)
14. [`keyof`, `typeof`, Indexed Access & Mapped Types](#14-keyof-typeof-indexed-access--mapped-types)
15. [Conditional Types](#15-conditional-types)
16. [Type Assertions & Non-null Assertion](#16-type-assertions--non-null-assertion)
17. [`unknown`, `any` & `never`](#17-unknown-any--never)
18. [Modules & Declaration Files](#18-modules--declaration-files)
19. [Async/Await & Promises with Types](#19-asyncawait--promises-with-types)
20. [Error Handling](#20-error-handling)
21. [`tsconfig.json`](#21-tsconfigjson)
22. [TypeScript with the DOM](#22-typescript-with-the-dom)
23. [Decorators (Overview)](#23-decorators-overview)
24. [Best Practices](#24-best-practices)
25. [Mini Project: Typed Task Manager](#25-mini-project-typed-task-manager)
26. [What to Learn Next](#26-what-to-learn-next)

---

## 1. What is TypeScript?

- A **superset** of JavaScript: all valid JS is valid TS.
- Adds **types** so errors are caught while you code, not when users run it.
- Compiles to JavaScript (`.ts` -> `.js`).
- Types are erased at runtime; they exist only for development.

```ts
// JavaScript: bug found only at runtime
function add(a, b) { return a + b; }
add("5", 2);   // "52" (no warning)

// TypeScript: bug found immediately
function addTS(a: number, b: number): number { return a + b; }
// addTS("5", 2);  // Error: Argument of type 'string' is not assignable to 'number'
```

---

## 2. Setup & Running TypeScript

### Step 1: Install Node.js
Download from nodejs.org.

### Step 2: Create a project

```bash
mkdir my-ts-app
cd my-ts-app
npm init -y
npm install --save-dev typescript
npx tsc --init
```

### Step 3: Write `index.ts`

```ts
const message: string = "Hello, TypeScript!";
console.log(message);
```

### Step 4: Compile and run

```bash
npx tsc            # compiles .ts -> .js using tsconfig.json
node index.js
```

### Faster options

```bash
npx tsc --watch               # recompile on save
npm install --save-dev tsx    # run TS directly
npx tsx index.ts
```

Or try code instantly in the [TypeScript Playground](https://www.typescriptlang.org/play).

---

## 3. Basic Types

```ts
let username: string = "Ana";
let age: number = 25;
let isActive: boolean = true;
let big: bigint = 100n;
let id: symbol = Symbol("id");
let nothing: null = null;
let notSet: undefined = undefined;
```

### Special types

```ts
let anything: any = 5;        // opts out of type checking (avoid!)
let safe: unknown = "hi";     // like any, but must be checked before use
function fail(): never {      // function that never returns
  throw new Error("boom");
}
function log(): void {        // returns nothing
  console.log("hi");
}
```

### Number formats

```ts
let decimal: number = 10;
let hex: number = 0xff;
let binary: number = 0b1010;
let float: number = 3.14;
```

---

## 4. Type Annotations & Inference

### Annotation: you state the type

```ts
let city: string = "Manila";
```

### Inference: TypeScript figures it out

```ts
let country = "Philippines";  // inferred as string
// country = 42;              // Error

const pi = 3.14;              // inferred as the literal type 3.14 (const)
let count = 0;                // number
```

**Tip:** let inference work when it is obvious. Annotate function parameters, public APIs, and variables declared without a value.

```ts
let later: string;            // annotation needed (no initial value)
later = "assigned";
```

---

## 5. Arrays & Tuples

### Arrays

```ts
const nums: number[] = [1, 2, 3];
const names: Array<string> = ["Ana", "Ben"];   // generic syntax
const mixed: (string | number)[] = ["a", 1];

nums.push(4);
// nums.push("5");   // Error
```

### Readonly arrays

```ts
const fixed: readonly number[] = [1, 2, 3];
// fixed.push(4);    // Error
```

### Tuples (fixed length and types by position)

```ts
let pair: [string, number] = ["age", 25];
pair[0];             // string
pair[1];             // number

// Named and optional elements
let point: [x: number, y: number, z?: number] = [1, 2];

// Rest in tuples
let rest: [string, ...number[]] = ["scores", 90, 85, 70];

// Destructuring
const [label, value] = pair;
```

---

## 6. Objects, Interfaces & Type Aliases

### Inline object type

```ts
const user: { name: string; age: number } = { name: "Ana", age: 20 };
```

### Optional and readonly properties

```ts
interface User {
  readonly id: number;   // cannot be changed after creation
  name: string;
  email?: string;        // optional
}

const u: User = { id: 1, name: "Ana" };
// u.id = 2;             // Error: readonly
```

### Interfaces

```ts
interface Person {
  name: string;
  age: number;
  greet(): string;
}

const p: Person = {
  name: "Ana",
  age: 20,
  greet() {
    return `Hi, I'm ${this.name}`;
  },
};
```

### Extending interfaces

```ts
interface Employee extends Person {
  role: string;
}
```

### Type aliases

```ts
type Point = { x: number; y: number };
type ID = string | number;
type Callback = (err: Error | null, data?: string) => void;
```

### `interface` vs `type`

| Feature | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Extend | `extends` | `&` (intersection) |
| Declaration merging | Yes | No |
| Unions, primitives, tuples | No | Yes |
| Implemented by classes | Yes | Yes (object types) |

Rule of thumb: use `interface` for object shapes and public APIs, `type` for everything else (unions, tuples, mapped types).

### Index signatures

```ts
interface Scores {
  [subject: string]: number;
}
const scores: Scores = { math: 90, english: 85 };
```

### Excess property checks

```ts
// const bad: Point = { x: 1, y: 2, z: 3 };  // Error: 'z' does not exist
```

---

## 7. Union & Intersection Types

### Union (`|`): one of several types

```ts
let id: string | number;
id = "abc";
id = 123;
// id = true;   // Error

function printId(id: string | number) {
  console.log(id);
}
```

### Intersection (`&`): combine types

```ts
type HasName = { name: string };
type HasAge = { age: number };
type PersonInfo = HasName & HasAge;

const person: PersonInfo = { name: "Ana", age: 20 };
```

### Discriminated unions (very powerful)

```ts
type Circle = { kind: "circle"; radius: number };
type Square = { kind: "square"; size: number };
type Shape = Circle | Square;

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.size ** 2;
  }
}
```

---

## 8. Literal Types & Enums

### Literal types

```ts
type Direction = "up" | "down" | "left" | "right";
let move: Direction = "up";
// move = "forward";   // Error

type DiceRoll = 1 | 2 | 3 | 4 | 5 | 6;
```

### `as const`

```ts
const config = {
  mode: "dark",
  retries: 3,
} as const;
// config.mode is "dark" (not string), and everything is readonly
```

### Enums

```ts
enum Status {
  Pending,     // 0
  Active,      // 1
  Done,        // 2
}
let s: Status = Status.Active;

enum Role {
  Admin = "ADMIN",
  User = "USER",
}
Role.Admin;    // "ADMIN"
```

> Many teams prefer a union of string literals over enums (it adds no runtime code):

```ts
const Roles = ["admin", "user"] as const;
type RoleType = (typeof Roles)[number];  // "admin" | "user"
```

---

## 9. Functions

### Typed parameters and return values

```ts
function add(a: number, b: number): number {
  return a + b;
}

const multiply = (a: number, b: number): number => a * b;
```

### Optional and default parameters

```ts
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Hello"}, ${name}`;
}

function power(base: number, exp: number = 2): number {
  return base ** exp;
}
```

### Rest parameters

```ts
function sum(...nums: number[]): number {
  return nums.reduce((a, b) => a + b, 0);
}
```

### Function types

```ts
type MathFn = (a: number, b: number) => number;
const subtract: MathFn = (a, b) => a - b;   // a and b inferred as number
```

### Void and never

```ts
function log(msg: string): void {
  console.log(msg);
}
```

### Overloads

```ts
function format(value: string): string;
function format(value: number): string;
function format(value: string | number): string {
  return typeof value === "string" ? value.toUpperCase() : value.toFixed(2);
}
```

### `this` parameter

```ts
interface Counter {
  count: number;
  inc(this: Counter): void;
}
```

### Callbacks

```ts
function fetchData(onDone: (data: string) => void): void {
  setTimeout(() => onDone("loaded"), 500);
}
```

---

## 10. Type Narrowing

TypeScript narrows a broad type into a specific one inside checks.

### `typeof`

```ts
function double(x: string | number) {
  if (typeof x === "string") {
    return x.repeat(2);     // x is string
  }
  return x * 2;             // x is number
}
```

### Truthiness

```ts
function print(s?: string) {
  if (s) {
    console.log(s.toUpperCase());  // s is string
  }
}
```

### `in` operator

```ts
type Fish = { swim(): void };
type Bird = { fly(): void };

function move(animal: Fish | Bird) {
  if ("swim" in animal) animal.swim();
  else animal.fly();
}
```

### `instanceof`

```ts
function show(d: Date | string) {
  if (d instanceof Date) return d.toISOString();
  return d;
}
```

### Custom type guards

```ts
function isString(value: unknown): value is string {
  return typeof value === "string";
}

function handle(x: unknown) {
  if (isString(x)) {
    x.toUpperCase();   // x is string here
  }
}
```

### Exhaustiveness checking with `never`

```ts
type Shape = { kind: "circle"; r: number } | { kind: "square"; s: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle": return Math.PI * shape.r ** 2;
    case "square": return shape.s ** 2;
    default: {
      const _exhaustive: never = shape;  // errors if a new kind is added and not handled
      return _exhaustive;
    }
  }
}
```

---

## 11. Classes

```ts
class Animal {
  // Parameter properties: declare and assign in one step
  constructor(
    public name: string,
    protected age: number,
    private secret: string = "hidden"
  ) {}

  speak(): string {
    return `${this.name} makes a sound`;
  }
}

const a = new Animal("Rex", 3);
a.name;       // OK (public)
// a.age;     // Error (protected)
// a.secret;  // Error (private)
```

### Access modifiers

| Modifier | Accessible from |
|---|---|
| `public` (default) | Anywhere |
| `protected` | Class and subclasses |
| `private` | Class only (TS check) |
| `#field` | Class only (true JS runtime privacy) |

### Inheritance and `override`

```ts
class Dog extends Animal {
  constructor(name: string, age: number, public breed: string) {
    super(name, age);
  }

  override speak(): string {
    return `${this.name} barks`;
  }
}
```

### Readonly, static, getters and setters

```ts
class Circle {
  static readonly PI = 3.14159;
  readonly id = Math.random();
  #radius = 1;

  get radius(): number {
    return this.#radius;
  }
  set radius(value: number) {
    if (value <= 0) throw new Error("Invalid radius");
    this.#radius = value;
  }
}
```

### Abstract classes

```ts
abstract class Shape {
  abstract area(): number;

  describe(): string {
    return `Area: ${this.area()}`;
  }
}

class Rect extends Shape {
  constructor(private w: number, private h: number) {
    super();
  }
  area(): number {
    return this.w * this.h;
  }
}
```

### Implementing interfaces

```ts
interface Printable {
  print(): void;
}

class Doc implements Printable {
  print(): void {
    console.log("Printing...");
  }
}
```

---

## 12. Generics

Generics let you write reusable code that works with many types while staying type-safe.

### Generic functions

```ts
function identity<T>(value: T): T {
  return value;
}

identity<string>("hi");   // explicit
identity(42);             // inferred as number
```

### Generic arrays and helpers

```ts
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

first([1, 2, 3]);         // number | undefined
first(["a", "b"]);        // string | undefined
```

### Generic interfaces and types

```ts
interface ApiResponse<T> {
  data: T;
  status: number;
}

const res: ApiResponse<{ name: string }> = {
  data: { name: "Ana" },
  status: 200,
};

type Pair<A, B> = [A, B];
```

### Generic classes

```ts
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }
  pop(): T | undefined {
    return this.items.pop();
  }
  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }
}

const stack = new Stack<number>();
stack.push(1);
// stack.push("x");   // Error
```

### Constraints

```ts
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}
getLength("hello");     // 5
getLength([1, 2, 3]);   // 3
// getLength(42);       // Error
```

### Using `keyof` with generics

```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const person = { name: "Ana", age: 20 };
getProp(person, "name");   // string
// getProp(person, "foo"); // Error
```

### Default type parameters

```ts
interface Box<T = string> {
  value: T;
}
const b: Box = { value: "text" };
```

---

## 13. Utility Types

Built-in helpers that transform existing types.

```ts
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
}
```

| Utility | Result | Example |
|---|---|---|
| `Partial<T>` | All properties optional | `Partial<User>` |
| `Required<T>` | All properties required | `Required<User>` |
| `Readonly<T>` | All properties readonly | `Readonly<User>` |
| `Pick<T, K>` | Keep only listed keys | `Pick<User, "id" \| "name">` |
| `Omit<T, K>` | Remove listed keys | `Omit<User, "email">` |
| `Record<K, V>` | Object with keys K and values V | `Record<string, number>` |
| `Exclude<U, X>` | Remove types from a union | `Exclude<"a" \| "b", "a">` |
| `Extract<U, X>` | Keep types from a union | `Extract<"a" \| "b", "a">` |
| `NonNullable<T>` | Remove `null` and `undefined` | `NonNullable<string \| null>` |
| `ReturnType<F>` | Return type of a function | `ReturnType<typeof fn>` |
| `Parameters<F>` | Tuple of parameter types | `Parameters<typeof fn>` |
| `Awaited<T>` | Unwrap a Promise | `Awaited<Promise<string>>` |

### Examples

```ts
function updateUser(id: number, changes: Partial<User>) {
  // changes may include any subset of User's fields
}
updateUser(1, { name: "Ben" });

type PublicUser = Omit<User, "email">;
type UserPreview = Pick<User, "id" | "name">;

const roles: Record<"admin" | "user", string[]> = {
  admin: ["read", "write"],
  user: ["read"],
};

function makeUser() {
  return { id: 1, name: "Ana" };
}
type MadeUser = ReturnType<typeof makeUser>;   // { id: number; name: string }

type Result = Awaited<Promise<number>>;        // number
```

---

## 14. `keyof`, `typeof`, Indexed Access & Mapped Types

### `keyof`: union of an object's keys

```ts
type User = { id: number; name: string };
type UserKeys = keyof User;   // "id" | "name"
```

### `typeof`: get a type from a value

```ts
const defaults = { theme: "dark", fontSize: 14 };
type Defaults = typeof defaults;   // { theme: string; fontSize: number }
```

### Indexed access types

```ts
type NameType = User["name"];          // string
type IdOrName = User["id" | "name"];   // number | string

const arr = ["a", "b"] as const;
type Item = (typeof arr)[number];      // "a" | "b"
```

### Mapped types

```ts
type Optional<T> = {
  [K in keyof T]?: T[K];
};

type Flags<T> = {
  [K in keyof T]: boolean;
};

// Remove readonly with -readonly, optionality with -?
type Mutable<T> = { -readonly [K in keyof T]-?: T[K] };
```

### Template literal types

```ts
type Event = "click" | "hover";
type Handler = `on${Capitalize<Event>}`;   // "onClick" | "onHover"
```

---

## 15. Conditional Types

```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<"hi">;   // true
type B = IsString<42>;     // false
```

### `infer`

```ts
type ElementType<T> = T extends (infer U)[] ? U : T;

type X = ElementType<number[]>;   // number
type Y = ElementType<string>;     // string
```

### Distributive behavior

```ts
type ToArray<T> = T extends any ? T[] : never;
type R = ToArray<string | number>;   // string[] | number[]
```

---

## 16. Type Assertions & Non-null Assertion

### `as`: you tell TS the type (it trusts you, so be careful)

```ts
const input = document.getElementById("name") as HTMLInputElement;
input.value;

const data = JSON.parse('{"a":1}') as { a: number };
```

### Non-null assertion `!`

```ts
const el = document.querySelector("#app")!;   // "I promise it's not null"
```

### `satisfies` (checks a type without widening it)

```ts
type Colors = Record<string, string | number[]>;

const palette = {
  red: [255, 0, 0],
  green: "#00ff00",
} satisfies Colors;

palette.red.map((n) => n * 2);   // still known as number[]
palette.green.toUpperCase();     // still known as string
```

> Prefer narrowing and type guards over assertions whenever possible. Assertions can hide real bugs.

---

## 17. `unknown`, `any` & `never`

```ts
// any: no checking at all (avoid)
let a: any = "hi";
a.nonExistent();          // no error (crashes at runtime)

// unknown: safe alternative. You must narrow before using
let u: unknown = "hi";
// u.toUpperCase();       // Error
if (typeof u === "string") {
  u.toUpperCase();        // OK
}

// never: a value that can't exist
function throwError(msg: string): never {
  throw new Error(msg);
}
```

Use `unknown` for data you don't trust (API responses, `JSON.parse`, caught errors).

---

## 18. Modules & Declaration Files

### Exporting and importing

```ts
// types.ts
export interface User {
  id: number;
  name: string;
}
export type Role = "admin" | "user";

// utils.ts
export function greet(user: User): string {
  return `Hello, ${user.name}`;
}
export default class Logger {}

// main.ts
import Logger, { greet } from "./utils";
import type { User, Role } from "./types";   // type-only import (erased at runtime)
```

### Namespaces (older style; prefer modules)

```ts
namespace Geometry {
  export const PI = 3.14;
}
```

### Declaration files (`.d.ts`)

Describe types for JavaScript libraries.

```bash
npm install --save-dev @types/node @types/express
```

```ts
// custom.d.ts
declare module "untyped-lib" {
  export function doThing(x: string): number;
}

declare global {
  interface Window {
    myApp: { version: string };
  }
}
```

---

## 19. Async/Await & Promises with Types

```ts
interface Post {
  id: number;
  title: string;
}

async function getPosts(): Promise<Post[]> {
  const res = await fetch("https://jsonplaceholder.typicode.com/posts");
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as Post[];
}

getPosts().then((posts) => console.log(posts[0].title));
```

### Typing Promises

```ts
const wait = (ms: number): Promise<string> =>
  new Promise((resolve) => setTimeout(() => resolve(`Waited ${ms}ms`), ms));

const [a, b] = await Promise.all([wait(100), getPosts()]);
// a: string, b: Post[]
```

### Generic fetch helper

```ts
async function http<T>(url: string): Promise<T> {
  const res = await fetch(url);
  if (!res.ok) throw new Error(res.statusText);
  return res.json() as Promise<T>;
}

const post = await http<Post>("https://jsonplaceholder.typicode.com/posts/1");
```

---

## 20. Error Handling

Caught errors are `unknown` (with `strict` on), so narrow them:

```ts
try {
  JSON.parse("bad");
} catch (error) {
  if (error instanceof Error) {
    console.error(error.message);
  } else {
    console.error("Unknown error", error);
  }
}
```

### Custom errors

```ts
class HttpError extends Error {
  constructor(public status: number, message: string) {
    super(message);
    this.name = "HttpError";
  }
}

try {
  throw new HttpError(404, "Not found");
} catch (e) {
  if (e instanceof HttpError) console.log(e.status);
}
```

### Result pattern (errors as values)

```ts
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function parseNumber(s: string): Result<number> {
  const n = Number(s);
  return Number.isNaN(n)
    ? { ok: false, error: new Error("Not a number") }
    : { ok: true, value: n };
}

const r = parseNumber("42");
if (r.ok) console.log(r.value);
else console.error(r.error.message);
```

---

## 21. `tsconfig.json`

Generated by `npx tsc --init`. A solid starting point:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "noUncheckedIndexedAccess": true,
    "sourceMap": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

Key options:

| Option | Purpose |
|---|---|
| `strict` | Turns on all strict checks (**always enable**) |
| `target` | JS version to output |
| `module` | Module system for output |
| `outDir` / `rootDir` | Where compiled files go / where sources live |
| `noImplicitAny` | Error when a type would silently be `any` |
| `strictNullChecks` | `null` and `undefined` aren't assignable to other types |
| `noUncheckedIndexedAccess` | `arr[i]` becomes `T \| undefined` |
| `esModuleInterop` | Smoother imports of CommonJS modules |
| `skipLibCheck` | Faster builds; skip checking `.d.ts` of libraries |

### Strict null checks in action

```ts
let name: string = "Ana";
// name = null;           // Error with strictNullChecks

let maybe: string | null = null;
// maybe.length;          // Error: possibly null
maybe?.length;            // OK
```

---

## 22. TypeScript with the DOM

```ts
const button = document.querySelector<HTMLButtonElement>("#btn");
const input = document.getElementById("name") as HTMLInputElement;

button?.addEventListener("click", (event: MouseEvent) => {
  console.log(event.clientX, input.value);
});

const form = document.querySelector("form")!;
form.addEventListener("submit", (e: SubmitEvent) => {
  e.preventDefault();
});

const div = document.createElement("div");   // HTMLDivElement
div.textContent = "Hello";
document.body.append(div);
```

Make sure `"lib": ["DOM", "ES2022"]` is included (or leave `lib` unset so defaults apply).

---

## 23. Decorators (Overview)

Decorators add behavior to classes and members. Modern TypeScript (5+) supports the standard ECMAScript decorators.

```ts
function logged<This, Args extends any[], Return>(
  target: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext
) {
  return function (this: This, ...args: Args): Return {
    console.log(`Calling ${String(context.name)} with`, args);
    return target.call(this, ...args);
  };
}

class Calculator {
  @logged
  add(a: number, b: number) {
    return a + b;
  }
}

new Calculator().add(1, 2);   // logs: Calling add with [1, 2]
```

Frameworks like Angular and NestJS use decorators heavily (they often need `"experimentalDecorators": true` in `tsconfig.json`).

---

## 24. Best Practices

- Always enable `"strict": true`.
- Avoid `any`; use `unknown`, generics, or proper types.
- Let inference work; annotate function parameters and exports.
- Prefer `interface` for object shapes, `type` for unions and utilities.
- Prefer string-literal unions over `enum` for simple cases.
- Use discriminated unions to model states.
- Narrow types with guards instead of using `as`.
- Use `readonly` and `as const` for data that shouldn't change.
- Validate external data at runtime (for example with Zod); types disappear after compile.
- Use `import type` for type-only imports.
- Use ESLint (`typescript-eslint`) and Prettier.
- Keep types close to where they're used; export only what's shared.

---

## 25. Mini Project: Typed Task Manager

**src/task.ts**

```ts
export type Priority = "low" | "medium" | "high";

export interface Task {
  readonly id: number;
  title: string;
  done: boolean;
  priority: Priority;
  createdAt: Date;
}

export type NewTask = Omit<Task, "id" | "done" | "createdAt">;
```

**src/manager.ts**

```ts
import type { Task, NewTask, Priority } from "./task";

export class TaskManager {
  private tasks: Task[] = [];
  private nextId = 1;

  add({ title, priority }: NewTask): Task {
    const task: Task = {
      id: this.nextId++,
      title,
      priority,
      done: false,
      createdAt: new Date(),
    };
    this.tasks.push(task);
    return task;
  }

  toggle(id: number): void {
    const task = this.tasks.find((t) => t.id === id);
    if (!task) throw new Error(`Task ${id} not found`);
    task.done = !task.done;
  }

  remove(id: number): boolean {
    const before = this.tasks.length;
    this.tasks = this.tasks.filter((t) => t.id !== id);
    return this.tasks.length < before;
  }

  filterBy(priority: Priority): Task[] {
    return this.tasks.filter((t) => t.priority === priority);
  }

  get stats(): { total: number; done: number; pending: number } {
    const done = this.tasks.filter((t) => t.done).length;
    return { total: this.tasks.length, done, pending: this.tasks.length - done };
  }

  list(): readonly Task[] {
    return this.tasks;
  }
}
```

**src/index.ts**

```ts
import { TaskManager } from "./manager";

const manager = new TaskManager();

manager.add({ title: "Learn TypeScript", priority: "high" });
manager.add({ title: "Build a project", priority: "medium" });
manager.toggle(1);

console.log(manager.list());
console.log(manager.stats);            // { total: 2, done: 1, pending: 1 }
console.log(manager.filterBy("high"));

// manager.add({ title: "Oops", priority: "urgent" });  // Error: not a valid Priority
```

Run it:

```bash
npx tsc
node dist/index.js
# or
npx tsx src/index.ts
```

---

## 26. What to Learn Next

1. A framework with TS: React, Vue, Angular, or Svelte
2. Backend: Node.js with Express, Fastify, or NestJS
3. Runtime validation: Zod or Valibot
4. Testing: Vitest or Jest with `ts-jest`
5. Advanced types: recursive types, variadic tuples, type-level programming
6. Tooling: `typescript-eslint`, Prettier, Vite, `tsx`

### Handy resources

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Total TypeScript](https://www.totaltypescript.com)
- [Type Challenges](https://github.com/type-challenges/type-challenges)

Happy typing!