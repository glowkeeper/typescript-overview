# An Overview of TypeScript

This is a tour of TypeScript for people who already know JavaScript. If you don't, or you'd like a
refresher, start with [An Overview of JavaScript](https://github.com/glowkeeper/javascript-overview),
which this overview builds on. TypeScript is an addition to JavaScript, so what you know about values,
functions, objects, classes, promises and modules still applies. Here we look at what TypeScript adds.

It won't teach you everything, but it should leave you knowing what there is to learn. It was written
with TypeScript 7 in mind.

In the examples, comments show what to expect:

- `// = value` is the value of an expression when the code runs
- `// type: ...` is the type that TypeScript has worked out
- a commented-out line ending `// error: ...` is a deliberate mistake. Remove the first `//` and the
  type checker will complain, with the message shown (or the start of it)

## Table of Contents

- [What is TypeScript?](#what-is-typescript)
- [Getting Started](#getting-started)
- [Basic Types](#basic-types)
- [Objects and Functions](#objects-and-functions)
- [Structural Typing](#structural-typing)
- [Unions and Narrowing](#unions-and-narrowing)
- [Generics](#generics)
- [Classes](#classes)
- [Building Types from Types](#building-types-from-types)
- [Data from Outside](#data-from-outside)
- [Modules and Third-Party Types](#modules-and-third-party-types)
- [Where to Go Next](#where-to-go-next)
- [Licence](#licence)

## What is TypeScript?

[TypeScript](https://www.typescriptlang.org/) is a language from Microsoft, first released in 2012,
that adds *static types* to JavaScript. You describe what kinds of value your code expects, and a type
checker reads the code and reports where those descriptions don't fit, before anything runs. Editors
use the same information for completion, navigation and refactoring.

Valid JavaScript is, syntactically, valid TypeScript, although the checker may well find things in it
to complain about.

The most important thing to understand is that **types don't exist at runtime**. To run TypeScript,
the types are removed, leaving JavaScript. It follows that:

- types don't change how your program behaves
- types can't check anything while it runs, such as what a server sends you
- a program with type errors can often still be run

TypeScript also doesn't promise to catch every type error. Its type system trades some strictness for
convenience, and you can overrule it. Think of it as a very good assistant rather than a proof.

## Getting Started

You'll need [Node.js](https://nodejs.org/) 22.18 or later. In an empty directory:

```sh
npm init -y
npm pkg set type=module
npm install --save-dev typescript @types/node
```

The compiler is called `tsc`, and its settings live in a file called `tsconfig.json`. Running
`npx tsc --init` will write one for you, but here's a small one that suits the examples in this
overview:

```json
{
    "compilerOptions": {
        "target": "esnext",
        "module": "nodenext",
        "types": ["node"],
        "noEmit": true,
        "allowImportingTsExtensions": true,
        "erasableSyntaxOnly": true,
        "verbatimModuleSyntax": true,
        "noUncheckedIndexedAccess": true
    }
}
```

TypeScript files end in `.ts`. Put this in `hello.ts`:

```ts
// hello.ts
const greeting: string = "Hello, world";
console.log(greeting);
```

Then there are two separate things you can do with it:

```sh
node hello.ts   # run it
npx tsc         # type check every .ts file in the project
```

Node runs TypeScript by stripping out the types. **It doesn't check them.** Try changing `"Hello, world"`
to `42`: `node` will happily print it, while `tsc` reports an error. So run both, or let your editor do
the checking as you type. `npx tsc --watch` re-checks whenever you save.

Because Node only strips types, it can't handle the few TypeScript features that need to be turned into
other JavaScript. The `erasableSyntaxOnly` setting makes `tsc` point them out. Node also ignores
`tsconfig.json`.

Not everything runs TypeScript directly. Browsers don't. For them, a build tool (such as
[Vite](https://vite.dev/)) or `tsc` itself turns `.ts` files into `.js` files.

TypeScript 7 is *strict* by default, and this overview assumes that. In older projects you may find
strictness turned off, which lets many mistakes through. TypeScript 7 is also a rewrite of the compiler
that is much faster than before. Some tools that build on the compiler haven't caught up yet, and still
need TypeScript 6.

## Basic Types

A type annotation is a colon followed by a type.

```ts
// The primitive types match the ones that typeof knows about
const title: string = "Dune";
const pages: number = 412;
const inPrint: boolean = true;
const huge: bigint = 10n;

// Usually you needn't say, because TypeScript infers the type
let copies = 3; // type: number
// copies = "three"; // error: Type 'string' is not assignable to type 'number'

// With const the value can't change, so the type can be the value itself. This
// is called a 'literal type'
const format = "paperback"; // type: "paperback"

// Mistakes you'd otherwise discover when the code ran are found early
// title.toUppercase(); // error: Property 'toUppercase' does not exist on type 'string'
```

A good habit is to annotate function parameters (and, often, return types), and to let inference do
most of the rest.

### Arrays and Tuples

```ts
// An array type is the element type followed by []. Array<string> means the same
const authors: string[] = ["Ursula", "Octavia"];
const years: Array<number> = [1969, 1979];
// authors.push(1993); // error: Argument of type 'number' is not assignable to parameter of type 'string'

// Our noUncheckedIndexedAccess setting reminds us that an element might not be
// there
const third = authors[2]; // type: string | undefined
// third.toUpperCase(); // error: 'third' is possibly 'undefined'
third?.toUpperCase(); // = undefined

// A tuple is an array with a fixed length, and a type for each position
const entry: [string, number] = ["Kindred", 1979];
const [name, year] = entry;
year; // type: number
// entry[2]; // error: Tuple type '[string, number]' of length '2' has no element at index '2'

// readonly forbids changes. As ever, this is checked but not enforced at runtime
const fixed: readonly string[] = ["a", "b"];
// fixed.push("c"); // error: Property 'push' does not exist on type 'readonly string[]'
```

### `any` and `unknown`

Two types can hold any value at all, and they behave very differently.

```ts
// any switches type checking off. Nothing here is reported, although calling
// oops() would throw
const loose: any = 42;
const oops = () => loose.toUpperCase();

// unknown also accepts anything, but you must find out what you've got before
// using it
const careful: unknown = "forty-two";
// careful.toUpperCase(); // error: 'careful' is of type 'unknown'
if (typeof careful === "string") {
    careful.toUpperCase(); // = "FORTY-TWO"
}

// Parameters with no annotation and nothing to infer from would be any, which
// strict mode rejects
// function double(x) { return x * 2; } // error: Parameter 'x' implicitly has an 'any' type
```

Prefer `unknown`. `any` is contagious: whatever you get from an `any` is `any` too.

### Overruling the Checker

```ts
// 'as' is a type assertion: "trust me, it's one of these". It converts nothing
const raw: unknown = "123";
const asNumber = raw as number;
typeof asNumber; // = "string"

// A trailing ! asserts that a value isn't null or undefined. Again, nothing is
// checked when the code runs
const found = ["a", "b"].find((s) => s.startsWith("z")); // type: string | undefined
const sure = found!; // type: string
sure; // = undefined
```

Both are occasionally necessary. When you reach for one, you're taking on the checker's job.

## Objects and Functions

You can describe the shape of an object inline, but it's usual to give the shape a name, with
`interface` or `type`.

```ts
interface Book {
    title: string;
    year: number;
    subtitle?: string; // optional
    readonly isbn: string; // can't be reassigned
}

const book: Book = { title: "Emma", year: 1815, isbn: "x-1" };
book.year = 1816;
// book.isbn = "x-2"; // error: Cannot assign to 'isbn' because it is a read-only property
// const broken: Book = { title: "Emma" }; // error: Type '{ title: string; }' is missing the following properties

// An optional property might be undefined, so deal with that
book.subtitle; // type: string | undefined
(book.subtitle ?? "").length; // = 0

// A type alias can name an object shape too...
type Point = { x: number; y: number };

// ...and, unlike an interface, any other type
type Id = string | number;
type Pair = [Id, Id];

// Interfaces are extended with extends, and aliases combined with &
interface AudioBook extends Book {
    minutes: number;
}
type Point3D = Point & { z: number };

// For objects used as dictionaries, there's Record
const stock: Record<string, number> = { emma: 2 };
stock["persuasion"]; // type: number | undefined
```

For object shapes, `interface` and `type` are largely interchangeable. One difference is that two
interfaces with the same name are merged, whereas two aliases clash. Pick a convention and stick to it.

### Functions

```ts
// Annotate the parameters, and optionally what's returned
function area(width: number, height: number): number {
    return width * height;
}
// area(2); // error: Expected 2 arguments, but got 1
// area(2, 3, 4); // error: Expected 2 arguments, but got 3

// Optional, default and rest parameters
function greet(name: string, punctuation = "!", title?: string): string {
    return `Hello, ${title ?? ""}${name}${punctuation}`;
}
greet("Ada"); // = "Hello, Ada!"
const sum = (...xs: number[]) => xs.reduce((a, b) => a + b, 0);
sum(1, 2, 3); // = 6

// Functions have types too
type Comparer = (a: string, b: string) => number;

// Here the parameter types are inferred from Comparer
const byLength: Comparer = (a, b) => a.length - b.length;
["ccc", "a"].toSorted(byLength)[0]; // = "a"

// void means that the return value isn't meant to be used
function log(message: string): void {
    console.log(message);
}
```

Unlike JavaScript, TypeScript objects to the wrong number of arguments.

### `satisfies`

An annotation gives a value the type you name, and forgets any extra detail. The `satisfies` operator
checks a value against a type, but keeps the type that was inferred.

```ts
type Palette = Record<string, string | number[]>;

const annotated: Palette = { red: "#f00", green: [0, 255, 0] };
annotated["red"]; // type: string | number[] | undefined

const checked = { red: "#f00", green: [0, 255, 0] } satisfies Palette;
checked.red; // type: string
checked.red.toUpperCase(); // = "#F00"
// checked.blue; // error: Property 'blue' does not exist
```

## Structural Typing

If you're used to Java or C#, this may surprise you. In those languages, a value fits a type because it
was *declared* to. In TypeScript, a value fits a type if it has the right *shape*. Names don't matter.

```ts
interface Named {
    name: string;
}

class Dog {
    name = "Rex";
    bark() {
        return "Woof";
    }
}

function introduce(thing: Named): string {
    return `This is ${thing.name}`;
}

// Dog never mentions Named, but it has a name, so it will do
introduce(new Dog()); // = "This is Rex"

// So will any object with extra properties
const ship = { name: "Beagle", masts: 3 };
introduce(ship); // = "This is Beagle"

// But an object literal written directly in place is checked for extra
// properties, since they're probably mistakes
// introduce({ name: "Beagle", masts: 3 }); // error: Object literal may only specify known properties
```

This suits JavaScript, where objects are often built on the fly. It also means that two types you think
of as different may be interchangeable.

```ts
type Metres = number;
type Feet = number;

const height: Feet = 100;
const distance: Metres = height; // no complaint: both are just numbers

// If it matters, you can add a property that exists only in the types. This is
// known as 'branding'
type UserId = string & { readonly __brand: "UserId" };
const toUserId = (s: string) => s as UserId;

function loadUser(id: UserId): string {
    return `user ${id}`;
}
loadUser(toUserId("42")); // = "user 42"
// loadUser("42"); // error: Argument of type 'string' is not assignable to parameter of type 'UserId'
```

One consequence of choosing convenience over strictness is that some unsafe code is accepted.

```ts
const cats: { name: string; lives: number }[] = [{ name: "Tom", lives: 9 }];
const things: { name: string }[] = cats; // allowed: every cat has a name
things.push({ name: "teapot" }); // also allowed
// TypeScript thinks that a second cat would have lives, but it's our teapot
cats[1]?.lives; // type: number | undefined
cats[1]?.lives; // = undefined
```

## Unions and Narrowing

A *union* type, written with `|`, is a value that may be one of several types. You can only do what's
safe for all of them, until you *narrow* it by checking which you've got. TypeScript follows your
ordinary JavaScript checks to do this.

```ts
function describe(input: string | number | string[] | Date | null): string {
    // input.toString(); // error: 'input' is possibly 'null'
    if (input === null) {
        return "nothing";
    }
    if (typeof input === "string") {
        input; // type: string
        return input.toUpperCase();
    }
    if (typeof input === "number") {
        return input.toFixed(1);
    }
    if (Array.isArray(input)) {
        return input.join("+");
    }
    // Only one possibility is left
    input; // type: Date
    return String(input.getFullYear());
}

describe(null); // = "nothing"
describe(2); // = "2.0"
describe(["a", "b"]); // = "a+b"
```

`instanceof` and `in` narrow too.

### Literal Types

```ts
// A union of literal types allows only the listed values
type Direction = "north" | "south" | "east" | "west";

function move(direction: Direction): string {
    return `Going ${direction}`;
}
move("north"); // = "Going north"
// move("up"); // error: Argument of type '"up"' is not assignable to parameter of type 'Direction'

// Inference may be wider than you'd like: object properties can be changed
const trip = { heading: "north" };
trip.heading; // type: string
// move(trip.heading); // error: Argument of type 'string' is not assignable to parameter of type 'Direction'

// 'as const' asks for the narrowest, read-only type
const plan = { heading: "north" } as const;
plan.heading; // type: "north"
move(plan.heading); // = "Going north"
```

### What About `enum`?

TypeScript has an `enum` keyword for naming a set of constants, and you'll meet it in existing code.
However, an enum creates a real object at runtime, so it isn't something that can simply be stripped
away.

```ts
// enum Colour { Red, Green } // error: This syntax is not allowed when 'erasableSyntaxOnly' is enabled
```

A union of literal types, as above, does most of the same job. If you also want the values available at
runtime, see [Building Types from Types](#building-types-from-types).

### Discriminated Unions

Give each member of a union a property with a different literal value, and TypeScript can use it to
tell them apart. This is a very useful way to model things that come in distinct varieties.

```ts
type Shape =
    | { kind: "circle"; radius: number }
    | { kind: "square"; side: number };

function area(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            return Math.PI * shape.radius ** 2;
        case "square":
            return shape.side ** 2;
        default: {
            // never is the type with no values. If every case has been dealt
            // with, nothing can arrive here
            const unreachable: never = shape;
            return unreachable;
        }
    }
}

area({ kind: "square", side: 3 }); // = 9
```

If someone later adds a triangle to `Shape` and forgets `area`, the assignment to `never` becomes an
error, pointing straight at the omission.

### Errors are `unknown`

JavaScript lets you `throw` anything, so what you `catch` is `unknown`.

```ts
function lengthOf(json: string): number | string {
    try {
        return JSON.stringify(JSON.parse(json)).length;
    } catch (error) {
        // error.message; // error: 'error' is of type 'unknown'
        if (error instanceof Error) {
            return error.name;
        }
        throw error;
    }
}

lengthOf("oops"); // = "SyntaxError"
```

### Type Guards

When a check is complicated, or used often, put it in a function whose return type is a *type
predicate*.

```ts
type Fish = { swim: () => string };

function isFish(thing: unknown): thing is Fish {
    return (
        typeof thing === "object" &&
        thing !== null &&
        "swim" in thing &&
        typeof thing.swim === "function"
    );
}

const catchOfTheDay: unknown = { swim: () => "splash" };
if (isFish(catchOfTheDay)) {
    catchOfTheDay.swim(); // = "splash"
}
```

TypeScript believes what a predicate claims, so make sure the function really does check it.

## Generics

Generics let you write code that works with many types, while keeping track of which one is in use.
A *type parameter*, in angle brackets, stands for a type to be supplied later.

```ts
// Whatever goes in, the same type comes out
function first<T>(items: T[]): T | undefined {
    return items[0];
}

// T is usually inferred from the arguments
const n = first([1, 2, 3]); // type: number | undefined
const s = first(["a"]); // type: string | undefined

// ...but you can give it explicitly
const empty = first<boolean>([]); // type: boolean | undefined

// extends constrains what T may be
function longest<T extends { length: number }>(a: T, b: T): T {
    return a.length >= b.length ? a : b;
}
longest("ab", "abc"); // = "abc"
longest([1, 2], [3]).length; // = 2
// longest(1, 2); // error: Argument of type 'number' is not assignable to parameter of type '{ length: number; }'

// Types can take parameters too, and they can have defaults
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

function parseAge(text: string): Result<number, string> {
    const age = Number(text);
    return Number.isInteger(age)
        ? { ok: true, value: age }
        : { ok: false, error: `not an age: ${text}` };
}

const result = parseAge("41");
// result.value; // error: Property 'value' does not exist
if (result.ok) {
    result.value; // = 41
}
```

You've been using generics already: `Array<T>`, `Map<K, V>`, `Set<T>` and `Promise<T>`.

```ts
const ages = new Map<string, number>();
ages.set("Andy", 30);
// ages.set("James", "25"); // error: Argument of type 'string' is not assignable to parameter of type 'number'

// An async function always returns a promise, and its type says of what
const wait = <T>(ms: number, value: T) =>
    new Promise<T>((resolve) => setTimeout(() => resolve(value), ms));

async function answer(): Promise<number> {
    const a = await wait(10, 40); // type: number
    const b = await wait(10, "2"); // type: string
    return a + Number(b);
}

(await answer()); // = 42
```

## Classes

TypeScript classes are [JavaScript classes](https://github.com/glowkeeper/javascript-overview#prototypes-and-classes)
with types added.

```ts
interface Describable {
    describe(): string;
}

// implements asks TypeScript to check that a class fits an interface
class Account implements Describable {
    // Fields are declared with their types
    readonly owner: string;
    #balance = 0; // private, in JavaScript itself
    protected history: number[] = []; // visible here and in subclasses
    private notes = ""; // private, but only as far as the type checker goes

    constructor(owner: string) {
        this.owner = owner;
    }

    deposit(amount: number): void {
        this.#balance += amount;
        this.history.push(amount);
    }

    get balance(): number {
        return this.#balance;
    }

    describe(): string {
        return `${this.owner}: ${this.balance}`;
    }
}

const account = new Account("Ada");
account.deposit(5);
account.describe(); // = "Ada: 5"
// account.history; // error: Property 'history' is protected
// account.notes; // error: Property 'notes' is private
// account.owner = "Bob"; // error: Cannot assign to 'owner' because it is a read-only property
```

Since `private` and `protected` vanish along with the other types, use `#` when something really must
be hidden. Members are public unless you say otherwise.

```ts
// An abstract class can't be instantiated, only extended
abstract class Instrument {
    abstract sound(): string;

    play(): string {
        return `${this.sound()}!`;
    }
}

class Drum extends Instrument {
    // override says that we mean to replace something in the parent
    override sound(): string {
        return "Boom";
    }
}

new Drum().play(); // = "Boom!"
// new Instrument(); // error: Cannot create an instance of an abstract class

// A class name is also the name of a type
const kit: Instrument[] = [new Drum()];
```

You may see a shorthand in which constructor parameters declare fields. Like `enum`, it generates code,
so `erasableSyntaxOnly` rejects it.

```ts
// class Point { constructor(public x: number) {} } // error: This syntax is not allowed when 'erasableSyntaxOnly' is enabled
```

## Building Types from Types

Types can be computed from other types, so that you only need to say things once.

```ts
interface User {
    id: number;
    name: string;
    email: string;
}

// keyof gives a union of a type's property names
type UserKey = keyof User; // "id" | "name" | "email"

// Square brackets look up the type of a property
type UserName = User["name"]; // string

// Together with generics, this types a function that fetches any property
function get<T, K extends keyof T>(object: T, key: K): T[K] {
    return object[key];
}
const ada: User = { id: 1, name: "Ada", email: "ada@example.com" };
const id = get(ada, "id"); // type: number
// get(ada, "age"); // error: Argument of type '"age"' is not assignable to parameter of type 'keyof User'
```

In a type, `typeof` gets the type of a value. (This is different from JavaScript's `typeof`, which runs
and gives you a string.)

```ts
const defaults = { theme: "dark", fontSize: 14 };
type Settings = typeof defaults; // { theme: string; fontSize: number }

// This gives an alternative to enum: write the values once, and derive the type
const colours = ["red", "green", "blue"] as const;
type Colour = (typeof colours)[number]; // "red" | "green" | "blue"

const isColour = (s: string): s is Colour =>
    (colours as readonly string[]).includes(s);
isColour("green"); // = true
isColour("mauve"); // = false
```

TypeScript provides many *utility types* for common transformations.

```ts
interface Task {
    id: number;
    title: string;
    done: boolean;
}

// Partial makes every property optional, which is handy for updates
function update(task: Task, changes: Partial<Task>): Task {
    return { ...task, ...changes };
}
update({ id: 1, title: "Read", done: false }, { done: true }).done; // = true

// Pick keeps some properties; Omit drops them
type Summary = Pick<Task, "id" | "title">;
type Draft = Omit<Task, "id">;
const draft: Draft = { title: "Write", done: false };

// Readonly forbids reassignment (of the top level only)
const frozen: Readonly<Task> = { id: 2, title: "Rest", done: true };
// frozen.done = false; // error: Cannot assign to 'done' because it is a read-only property

// Record builds an object type from keys and a value type
const counts: Record<"open" | "closed", number> = { open: 1, closed: 0 };

// Others work on unions and functions
type NotNorth = Exclude<"north" | "south" | "east", "north">;
const way: NotNorth = "south";
const makeTask = () => ({ id: 3, title: "Cook", done: false });
type Made = ReturnType<typeof makeTask>;
```

You can write your own. *Mapped types* build one property for each key, and *conditional types* choose
between types.

```ts
// A mapped type
type Flags<T> = { [K in keyof T]: boolean };
const seen: Flags<{ a: string; b: number }> = { a: true, b: false };

// A conditional type. infer names a part of the type being matched
type ElementOf<T> = T extends (infer E)[] ? E : T;
const element: ElementOf<string[]> = "x";
// const wrong: ElementOf<string[]> = ["x"]; // error: Type 'string[]' is not assignable to type 'string'

// A template literal type builds strings
type Size = "small" | "large";
type ClassName = `button-${Size}`;
const className: ClassName = "button-large";
// const bad: ClassName = "button-medium"; // error: Type '"button-medium"' is not assignable
```

These can become very clever, and very hard to read. Reach for the simple ones first.

## Data from Outside

Remember that types are gone when your code runs. Anything arriving from outside, such as a network
reply, a file, a form or `JSON.parse`, could be anything at all. An annotation doesn't change that.

```ts
interface Pet {
    name: string;
    legs: number;
}

// JSON.parse returns any, so TypeScript accepts whatever you say it is
const pet: Pet = JSON.parse('{"name": "Polly", "legs": "two"}');
pet.legs; // type: number
pet.legs; // = "two"
```

The type says `number`, and the value is a string. The error will surface later, somewhere else.

The answer is to treat incoming data as `unknown`, and to check it at the boundary. You can write the
checks yourself.

```ts
interface Pet {
    name: string;
    legs: number;
}

function toPet(data: unknown): Pet {
    if (
        typeof data === "object" &&
        data !== null &&
        "name" in data &&
        typeof data.name === "string" &&
        "legs" in data &&
        typeof data.legs === "number"
    ) {
        return { name: data.name, legs: data.legs };
    }
    throw new TypeError("Not a pet");
}

toPet(JSON.parse('{"name": "Polly", "legs": 2}')).legs; // = 2
```

That soon gets tedious, so many projects use a validation library, such as [Zod](https://zod.dev/)
(`npm install zod`). You describe the data once, and get both the runtime check and the type.

```ts
import * as z from "zod";

const PetSchema = z.object({
    name: z.string(),
    legs: z.number(),
});

// Derive the type from the schema, so that the two can't drift apart
type Pet = z.infer<typeof PetSchema>;

const good: Pet = PetSchema.parse({ name: "Polly", legs: 2 }); // throws if wrong
good.legs; // = 2

// safeParse reports failure instead of throwing
const outcome = PetSchema.safeParse({ name: "Polly", legs: "two" });
outcome.success; // = false
```

## Modules and Third-Party Types

Modules work as they do in [JavaScript](https://github.com/glowkeeper/javascript-overview#modules).
You can export types as well as values.

```ts
// shapes.ts
export interface Square {
    side: number;
}

export function area(square: Square): number {
    return square.side ** 2;
}
```

```ts
// main.ts
import { area } from "./shapes.ts";
import type { Square } from "./shapes.ts";

const tile: Square = { side: 2 };
area(tile); // = 4
```

`import type` marks an import that exists only for the checker, and so can be stripped away entirely.
With our settings it's required for types.

Note the `.ts` extension, which Node needs. If you compile to JavaScript instead of running TypeScript
directly, the `rewriteRelativeImportExtensions` setting turns those into `.js` in the output.

### Declaration Files

What about libraries written in JavaScript? A *declaration file*, ending `.d.ts`, describes the types
of some code without containing any of it. Suppose we have this:

```js
// legacy.js
export function slugify(text) {
    return text.toLowerCase().replaceAll(" ", "-");
}
```

A file alongside it can say what it provides:

```ts
// legacy.d.ts
export function slugify(text: string): string;
```

And TypeScript code can then use it safely:

```ts
// uses-legacy.ts
import { slugify } from "./legacy.js";

slugify("Hello World"); // = "hello-world"
// slugify(42); // error: Argument of type 'number' is not assignable to parameter of type 'string'
```

TypeScript takes a declaration file at its word. If it's wrong, the checker will be too.

For packages from npm, you usually needn't write any of this:

- Many packages include their own declarations. Zod does.
- For many others, the community publishes them in
  [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped), as packages named `@types/...`.
  We installed `@types/node` at the start. Add them with `npm install --save-dev`.
- Failing both, you can write your own.

With our settings, global declarations such as Node's must be listed under `types` in `tsconfig.json`.

## Where to Go Next

- [The TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) is the official guide
- [The TSConfig Reference](https://www.typescriptlang.org/tsconfig/) explains every compiler setting
- [The TypeScript Playground](https://www.typescriptlang.org/play/) lets you experiment in the browser
- [Node.js: TypeScript](https://nodejs.org/api/typescript.html) sets out what Node can and can't run
- [Total TypeScript](https://www.totaltypescript.com/) has tutorials and exercises
- [Type Challenges](https://github.com/type-challenges/type-challenges) will stretch your type-level programming
- [An Overview of React](https://github.com/glowkeeper/react-overview#adding-typescript) ends with a section on
  using the two together, and [React: Using TypeScript](https://react.dev/learn/typescript) goes further

## Licence

© 2026 Steve Huckle. This overview is licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). You're welcome to share and adapt it, provided you give credit. The full text is in
[LICENSE](LICENSE).

[An Overview of JavaScript](https://github.com/glowkeeper/javascript-overview), linked above, is a
separate work with its own licence.
