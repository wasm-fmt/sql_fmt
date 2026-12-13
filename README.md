[![Test](https://github.com/wasm-fmt/sql_fmt/actions/workflows/test.yml/badge.svg)](https://github.com/wasm-fmt/sql_fmt/actions/workflows/test.yml)

# SQL formatter for WebAssembly

Format SQL with the Rust `sqlformat` library.
Use the JavaScript API or [load the component](#component-hosts) in a host such as Wasmtime.

## Install

[![npm](https://img.shields.io/npm/v/@wasm-fmt/sql_fmt?color=e38c00)](https://www.npmjs.com/package/@wasm-fmt/sql_fmt)

```bash
npm install @wasm-fmt/sql_fmt
```

[![jsr.io](https://jsr.io/badges/@fmt/sql-fmt?color=e38c00)](https://jsr.io/@fmt/sql-fmt)

```bash
npx jsr add @fmt/sql-fmt
```

## Usage

### Node.js, Deno and Bun

```javascript
import { format } from "@wasm-fmt/sql_fmt";

const input = `SELECT count(*),Column1 FROM Table1;`;

const formatted = format(input, "query.sql");
console.log(formatted);
```

### Web

Call `init()` once before formatting. It fetches `sql_fmt_bg.wasm` relative to the web module.

```javascript
import init, { format } from "@wasm-fmt/sql_fmt/web";

await init();

const input = `SELECT count(*),Column1 FROM Table1;`;

const formatted = format(input, "query.sql");
console.log(formatted);
```

### Vite

```javascript
import init, { format } from "@wasm-fmt/sql_fmt/vite";

await init();
console.log(format("select id,name from users;"));
```

## npm entry points

- `.` selects `./node` for Node.js and Bun, `./bundler` for Deno and Webpack, and `./esm` by default.
- `./node` loads the core from disk on import.
- `./esm` and `./bundler` require support for Wasm source phase imports (`import source`).
- `./web` and `./vite` expose `init()` and `initSync(bytesOrModule)`.
- `./factory` exports `createFormatter(bytesOrModule)` to create an independent instance from the core Wasm.
- `./wasm` resolves to `sql_fmt_bg.wasm`, the core used by the JavaScript bindings.
- `./component` resolves to `sql_fmt.component.wasm` for Component Model hosts.

JSR exposes `@fmt/sql-fmt` and its `/node`, `/esm`, `/bundler`, `/web` and `/factory` subpaths.

## Component hosts

Choose a [GitHub release](https://github.com/wasm-fmt/sql_fmt/releases) that includes `sql_fmt.component.wasm`
or extract `package/sql_fmt.component.wasm` from the npm tarball.
Load this file directly in Wasmtime. It embeds `sql_fmt_bg.wasm` and runs without Node.js.

The component implements the [Bridge `plugin` world](https://github.com/wasm-fmt/bridge/blob/v0.2.1/wit/bridge.wit)
from `wasm-fmt:bridge@0.2.0` and requires no host imports.

Call `formatter.format` with `ranges` set to `none` for a whole file. Set `config` to `none` for defaults
or encode a JSON object such as `{"uppercase":true}` as UTF-8 bytes for the `inline` variant.

## Build from source

Install Rust with rustup, Node.js (see `.node-version`) and [just](https://just.systems/).
Run these commands from the repository root to build both Wasm files and the JS bindings in `pkg/`.

```sh
npm install --ignore-scripts --no-package-lock
version=$(node -p 'require("./package.json").devDependencies["@wasm-fmt/bindgen"]')
cargo install wasm-fmt-component --locked --version "$version"
just build
just test-node
```
