# JavaScript Engineering Standard

An opinionated standard for writing JavaScript, for humans and AI coding agents. It is framework-agnostic. Language behaviour follows the [ECMAScript specification](https://tc39.es/ecma262/) and [MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference). Runtime support follows [MDN Baseline](https://developer.mozilla.org/en-US/docs/Glossary/Baseline/Compatibility) and your project's declared targets.

**How to read this guide**
- The guide prefers native language features to dependencies, as long as the target runtimes support them.
- Examples are illustrative snippets, not one executable program. Identifiers such as `users`, `assets` and `fetchUsers()` are placeholders.
- The final section, [Agent engineering policy](#agent-engineering-policy-must--could--may), is normative. Agents must read it.

---

## 1. ECMAScript Standards and Runtime Compatibility

### Standards versus proposals versus host APIs

| Category | What it is | Examples | Where to check |
|---|---|---|---|
| **ECMAScript (ratified)** | Defined by an ECMA-262 edition | `Array.prototype.toSorted`, `Object.groupBy`, `Promise.try` | [ECMA-262](https://tc39.es/ecma262/) |
| **Finished proposal (Stage 4)** | Approved, scheduled for the next edition | Temporal, `using` declarations | [TC39 finished proposals](https://github.com/tc39/proposals/blob/main/finished-proposals.md) |
| **Proposal (Stage 0–3)** | Not standard. It may change or be withdrawn | Decorators, pipeline operator | [TC39 proposals](https://github.com/tc39/proposals) |
| **Host API** | Provided by the runtime, not the language | `fetch`, `localStorage`, DOM, `AbortController`, `structuredClone`, `setTimeout` | MDN, [WHATWG](https://spec.whatwg.org/), runtime docs |

A feature appearing on MDN or in a spec does **not** mean every target runtime supports it. Check both.

### Declare targets explicitly

Each project must state its supported runtimes in one place:

```jsonc
// package.json
{
  "type": "module",
  "engines": { "node": ">=22" },
  "browserslist": ["baseline widely available"]
}
```

- **Node.js:** target Active or Maintenance LTS releases only.
- **Browsers:** default to Baseline *Widely available* (supported for 30+ months across the core browsers). Use features that are Baseline *Newly available* only when the project accepts that support level, or when a fallback exists.
- **Other runtimes** (Deno, Bun, Cloudflare Workers, React Native/Hermes): check that runtime's compatibility tables. Do not assume parity with V8 or Node.

### Feature detection, transpilation and polyfills

```javascript
// Detect a capability, not a browser or version
if (typeof Object.groupBy === 'function') {
  grouped = Object.groupBy(assets, asset => asset.type);
} else {
  grouped = groupByFallback(assets, asset => asset.type);
}
```

- **Syntax** (for example `using` or class fields) cannot be polyfilled. It needs transpilation, or it must wait for native support.
- **APIs** (for example `Set.prototype.union`) can be polyfilled. Use a standards-tracking polyfill such as `core-js`, and only for features the targets actually lack.
- Never ship polyfills for features every target already supports.

### ECMAScript release audit

Each feature's edition below is taken from the "Expected Publication Year" column of the TC39 finished-proposals list. The latest ratified edition is **ES2026**. Features listed under 2027 are finished but not yet in a ratified edition.

| Edition | Features covered in this guide |
|---|---|
| **ES2021** | `Promise.any`, `AggregateError`, `String.prototype.replaceAll`, logical assignment (`&&=` `\|\|=` `??=`), numeric separators, `WeakRef`/`FinalizationRegistry` |
| **ES2022** | Top-level `await`, class fields and private methods, static blocks, `#x in obj`, `Object.hasOwn`, `.at()`, error `cause`, RegExp `/d` indices |
| **ES2023** | `findLast`/`findLastIndex`, `toSorted`/`toReversed`/`toSpliced`/`with`, symbols as WeakMap keys, hashbang |
| **ES2024** | `Object.groupBy`/`Map.groupBy`, `Promise.withResolvers`, resizable `ArrayBuffer`, `ArrayBuffer.prototype.transfer`, RegExp `/v`, `String.prototype.isWellFormed` |
| **ES2025** | Iterator helpers, `Set` methods (`union`, `intersection`, `difference`…), import attributes and JSON modules, `RegExp.escape`, `Float16Array`/`Math.f16round`, `Promise.try`, RegExp modifiers, duplicate named groups |
| **ES2026** | `Array.fromAsync`, `Error.isError`, `Math.sumPrecise`, `Uint8Array` Base64/hex, `Iterator.concat`, Map/WeakMap upsert (`getOrInsert`, `getOrInsertComputed`), `JSON.parse` source text access |
| **ES2027 (finished, pending ratification)** | Explicit resource management (`using`, `await using`), Temporal, joint iteration (`Iterator.zip`), iterator chunking |

Edition membership and runtime support are separate questions. An ES2026 feature may be missing from a runtime you target. ES2027 features already ship in some engines.

---

## 2. Variables, Types and Equality

```javascript
const MAX_RETRIES = 3;       // const by default
let attempt = 0;             // let only when reassigned
// var: never. It is function-scoped and hoisted, which causes bugs.
```

`const` prevents **reassignment, not mutation**. `const list = []; list.push(1)` is legal.

### Equality and coercion

```javascript
0 === '0';          // false: always use strict equality
0 == '0';           // true: loose equality coerces (avoid)
NaN === NaN;        // false
Number.isNaN(NaN);  // true
Object.is(-0, 0);   // false: SameValue, rarely needed

// The one accepted loose comparison, if the team allows it explicitly:
value == null;      // true for null OR undefined
```

### Type checks

```javascript
typeof 'a';               // 'string'
typeof 1n;                // 'bigint'
typeof Symbol('id');      // 'symbol'
typeof null;              // 'object' (historical bug, so check null explicitly)
Array.isArray([]);        // true. Prefer this to instanceof Array (works across realms)
error instanceof TypeError;
Error.isError(error);     // ES2026: works across realms; verify support
```

### BigInt and Symbol

```javascript
const big = 9_007_199_254_740_993n;    // exact integers beyond Number.MAX_SAFE_INTEGER
big + 1n;                              // OK
// big + 1;                            // TypeError: cannot mix BigInt and Number

const kId = Symbol('id');              // unique key; never collides with string keys
const entity = { [kId]: 42 };
```

### Logical assignment, nullish coalescing and optional chaining

```javascript
const displayCount = count ?? 10;   // fallback only for null/undefined (keeps 0, '', false)
const name = user.name || 'Guest';  // fallback for ANY falsy value; use only when that is intended

options.timeout ??= 5_000;          // assign only if null/undefined
cache.hits ||= 0;                   // assign if falsy
session.user &&= normalize(session.user); // assign only if truthy

const city = user?.address?.city;   // undefined instead of TypeError
const first = items?.[0];
const label = user?.getName?.();
```

Optional chaining is for values that may **legitimately** be absent. Do not use it to hide bugs where a value must exist.

---

## 3. Functions, Scope and Closures

### Lexical scope and closures

```javascript
function createCounter() {
  let count = 0;                   // private to the closure
  return {
    increment: () => ++count,
    current: () => count,
  };
}
const counter = createCounter();
counter.increment(); // 1
```

### Parameters

```javascript
function createItem(name, { priority = 'normal', tags = [] } = {}) { /* ... */ }
function log(level, ...messages) { console[level](...messages); }
```

Use an options object once a function needs more than about three parameters, or any boolean flags.

### Arrow versus traditional functions

Arrow functions have **lexical `this`**: they take `this`, `arguments` and `super` from the enclosing scope. They cannot be used with `new`.

```javascript
class Poller {
  #intervalId;
  start() {
    // Arrow: `this` is the Poller instance
    this.#intervalId = setInterval(() => this.poll(), 1_000);
  }
  poll() { /* ... */ }
}

// Traditional function: use when you need dynamic `this`
button.addEventListener('click', function () {
  this.classList.toggle('active');   // `this` is the element
});
```

| Use an arrow function | Use a traditional function |
|---|---|
| Callbacks, array methods, closures needing outer `this` | Object/class methods that rely on dynamic `this` |
| Short single-expression helpers | Constructors (or use `class`) |
| | Generators (`function*`) |
| | Top-level named functions that benefit from hoisting and stack-trace names |

### Single purpose, meaningful names, guard clauses

```javascript
function processUser(user) {
  if (!user) throw new TypeError('user is required');
  if (!user.id) throw new TypeError('user.id is required');

  return { ...user, processedAt: Date.now() };
}
```

- Name functions as verbs (`fetchUser`, `isActive`, `toDto`) and values as nouns.
- Handle invalid cases first and return early to reduce nesting.
- Replace magic numbers with named constants.
- Prefer a ternary for a simple assignment. Avoid nested ternaries.

---

## 4. Objects and Immutability

### Spread creates **shallow** copies

```javascript
const original = { name: 'Alice', address: { city: 'Paris' } };
const copy = { ...original };
copy.address.city = 'Rome';
original.address.city;        // 'Rome': nested objects are shared
```

Update nested data immutably by copying each level you change:

```javascript
const updated = {
  ...user,
  address: { ...user.address, city: 'Rome' },
};
```

Merge with defaults (later keys win):

```javascript
const settings = { ...defaults, ...userPrefs };
```

### Deep copies: `structuredClone` (host API)

```javascript
const snapshot = structuredClone(state);   // browsers, Node 17+, Deno, Bun
```

`structuredClone` handles `Map`, `Set`, `Date`, cycles and typed arrays. It throws on functions and DOM nodes, and it drops class prototypes. It is a host API (HTML spec), not ECMAScript.

### Inspecting objects

```javascript
Object.hasOwn(user, 'email');       // ES2022: prefer to hasOwnProperty / `in`
Object.keys(user);                  // ['name', 'age']
Object.values(user);                // ['Alice', 30]
Object.entries(user);               // [['name', 'Alice'], ['age', 30]]
Object.fromEntries(
  Object.entries(prices).map(([k, v]) => [k, v * 1.2])
);
```

### Destructuring

```javascript
const { name, age } = user;
const { name: userName } = user;                 // rename
const { role = 'user' } = user;                  // default
const { profile: { avatar } = {} } = user;       // nested, with a safe default
const { password, ...publicUser } = user;        // omit a key

const [first, , third] = colors;
const [primary, ...others] = colors;
[x, y] = [y, x];                                 // swap
```

### Intentional mutation

Mutation is acceptable when it stays **local and deliberate**: building a result inside a function, hot loops where profiling shows that allocation matters, or APIs that are mutable by design (`Map`, DOM). Do not mutate arguments, shared state or values received from callers. Use `Object.freeze` for constants you want to protect. It is shallow.

---

## 5. Arrays and Collections

### Transform, select, find

```javascript
const names = users.map(user => user.name);
const active = users.filter(user => user.active);
const bob = users.find(user => user.id === 2);          // or undefined
const lastError = logs.findLast(log => log.level === 'error');  // ES2023
const total = items.reduce((sum, item) => sum + item.price, 0);
numbers.includes(2);
items.at(-1);                                           // last element (ES2022)
```

### Prefer non-mutating methods (ES2023)

`sort`, `reverse`, `splice` and index assignment **mutate in place**. Their copying counterparts return new arrays:

```javascript
const sorted   = users.toSorted((a, b) => a.name.localeCompare(b.name));
const reversed = items.toReversed();
const without  = items.toSpliced(index, 1);
const replaced = items.with(index, newItem);
const combined = [...listA, ...listB];
```

Always give `sort`/`toSorted` a comparator for numbers. The default compares as strings, so `[10, 9].toSorted()` returns `[10, 9]`.

### Grouping (ES2024)

```javascript
const byType = Object.groupBy(assets, asset => asset.type);  // null-prototype object
const byOwner = Map.groupBy(assets, asset => asset.owner);    // Map: any key type
```

### Choosing a collection

| Need | Use |
|---|---|
| Ordered list, index access | `Array` |
| Key → value lookup with non-string keys, frequent add/remove, size | `Map` |
| Unique values, membership checks | `Set` |
| Metadata keyed by objects without preventing GC | `WeakMap` / `WeakSet` |
| Fixed-shape record | Plain object |

```javascript
const assetsById = new Map(assets.map(asset => [asset.id, asset]));
assetsById.get(id);
```

### Set operations (ES2025)

```javascript
const added    = current.difference(previous);
const removed  = previous.difference(current);
const retained = current.intersection(previous);
const all      = current.union(previous);
current.isSubsetOf(allowed);
```

### Map upsert (ES2026, verify support)

```javascript
// Before
if (!counts.has(key)) counts.set(key, 0);
counts.set(key, counts.get(key) + 1);

// With upsert
counts.set(key, counts.getOrInsert(key, 0) + 1);
listeners.getOrInsertComputed(event, () => new Set()).add(handler);
```

### Loops versus array methods

Use array methods when you are transforming data. Use `for...of` when you need `break`, `continue`, `await` per item, early `return`, or several accumulators. Never use `forEach` with `async` callbacks, because it does not await them.

```javascript
for (const user of users) {
  if (user.banned) continue;
  if (await isOverQuota(user)) return user;
}
```

---

## 6. Modules and Project Organization

### Use ECMAScript Modules (ESM)

Use ESM (`import`/`export`) for all new code. Set `"type": "module"` in `package.json`, or use `.mjs`. Use CommonJS only when a documented runtime or tool constraint requires it.

**ESM is automatically strict mode.** Do not add `'use strict'`, and never try to disable strict mode in production. Strict mode turns silent errors into thrown errors and is required by modern tooling.

### Directory layout

Organize by **domain**, not by technical type:

```
src/
├── assets/
│   ├── index.js            # public entry point: deliberate re-exports only
│   ├── asset-service.js    # default export: the primary interface
│   ├── asset-validation.js # named exports: related utilities
│   └── asset-validation.test.js
├── users/
│   ├── index.js
│   └── user-service.js
└── shared/
    └── http-client.js
```

- **One cohesive purpose per module.** Split a file when it has two reasons to change.
- **File names match the primary export** where there is one (`asset-service.js` → `AssetService`). Use one casing convention consistently (kebab-case shown).
- **`index.js` is a deliberate public API.** Re-export only what other domains may use. Do not create an `index.js` in every folder automatically.
- Import across domains **only through `index.js`**. Never reach into another domain's internals.

### Export conventions

```javascript
// asset-validation.js: related utilities, so use named exports
export function isValidAsset(asset) { /* ... */ }
export function normalizeAsset(asset) { /* ... */ }

// asset-service.js: one primary interface, so a default export is acceptable
export default class AssetService { /* ... */ }

// assets/index.js: the public surface
export { default as AssetService } from './asset-service.js';
export { isValidAsset } from './asset-validation.js';
```

- Named exports are the default choice. They work with refactoring tools and tree-shaking.
- Use a default export only when a module has **one** primary interface.
- Do **not** wrap functions in an object just to group them (`export default { a, b }`). It defeats tree-shaking. Consumers can use `import * as validation from './asset-validation.js'` when they want a namespace.

### Imports

```javascript
import { add, subtract } from './math.js';          // named
import * as math from './math.js';                  // namespace
import AssetService from './asset-service.js';      // default
import { add as sum } from './math.js';             // rename

// JSON modules with import attributes (ES2025)
import config from './config.json' with { type: 'json' };

// Dynamic import: lazy-load code paths
const { renderScene } = await import('./renderer.js');
```

Include file extensions in relative imports. Native ESM in browsers and Node requires them.

### Top-level await (ES2022)

`await` is valid inside `async` functions **and at the top level of modules**:

```javascript
// config-loader.js (an ES module)
const response = await fetch('/config');
export const config = await response.json();
```

Top-level await blocks every importer until it settles, so use it for startup configuration, not slow or optional work. In classic (non-module) scripts, wrap the code in an async IIFE: `(async () => { await init(); })();`.

### Dependency boundaries and circular dependencies

- Dependencies flow one way: `features → domain → shared`. `shared` never imports from a feature.
- Circular imports produce `undefined` bindings or TDZ `ReferenceError`s at load time. Fix them by extracting the shared piece into a third module. Do not reorder imports to hide the cycle.
- Detect cycles in CI (`eslint-plugin-import`'s `import/no-cycle`, or `madge --circular`).

---

## 7. Asynchronous Programming and Concurrency

Promises are the underlying abstraction. `async`/`await` is syntax over them: an `async` function always returns a promise.

### Sequential operations: async/await

```javascript
async function loadDashboard(userId) {
  const user = await fetchUser(userId);
  const team = await fetchTeam(user.teamId);   // depends on user
  return { user, team };
}
```

### Independent operations: run concurrently

```javascript
const [users, assets] = await Promise.all([fetchUsers(), fetchAssets()]);
```

| Combinator | Settles when | Use for |
|---|---|---|
| `Promise.all` | All fulfil, or the first rejects | All results required |
| `Promise.allSettled` | All settle | Partial success is acceptable |
| `Promise.any` (ES2021) | First fulfils, or all reject (`AggregateError`) | Redundant sources and mirrors |
| `Promise.race` | First settles | Timeouts (prefer `AbortSignal.timeout`) |

```javascript
const results = await Promise.allSettled(ids.map(fetchItem));
const loaded = results.filter(r => r.status === 'fulfilled').map(r => r.value);
const failed = results.filter(r => r.status === 'rejected').map(r => r.reason);
```

### `Promise.withResolvers` (ES2024) and `Promise.try` (ES2025)

```javascript
// Expose resolve/reject without nesting inside the executor
const { promise, resolve, reject } = Promise.withResolvers();
socket.once('ready', resolve);
socket.once('error', reject);
await promise;

// Run a callback that may be sync or async, and may throw, as a promise
const result = await Promise.try(() => plugin.run(input));
```

### Bounded concurrency

`Promise.all` on 10,000 requests starts all of them at once. Cap concurrency instead:

```javascript
async function mapWithLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const index = next++;
      results[index] = await fn(items[index], index);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}

const thumbnails = await mapWithLimit(images, 4, createThumbnail);
```

### Cancellation with `AbortSignal` (host API)

```javascript
const controller = new AbortController();
const response = await fetch(url, {
  signal: AbortSignal.any([controller.signal, AbortSignal.timeout(5_000)]),
});
// elsewhere: controller.abort();
```

Pass a `signal` through any long-running async function you write, and check `signal.throwIfAborted()` between steps.

### Async iteration

```javascript
for await (const chunk of response.body) { process(chunk); }

async function* paginate(url) {
  while (url) {
    const page = await (await fetch(url)).json();
    yield* page.items;
    url = page.next;
  }
}
const allItems = await Array.fromAsync(paginate('/api/items')); // ES2026
```

---

## 8. Error Handling and Resource Management

### Throw `Error` objects, preserve causes

```javascript
try {
  await saveAsset(asset);
} catch (error) {
  throw new Error('Failed to save asset', { cause: error });   // ES2022
}
```

Never throw strings or plain objects, because they have no stack trace.

### Custom errors

```javascript
export class NotFoundError extends Error {
  name = 'NotFoundError';
  constructor(resource, id, options) {
    super(`${resource} ${id} not found`, options);
    this.resource = resource;
    this.id = id;
  }
}

if (error instanceof NotFoundError) { /* 404 */ }
```

### Multiple failures

```javascript
const failures = results.filter(r => r.status === 'rejected').map(r => r.reason);
if (failures.length) throw new AggregateError(failures, 'Some uploads failed');
```

### Error boundaries

Catch errors **where you can do something useful**: retry, fall back, translate them for the user, or add context. Otherwise let them propagate. Do not catch, log and swallow:

```javascript
// ❌ Swallowed: the caller thinks the save worked
try { await save(); } catch (e) { console.error(e); }

// ✅ Handled at a boundary that can respond
async function handleSaveClick() {
  try {
    await save();
    showToast('Saved');
  } catch (error) {
    reportError(error);
    showToast('Save failed, please retry');
  }
}
```

Use `Error.isError(value)` (ES2026) when the code receives values across realms, for example from iframes, workers or `vm`. Check runtime support first and fall back to `instanceof Error`.

### Cleanup: `finally`

```javascript
const connection = await pool.connect();
try {
  return await connection.query(sql);
} finally {
  connection.release();          // runs on success, throw or return
}
```

### Explicit resource management: `using` (finished proposal, ES2027; verify support)

```javascript
{
  await using connection = await pool.connect();   // [Symbol.asyncDispose] runs at block exit
  using lock = mutex.acquire();                     // [Symbol.dispose]
  return await connection.query(sql);
}
```

Implement `[Symbol.dispose]()` or `[Symbol.asyncDispose]()` on resource types you own. `using` is **syntax**, so it needs native support or transpilation. Until all targets support it, use `try`/`finally`.

---

## 9. Classes and Composition

```javascript
export class Inventory {
  static MAX_ITEMS = 500;          // static field
  #items = new Map();              // private field, truly inaccessible outside

  static fromJSON(json) {          // static factory
    const inventory = new Inventory();
    for (const item of json.items) inventory.add(item);
    return inventory;
  }

  add(item) {
    if (this.#items.size >= Inventory.MAX_ITEMS) throw new RangeError('Inventory full');
    this.#items.set(item.id, item);
  }

  get size() { return this.#items.size; }

  static isInventory(value) { return #items in value; }  // ergonomic brand check
}
```

- Use a class when you have **state together with behaviour** and multiple instances. Use plain functions and modules for stateless logic.
- Use `#private` fields for encapsulation, not `_underscore` conventions.
- **Prefer composition to inheritance.** Inherit only for a true "is-a" relationship that is at most one level deep, such as extending `Error` or `HTMLElement`.

```javascript
// Composition: pass collaborators in
class AssetService {
  #http;
  #cache;
  constructor({ http, cache }) { this.#http = http; this.#cache = cache; }
}
```

---

## 10. Iterators and Generators

Any object implementing `[Symbol.iterator]()` works with `for...of`, spread and destructuring.

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) yield i;
}
[...range(0, 5)];   // [0, 1, 2, 3, 4]
```

### Iterator helpers (ES2025): lazy pipelines

```javascript
const activeAssetIds = Iterator.from(assets)
  .filter(asset => asset.active)
  .map(asset => asset.id)
  .take(10)
  .toArray();
```

Unlike chained array methods, the helpers are **lazy**. They process one item at a time and stop early, without creating intermediate arrays. Use them for large or infinite sequences and generators. For small arrays, ordinary array methods are equally fine.

### Sequencing (ES2026) and joint iteration (ES2027, verify support)

```javascript
const everything = Iterator.concat(localItems, remoteItems);   // ES2026
for (const [name, score] of Iterator.zip([names, scores])) { /* ... */ }  // ES2027
```

---

## 11. Dates, Time and Internationalization

### `Date`: legacy, use carefully

```javascript
const now = new Date();
now.toISOString();                         // '2026-12-12T18:00:00.000Z': use for storage and transport
new Date('2026-12-12');                    // parsed as UTC midnight
new Date('2026-12-12T00:00');              // parsed as LOCAL midnight: a common bug source
```

`Date` is mutable, has 0-indexed months and has no time zone support beyond local time and UTC. Store and transmit timestamps as **ISO 8601 UTC** strings or epoch milliseconds.

### Temporal (finished, ES2027; verify support)

```javascript
const meeting = Temporal.ZonedDateTime.from('2026-12-12T09:00[America/New_York]');
const inTokyo = meeting.withTimeZone('Asia/Tokyo');
const nextWeek = Temporal.Now.plainDateISO().add({ days: 7 });
```

Prefer Temporal for calendar arithmetic and time zones once targets support it, or use its polyfill if the project permits. Until then, use `Date` for instants plus `Intl` for display.

### `Intl` formatting

```javascript
new Intl.DateTimeFormat('en-GB', { dateStyle: 'medium', timeZone: 'Europe/London' }).format(date);
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(1234.5); // '$1,234.50'
new Intl.NumberFormat('de-DE').format(1234567.891);                                     // '1.234.567,891'
new Intl.RelativeTimeFormat('en', { numeric: 'auto' }).format(-1, 'day');               // 'yesterday'
new Intl.ListFormat('en', { type: 'conjunction' }).format(['a', 'b', 'c']);             // 'a, b, and c'
```

Never hand-build date or currency strings for display. Represent money as integer minor units (cents) or `BigInt`, never as floating-point arithmetic. `Math.sumPrecise` (ES2026) avoids accumulated float error when you sum measurements.

---

## 12. Binary Data and Typed Arrays

```javascript
const buffer = new ArrayBuffer(16);
const view = new DataView(buffer);
view.setUint32(0, 0xdeadbeef, /* littleEndian */ true);

const vertices = new Float32Array([0, 1, 0,  -1, -1, 0,  1, -1, 0]);  // WebGPU/WebGL vertex data
const halfs = new Float16Array(vertices);   // ES2025: half the memory for GPU buffers
```

- Use **typed arrays** for homogeneous numeric data (vertices, pixels, audio samples), and `DataView` for mixed-type or endian-specific binary formats.
- **Resizable buffers** (ES2024): `new ArrayBuffer(0, { maxByteLength: 1 << 20 })` with `.resize()` avoids copying when the size grows. Typed arrays created without an explicit length track the size automatically.
- **Base64/hex** (ES2026, verify support): `bytes.toBase64()`, `Uint8Array.fromBase64(str)`, `bytes.toHex()`. Prefer these to `btoa`/`atob`, which only handle Latin-1 strings.
- **WebGPU/3D:** write vertex and uniform data into typed arrays that match the shader layout, respect 16-byte uniform alignment, and reuse buffers across frames instead of allocating new ones.

### Shared memory and `Atomics` (specialized)

`SharedArrayBuffer` lets workers share memory. Browsers require cross-origin isolation (`COOP: same-origin` and `COEP: require-corp` headers). Every access to shared data must go through `Atomics` (`Atomics.add`, `Atomics.wait`/`notify`) to avoid data races. Use this only for measured performance needs such as physics, audio or large simulations. Prefer `postMessage` with transferable buffers otherwise.

---

## 13. Security and Memory Management

### Authentication tokens: do not store them in Web Storage

`localStorage` and `sessionStorage` are readable by **any** script on the page, so a single XSS vulnerability exfiltrates every token stored there.

- **Preferred:** a server-set session cookie with the `HttpOnly`, `Secure` and `SameSite=Lax` (or `Strict`) attributes. JavaScript never sees the token. Add CSRF protection for state-changing requests if `SameSite` alone does not cover your flows.
- **If a bearer token must be in JavaScript** (third-party APIs, for example): keep a short-lived access token **in memory only**, refresh it through an `HttpOnly` cookie endpoint, and accept that page reloads require a refresh.
- Use Web Storage for non-sensitive preferences only (theme, UI state).

### Untrusted input

```javascript
element.textContent = userInput;            // ✅ treated as text
element.innerHTML = userInput;              // ❌ XSS
```

- Never pass untrusted data to `innerHTML`, `eval`, `new Function`, `setTimeout(string)` or `document.write`. If HTML must be rendered, sanitize it (DOMPurify, or the Sanitizer API where available) and set a Content Security Policy.
- Validate data at trust boundaries: request bodies, URL parameters, `postMessage` and storage reads. Check types and shapes before use.
- Guard against prototype pollution when merging untrusted objects. Reject the keys `__proto__`, `constructor` and `prototype`, or use `Object.create(null)` or `Map` for dictionaries.

### Safe regular expressions

```javascript
// ❌ User input interpreted as a pattern
new RegExp(searchTerm);

// ✅ ES2025: escape user input
new RegExp(RegExp.escape(searchTerm), 'i');
```

Avoid nested quantifiers such as `(a+)+` on untrusted input. They cause catastrophic backtracking (ReDoS).

### Memory management

JavaScript is garbage-collected, but anything that stays **reachable** is never freed. Common leaks:

- Event listeners and timers that are never removed. Use `{ signal }` with `addEventListener` and abort on teardown.
- Unbounded caches in `Map`. Bound them, or use `WeakMap` to key metadata by object lifetime.
- Closures that capture large objects longer than needed.
- Detached DOM nodes still referenced from JavaScript.

```javascript
const controller = new AbortController();
window.addEventListener('resize', onResize, { signal: controller.signal });
// teardown:
controller.abort();   // removes every listener registered with this signal
```

`WeakRef` and `FinalizationRegistry` exist but GC timing is non-deterministic. Never rely on them for correctness.

### Proxy and Reflect (specialized metaprogramming)

`Proxy` intercepts operations on an object, and `Reflect` provides the default behaviour for each trap. They suit framework-level concerns such as reactivity, validation layers and test doubles. Avoid them in application code: they hurt readability and performance and make debugging harder.

```javascript
const readonly = new Proxy(target, {
  set() { throw new TypeError('readonly'); },
  get: (obj, key, receiver) => Reflect.get(obj, key, receiver),
});
```

---

## 14. Host APIs and Runtime Boundaries

ECMAScript defines the language. Everything that does I/O comes from the **host**. Keep host-specific code at the edges, behind small modules, so domain logic stays portable and testable.

| API | Browser | Node.js | Notes |
|---|---|---|---|
| `fetch`, `Request`, `Response`, `Headers` | ✅ | ✅ (18+) | Also Deno, Bun, Workers. No cookies jar in Node |
| `AbortController`, `AbortSignal` | ✅ | ✅ | |
| `structuredClone` | ✅ | ✅ (17+) | |
| `localStorage`, `sessionStorage` | ✅ | ❌ | Synchronous, strings only, ~5 MB |
| DOM, `window`, `document` | ✅ | ❌ | |
| `process`, `fs`, `Buffer` | ❌ | ✅ | Prefer `Uint8Array` in shared code |

### Fetch

`fetch` only rejects on **network** failure. HTTP 4xx and 5xx responses resolve normally, so always check `response.ok`, and do not call `.json()` on empty bodies.

```javascript
// shared/http-client.js
export class HttpError extends Error {
  name = 'HttpError';
  constructor(response, body) {
    super(`HTTP ${response.status} ${response.statusText}`);
    this.status = response.status;
    this.body = body;
  }
}

export async function request(url, { body, headers, ...options } = {}) {
  const response = await fetch(url, {
    ...options,
    credentials: 'same-origin',   // sends HttpOnly session cookies
    headers: {
      ...(body !== undefined && { 'Content-Type': 'application/json' }),
      ...headers,
    },
    body: body === undefined ? undefined : JSON.stringify(body),
  });

  const text = await response.text();            // safe for empty bodies (204, DELETE)
  const data = text ? JSON.parse(text) : null;

  if (!response.ok) throw new HttpError(response, data);
  return data;
}
```

```javascript
// GET with query parameters
const params = new URLSearchParams({ q: query, limit: 10 });
const items = await request(`/api/items?${params}`);

// POST
const created = await request('/api/items', { method: 'POST', body: item });

// PATCH (partial update) / PUT (full replacement)
const updated = await request(`/api/items/${id}`, { method: 'PATCH', body: updates });

// DELETE: often returns 204 No Content, which yields null
await request(`/api/items/${id}`, { method: 'DELETE' });

// Timeout or cancellation
await request('/api/report', { signal: AbortSignal.timeout(10_000) });
```

The JSON-parse step above assumes the API returns JSON. Check `response.headers.get('Content-Type')` when an endpoint may return other formats.

### Web Storage (non-sensitive data only)

```javascript
// localStorage: persists across sessions. sessionStorage: per tab, cleared on close.
function readPreference(key, fallback) {
  try {
    const raw = localStorage.getItem(key);
    return raw === null ? fallback : JSON.parse(raw);
  } catch {
    return fallback;          // storage disabled, quota exceeded or corrupt JSON
  }
}

localStorage.setItem('theme', JSON.stringify('dark'));
localStorage.removeItem('theme');
```

Storage access can throw (private mode, blocked cookies or quota exceeded), and stored values are untrusted input. Never put secrets here (see [Security](#13-security-and-memory-management)).

---

## 15. Testing, Linting and Enforcement

### Tests

Use the runtime's built-in test runner when it is sufficient (`node --test`). Add Vitest or Jest only for features the built-in runner lacks.

```javascript
// asset-validation.test.js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { isValidAsset } from './asset-validation.js';

test('rejects assets without an id', () => {
  assert.equal(isValidAsset({ name: 'crate' }), false);
});
```

### Lint rules that enforce this guide

ESLint flat config (`eslint.config.js`):

```javascript
import js from '@eslint/js';
import importPlugin from 'eslint-plugin-import';

export default [
  js.configs.recommended,
  {
    plugins: { import: importPlugin },
    rules: {
      'no-var': 'error',
      'prefer-const': 'error',
      'eqeqeq': ['error', 'always', { null: 'ignore' }],
      'no-throw-literal': 'error',
      'prefer-promise-reject-errors': 'error',
      'no-param-reassign': ['error', { props: true }],
      'no-implied-eval': 'error',
      'no-new-func': 'error',
      'no-return-await': 'off',             // `return await` inside try is correct
      'require-atomic-updates': 'error',
      'no-await-in-loop': 'warn',           // flag accidental sequential awaits
      'prefer-object-has-own': 'error',
      'import/no-cycle': 'error',
      'import/extensions': ['error', 'ignorePackages'],
    },
  },
];
```

| Guide rule | Enforcement |
|---|---|
| `const` by default, no `var` | `prefer-const`, `no-var` |
| Strict equality | `eqeqeq` |
| Throw `Error` objects | `no-throw-literal`, `prefer-promise-reject-errors` |
| No argument mutation | `no-param-reassign` |
| No circular deps | `import/no-cycle` or `madge --circular` |
| Runtime compatibility | `eslint-plugin-compat` with `browserslist`, `engines` + `npm install --engine-strict` |
| No `eval` / string code | `no-eval`, `no-implied-eval`, `no-new-func` |

### CI

Run on every pull request: lint, type-check if using TypeScript or JSDoc `// @ts-check`, tests on the **lowest and highest** supported runtime versions, a compatibility check against `browserslist`, and `npm audit --audit-level=high`.

---

## Agent Engineering Policy: MUST / COULD / MAY

This section is normative for Claude Code, Copilot CLI and any other coding agent working in a project that adopts this guide.

- **MUST** is binding. Do not deviate without explicit authorization from the project owner.
- **COULD** is a recommended approach. Evaluate it and prefer it unless context gives a better reason, and explain meaningful deviations.
- **MAY** is a permitted, optional capability. It is discretionary permission, **not an instruction to add complexity**.

Project-level instructions (CLAUDE.md, AGENTS.md, copilot-instructions.md, lint config, `engines`, `browserslist`) take precedence over this guide. Where they conflict, follow the project and point out the conflict.

### MUST: mandatory requirements

- Follow project runtime targets, established architecture, security constraints and enforceable coding standards.
- Use `const` by default, avoid `var`, use strict equality and handle errors appropriately.
- Use ESM for new modules unless a documented runtime or project constraint requires otherwise.
- Verify feature compatibility before introducing newer language capabilities. Never assume MDN documentation implies universal support.
- Preserve public contracts, avoid unintended mutation and validate changes with applicable tests and linting.
- Surface conflicts between project requirements and guidance rather than silently overriding constraints.

### COULD: recommended approaches

- Prefer `async`/`await` for sequential operations, concurrent promise composition for independent operations, and native APIs over unnecessary dependencies.
- Prefer cohesive modules, consistent names, explicit public interfaces, non-mutating array operations and appropriate collection types.
- Consider modern iterator helpers, grouping, structured copying and resource disposal when they simplify the implementation and are supported.
- Choose these patterns based on readability, correctness, performance and project context. Explain meaningful deviations when relevant.

### MAY: permitted optional capabilities

- Use specialized features such as `Proxy`, `Reflect`, generators, weak collections, typed arrays, shared memory and advanced internationalization when the use case justifies them.
- Use named or default exports according to the module's intended public interface.
- Introduce optional tooling, polyfills or dependencies when native capabilities are insufficient and project constraints permit them.
- Do not introduce experimental proposals or unsupported runtime features merely because they exist. Obtain explicit project authorization where required.
