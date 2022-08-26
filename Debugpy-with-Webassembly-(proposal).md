This page seeks to describe WebAssembly and how Debugpy might be modified to support debugging CPython running with WebAssembly.

# Table of Contents



# What is webassembly?

WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.

![](https://miro.medium.com/max/700/1*m8tU0itkLd6ssZ3xhZjqsA.png)

source: https://megaease.com/blog/2021/09/17/extend-backend-application-with-webassembly/

# How is webassembly code loaded into the browser?

How does this code:

```c
#include <stdio.h>

int main()
{
    printf("Hello World\n");
    return 0;
}
```

get turned into something like so?

![image](https://user-images.githubusercontent.com/19672699/186993896-6e7b1664-3893-47cd-a5f2-8bdffc1fbd09.png)

## WebAssembly.instantiate

The first step is something called [WebAssembly.instantiate](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/WebAssembly/instantiate).

Javascript code loads the 'wasm' module and calls `WebAssembly.instantiate` (or `WebAssembly.instantiateStreaming`) on it. 

```javascript
const instance = await WebAssembly.instantiate(wasmModule, imports);
```

This call loads the WASM into the web page.

Javascript can now do things like so:

```javascript
instance.export.main();
```

Which would call the 'main' function on the wasm.

## How does the 'print' work though?

When the C code is built, it has external dependencies. This is indicated in the WASM file like so:

```wasm
  (import "wasi_snapshot_preview1" "proc_exit" (func $wasi_snapshot_preview1.proc_exit (type $t4)))
  (import "wasi_snapshot_preview1" "fd_write" (func $wasi_snapshot_preview1.fd_write (type $t11)))
  (import "wasi_snapshot_preview1" "fd_close" (func $wasi_snapshot_preview1.fd_close (type $t1)))
  (import "wasi_snapshot_preview1" "fd_seek" (func $wasi_snapshot_preview1.fd_seek (type $t12)))
```

This is the list of `imports` required by the simple hello world. 
- `proc_exit` to be called for cleanup
- `fd_write` to write to stdout
- `fd_close` to finish using stdout
- `fd_seek` to seek to the beginning of stdout


When the javascript code does this:

```javascript
const instance = await WebAssembly.instantiate(wasmModule, imports);
```

The list of imports can be setup like so:

```
const imports = {};
imports.wasi_snapshot_preview1 = {};
imports.wasi_snapshot_preview1.proc_exit = function () { // do stuff };
imports.wasi_snapshot_preview1.fd_write = function () { // do stuff };
imports.wasi_snapshot_preview1.fd_close = function () { // do stuff };
imports.wasi_snapshot_preview1.fd_seek = function () { // do stuff };
```

### Emscripten
### WASI SDK
### WASM-pack (rust specific)
# What would CPython generate/need?
# What does Debugpy/pydevd need?
# What does Emscripten provide?
# What does WASI sdk provide?
# Options 
Table of options

## File IO instead of sockets
## Async python loop
## Custom sockets implementation
## Javascript DAP with Py_AddPendingCall
## C wrapper around python with custom imports/exports